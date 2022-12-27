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
1.1. For the root level code it would be a list of ICodeStatement
1.2. For another parts of code it could be a list of IArgument, a list of IAssignment.
2. Find the best matching class for the particular statement (PossibleCodeStatements, PossibleArguments):
2.1. For ICodeStatement it could be InstantiationStatement, AssignmentStatement or InvocationStatement.
2.2. There are different best matches depending on parsing context.
3. Rely on best match logic for further parsing.

## Scoping

1. All the code inside "" literals should be considered as literal and ignored.
1.1. If argument contains something like `new Foo("new Bar()")` there should be no parsing for argument, because it is literal.
2. Parsing appears only on the highest level of closures.
2.1. For code `new Foo(new Bar(1, 2, 3), 1, 2)` the entire `new Bar(1, 2, 3), 1, 2` considered as argument list.
2.2. For code `new Foo(new Bar() {A = 1}) {B = 2}` only `B = 2` considered as inline properties assignment.
3. Statements as if, while, foreach, etc is expected only inside lambdas, and lambdas formatting is currently out of scope.

Example of arguments list search:
`var argumentsClosure = new ClosureSubstrings(
    source: _codeStatement,
    closure: new RoundBracketsClosure(),
    notAnalyzeIn: new LiteralsAndClosuresSubstrings(
        _codeStatement,
        new CurlyBracketsClosure(),
        new SquareBracketsClosure()
    )
);`

In this example we are trying to find arguments closure in the given code statement and for that we exclude curly brackets and square brackets from our analysis.

# Formatting

On this step we came up with ISyntaxTree - complex recursive structure that can be formatted.

There is an entity Format created for this purposes.
Inside there can be a number of rules defined to achieve formatting.
