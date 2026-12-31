# Third-Party Notices and Attribution

`python_ast` is an independent, from-scratch implementation in pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, zero external dependencies) designed for AST and semantic parity with:

1. **RustPython/Parser**
   - Upstream repository: <https://github.com/RustPython/Parser>
   - Studied commit SHA: `287eb807f92a8470448c7d63b51e36c176297f1e` (`rustpython-parser` / `rustpython-ast` `v0.4.0`)
   - License: MIT License (`Copyright (c) 2020 RustPython Team`)
   - Used as reference for Python AST node shapes, operator/statement taxonomy, byte-offset `TextRange` conventions, soft-keyword disambiguation, and unparsing precedence.

2. **CPython Python 3.12+ Grammar & AST Specification**
   - Official documentation: <https://docs.python.org/3.12/reference/grammar.html> and <https://docs.python.org/3.12/library/ast.html>
   - Covers PEP 572 (walrus `:=`), PEP 634 (`match`/`case`), PEP 654 (`except*` / `TryStar`), PEP 695 (`type` aliases and generic `[T, *Ts, **P]` parameters), and PEP 701 (syntactic formalization of f-strings).
