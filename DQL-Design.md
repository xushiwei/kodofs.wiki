准备在 XGo 中引入 dql（DOM Query Language），一种通用的 DOM 查询文法，适用但不限于 json、yaml、html、xml、Go AST、XGo AST 等等。它涉及以下概念：

* NodeSet：节点集。Query 操作的输入输出都是 NodeSet
* Child：子节点。通过 node.name 语法访问。允许有 - 出现在节点名（例如 elem-name）中，此时通过 node."elem-name" 访问。
* Attr：属性（节点自身携带的数据）。通过 node.$name 语法访问。同样允许有 - 出现在属性名中，此时通过 node.$"attr-name" 访问。
* Text：文本（节点在 Attr 外携带的典型数据）。通过 node._text 访问。也就是说 _ 开头的名字保留给 Attr 之外的数据访问。如果子节点名以 _ 开头，需要带上 " 来访问，例如 node."_text" 代表是一个名为 _text 的子节点名，而非 Text。
