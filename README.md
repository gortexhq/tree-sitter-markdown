# tree-sitter-markdown

Fork of [tree-sitter-grammars/tree-sitter-markdown](https://github.com/tree-sitter-grammars/tree-sitter-markdown)
(the official tree-sitter-recommended Markdown grammar) with the block-level parser packaged for
Go. Upstream is split into a block parser (`tree-sitter-markdown/`) and an inline parser
(`tree-sitter-markdown-inline/`); only the block parser is in scope here, and there is no
`bindings/go` upstream — this fork adds it.
