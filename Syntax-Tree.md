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

The class should be able to parse the code string into nodes.

