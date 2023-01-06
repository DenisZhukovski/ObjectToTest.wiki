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

The class should be able to parse the code string into nodes. The class should be written in declarative programming style declaring the parsing rules for each node type.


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

Ideally it should be a pipeline which passes the code string through by modifying it with found node types:

![ParsingLogic drawio](https://user-images.githubusercontent.com/46710314/211039375-9e7ea07b-8f31-4da6-bc74-2baf641ab654.svg)

As a result it should collapse into a single node which should be the root node the whole syntax tree.
The tree should be able to render itself into string again by visiting the nodes and delegating them the responsibility is to render into string.