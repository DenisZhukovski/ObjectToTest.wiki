# General concept

To make formatted code from object:
`object.ToTestWellFormatted()`

Here is how it works internally:
![ToTestWellFormatted](https://user-images.githubusercontent.com/5222532/209650453-ad9c95a5-4aa0-44f9-af35-624c074a61f6.svg)

# Parsing (wrap in SyntaxTree)

Root entity responsible for creation of parsed version of code is SyntaxTree.
Parsing is working recursively and with same concepts on each level of parsing.

## General parsing concept description:

1. Split the given code into the statements:
    1. For the root level code it would be a list of ICodeStatement
    2. For another parts of code it could be a list of IArgument, a list of IAssignment.
2. Find the best matching class for the particular statement (PossibleCodeStatements, PossibleArguments):
    1. For ICodeStatement it could be InstantiationStatement, AssignmentStatement or InvocationStatement.
    2. There are different best matches depending on parsing context.
3. Rely on best match logic for further parsing.

## Scoping

1. All the code inside "" literals should be considered as literal and ignored.
    1. If argument contains something like `new Foo("new Bar()")` there should be no parsing for argument, because it is literal.
2. Parsing appears only on the highest level of closures.
    1. For code `new Foo(new Bar(1, 2, 3), 1, 2)` the entire `new Bar(1, 2, 3), 1, 2` considered as argument list.
    2. For code `new Foo(new Bar() {A = 1}) {B = 2}` only `B = 2` considered as inline properties assignment.
3. Statements as if, while, foreach, etc is expected only inside lambdas, and lambdas formatting is currently out of scope.

Example of arguments list search:
```cs
var argumentsClosure = new ClosureSubstrings(
    source: _codeStatement,
    closure: new RoundBracketsClosure(),
    notAnalyzeIn: new LiteralsAndClosuresSubstrings(
        _codeStatement,
        new CurlyBracketsClosure(),
        new SquareBracketsClosure()
    )
);
```

In this example we are trying to find arguments closure in the given code statement and for that we exclude curly brackets and square brackets from our analysis.

## Data Structure

![SyntaxTree drawio](https://user-images.githubusercontent.com/5222532/219342803-21818756-1a64-484f-ae3f-7d96ec94e0b7.svg)

## Testing Approach

Functionality should be covered with unit tests. For this it is necessary to expect some item to appear in ISyntaxTree in a correct form.
This requires knowledge about SyntaxTree data structure, which is provided above.
Example of a unit test:
```cs
[Fact]
public void InstantiationShouldBeDetectedCorrectly()
{
    new SyntaxTree("new Foo()")
        .ElementAt(0)
        .ClaimIs<IInstantiationStatement>();
}
```

It is also possible to dump the structure to a text form, useful in integration tests to quickly understand the level when error happened.
To do so you should wrap SyntaxTree into SyntaxTreeDump or call syntaxTree.Dump() which returns string.

```cs
[Fact]
public void InstantiationShouldBeDetectedCorrectly()
{
    Assert.Equal(
        new NewLineSeparatedString(
            "InstantiationStatement",
            "    Type: TimeSpan",
            "    Arguments: 5",
            "        Literal: 18",
            "        Literal: 17",
            "        Literal: 34",
            "        Literal: 24",
            "        Literal: 5",
            "    EmptyInlineAssignment: 0"
        ).ToString(),
        new SyntaxTree(
                "new TimeSpan(18, 17, 34, 24, 5)"
        ).Dump().Log(_output)
    );
}
```

# Formatting

On this step we came up with ISyntaxTree - complex recursive structure that can be formatted.

## Format

There is an entity Format created for this purposes.
Inside there can be a number of rules defined to achieve formatting.
For example for structure like:
```cs
var a = new A()
{
    I = 42,
    Inner = new B()
    {
        J = 22,
        Arr = new C[]
        {
            new C()
            {
                K = 1
            },
            new C()
            {
                K = 2
            }
        }
    }
};
```
The number of rules can be defined:
```cs
var f = new Format(new LoggerForTests(_output));
f.For<A>("{0} {1}", x => new Args(x.I, x.Inner), name: "Base A format");
f.For<B>("({0}) {1}", x => new Args(x.J, x.Arr), name: "Base B format");
f.ForArrayOf<C>(x => string.Join(", ", x), name: "Base C[] format");
f.For<C>("{0}", x => new Args(x.K), name: "Base C format");
```
This is a basic ToString overrides in a syntax of string.Format.
These rules defines how entity should be serialized into string, e.g. external ToString method.
If rule for the particular entity is not defined, than ToString method is called for this entity.
Argument name is defined to specify information for debug (further explained below).
When all basic rules are defined, there is a way to apply transformation rules.
```cs
f.If(x => x is C[], x => $"[{x}]", "Wrap C[]"); // wrap the entire array into []
f.If(x => x is A, x => $"  {x}", "Indent A"); // add two spaces indentation before each A
f.If(x => x is B, x => $"={x}=", "Wrap = B"); // wrap each B into ==
f.If(x => x is C c && c.K == 1, x => $"-{x}-", "Wrap C in -"); // custom rule, for C with value 1, item should be wrapped into --
```
As the result: `"  42 =(22) [-1-, 2]="` is expected.

If you run it in unit test with output helper defined, you would see the detailed log:

```
A: begin formatting
    A-[ObjectToTest.UnitTests.Models.ForFormatting.A]: Processing...
        Format [Base A format]-[{0} {1}] applied.
        Transformation [Indent A]-[  {0} {1}] applied.
        {0}-Int32-[42]: Processing...
            Int32: format not found, use ToString()
        {1}-B-[ObjectToTest.UnitTests.Models.ForFormatting.B]: Processing...
            Format [Base B format]-[({0}) {1}] applied.
            Transformation [Wrap = B]-[=({0}) {1}=] applied.
            {0}-Int32-[22]: Processing...
                Int32: format not found, use ToString()
            {1}-C[]-[ObjectToTest.UnitTests.Models.ForFormatting.C[]]: Processing...
                Format [Base C[] format]-[{0}, {1}] applied.
                Transformation [Wrap C[]]-[[{0}, {1}]] applied.
                {0}-C-[ObjectToTest.UnitTests.Models.ForFormatting.C]: Processing...
                    Format [Base C format]-[{0}] applied.
                    Transformation [Wrap C in -]-[-{0}-] applied.
                    {0}-Int32-[1]: Processing...
                        Int32: format not found, use ToString()
                {1}-C-[ObjectToTest.UnitTests.Models.ForFormatting.C]: Processing...
                    Format [Base C format]-[{0}] applied.
                    {0}-Int32-[2]: Processing...
                        Int32: format not found, use ToString()
A: end formatting
```
This log is useful for debugging, because sometimes rules are overlapped and without this log it is not possible to understand what rule set is applied to the field. In this case you may see that name of the rule is appeared in formatting log.

## Indentations

To support indentations it was necessary to extend Format with additional methods.

```cs
public interface ITransformationDefinition
{
    /// <summary>
    /// Transformation applied only once.
    /// i.e. '{0},{1}' and then '{0};{1}', only latest '{0};{1}' would be applied.
    /// Scope of appliance should be managed by condition from most abstract to less abstract.
    /// </summary>
    void OverrideForArrayOf<T>(Func<object, bool> condition, Func<string[], Tabs, (string, Tabs)> format);

    /// <summary>
    /// Transformation is applied in stack for each applicable item.
    /// i.e. '{0}' => ' {0}' and then '{0}' => '-{0}', result would be '- {0}'.
    ///
    /// Tabs as an incoming parameters - tabs of parent.
    /// Tabs as an outgoing parameters - tabs of elements children.
    /// </summary>
    void If(Func<object, bool> isApplicable, Func<string, Tabs, (string, Tabs)> transform);
}

```

Example for indentation:
```cs
var f = new Format(new LoggerForTests(_output));
f.For<A>("{0}{1}", x => new Args(x.I, x.Inner), "Base A format");
f.For<B>("{0}{1}", x => new Args(x.J, x.Arr), "Base B format");
f.ForArrayOf<C>(x => string.Join(Environment.NewLine, x), "Base C[] format");
f.For<C>("{0}", x => new Args(x.K), "Base C format");
f.If(x => x is B, (x, parentTabs) => ($"{Environment.NewLine}{parentTabs.Tab()}{x}", parentTabs.Tab()), "Make B from new line");
// each B should be from new line with next level of indentation (parentTabs.Tab())
// formatting of each B should have next level of indentation, so we return parentTabs.Tab()
f.OverrideForArrayOf<C>(x => x is C[], (x, parentTabs) =>
    {
        return (
            $"{Environment.NewLine}" +
            $"{parentTabs}{{{{{Environment.NewLine}" +
            $"{new Join(x, i => $"{parentTabs.Tab()}{i.String}{Environment.NewLine}")}" +
            $"{parentTabs}}}}}",
            parentTabs.Tab());
    }, 
    "Format C[] properly"
);
// the entire array of C should be formatted in a separate way, so it uses OverrideForArrayOf to use parent indentation for { and }
// and next level of indentation for each element inside
// each element should be formatted with next level of parent indentation, so we return parentTabs.Tab()
f.ApplyTo(a)
    .ClaimEqual(new NewLineSeparatedString(
        "42",
        "    22",
        "    {",
        "        1",
        "        2",
        "    }").ToString());

```

As in a previous sample, here we can see the log, part of it would state:

```
           {1}-C[]-[ObjectToTest.UnitTests.Models.ForFormatting.C[]]: Processing...
                Format [Format C[] properly]-[N    {{N        {0}N        {1}N    }}] applied.
                Format [Base C[] format] SKIPPED - overriden.
```

SKIPPED means that this particular rule was skipped and only 'Format C[] property' is applied. The reason of skip is that this rule was overriden.
This is vital for troubleshooting, because in this case you can understand why your rule is not applied.

Considering syntax tree structure dump you have full picture to troubleshoot your case.

## WellFormattedCode

This entity is a default configuration for rule set that is needed for right code formatting.
```cs
new SpacesBetweenArgumentsAreRequired(),
new ArgumentsBiggerThan80SpacesShouldBeEachFromSeparateLine(),
new ArgumentsThatContainsInstantiationShouldBeEachFromSeparateLine(),
new InlinePropertiesAssignmentsShouldBeEachFromSeparateLine()
```

Each rule works with Format to define conditional formatting.
Rules should be written from the most abstract to the most specific.