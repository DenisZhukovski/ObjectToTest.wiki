The main idea is to build a syntax tree by parsing a code string that is been passed as Ctor argument.

```cs
var syntaxTree = new CodeTree("new Foo(1, 2, 3);");
```

A CodeTree class implements INode interface:
```cs
public interface INode : IEnumerable<INode>
{
}
```

