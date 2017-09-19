# AST format

The general AST format is defined as follows.

```
AST = {
    type = ASTNodeType,
    position = Position,
    parent = AST or nil,
    children = { AST, ... } or {},
    -- custom fields
}
```

The AST node's type should be something like `BinaryExpression`, `IfStatement`, `ConstantValue`. It is a descriptor of the type of the node, and any node with the same type will have the same AST structure.

Its position is the spanning position of the node in the source text.

Its parent, not necessary as the AST is constructed, is for node replacement and analysis. Along with `children`, containing any of the node's sub-nodes, this can be used to effectively transform any AST from any starting node.

Its children is a list of all sub-nodes to the node. This, for example, includes operands to an operative expression, but not metadata associated with it such as the operator symbol.

Custom fields are used for each AST node type to specify custom fields.