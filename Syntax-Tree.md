The idea is to build a syntax tree by parsing a code string that is been passed as Ctor argument.

```cs
var syntaxTree = new CodeTree(@"new Foo(new Bar(""Hello""), 2, ""1234"")
{
    User = new User(""Test Name"")
}");
```
![CodeSyntaxTree drawio-4](https://user-images.githubusercontent.com/46710314/210714454-813394b9-351d-4956-b97e-a2d73f477a6c.svg)

CodeTree class implements INode interface:
```cs
public interface INode : IEnumerable<INode>
{
}
```

The class should be able to parse the code string into nodes. It should be written in declarative programming style by declaring the parsing rules for each node type.

```cs
public class CodeTree : INode
{
    private readonly string _code;

    public CodeTree(string code)
    {
        _code = code;
    }

    public IEnumerator<INode> GetEnumerator()
    {
        return new Nodes(
            _code,
            // Here is the known Nodes
            code => new ObjectCtor(code),
            code => new Assignment(code),
            code => new Literal(code),
            // Undefined means tree doesn't know how to parse the node
            code => new Undefined(code) 
        ).GetEnumerator();
    }
}
```

Ideally parsing logic be a pipeline which passes the code string through by modifying it with found node types:

![ParsingLogic drawio](https://user-images.githubusercontent.com/46710314/211041784-78cca303-b249-483e-b14b-f9b27cd7a8b6.svg)

As a result the code string should collapse into a single node which is the root node for the whole syntax tree.
The tree should be able to render itself into string again by visiting the nodes and delegating them the responsibility to render.