# `python_ast`

Pure Blood (`v0.0.26`) **Python 3.12+ lexer, recursive-descent + Pratt parser, typed flat-arena AST, and canonical unparser**.

- **100% Pure:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O.
- **Portable:** Runs on LLVM native x86_64/arm64, Blood BIR VM, and freestanding `wasm32-unknown-unknown` with `0` host imports.
- **Performance-first architecture:**
  - Zero-copy `[u8]` lexer with `const` 256-byte ASCII classification LUT (`ASCII_LUT`), 12-byte `@derive(Copy)` tokens, length + first-byte keyword dispatch for all 35 hard keywords without heap allocations, and SIMD `std.bytes.find_byte*` scanning for comments/strings/newlines.
  - Flat pre-allocated AST arenas (`Module.stmts`, `Module.exprs`, `Module.patterns`) addressed by 4-byte `Copy` IDs (`StmtId`, `ExprId`, `PatternId`) with `MAX_DEPTH = 128` recursion protection.
  - Fast `i64` integer decoding path with arbitrary-precision `Constant.BigInt(str)` fallback and zero-copy float decoding (`std.num.parse_f64_bytes`).

## Installation

Add `python_ast` in `package.blood` (Git source):

```blood
Package {
    name: "my_app"
    deps: [
        Dep { name: "python_ast", source: .Git { url: "https://github.com/Blood-Libs/python-ast.git", tag: "v0.1.0" }, caps: [] }
    ]
    caps: []
}
```

## Quick Start

```blood
namespace demo

pub fn inspect(src: str) -> str fails { python_ast.ParseError } {
    // 1. Lex Python 3.12+ source into zero-copy tokens
    let toks: Vec<python_ast.Token> = python_ast.tokenize(src)?

    // 2. Parse into a typed arena AST
    let m: python_ast.Module = python_ast.parse_module(src)?

    // 3. Unparse back to canonical Python 3 source
    python_ast.unparse_module(m)
}
```

Standalone expression parsing and UTF-8 byte-slice parsing:

```blood
let (m, expr_id) = python_ast.parse_expr("sum(x * x for x in xs if x > 0)")?
let canonical: str = python_ast.unparse_expr(m, expr_id)

let m2: python_ast.Module = python_ast.parse_bytes(utf8_bytes)?
```

## Feature Parity vs `RustPython/Parser` (`v0.4.0`)

| Area | Feature | Status |
|---|---|---|
| **Lexer** | CPython dual-column `INDENT`/`DEDENT` stack (`IndentError` & `TabError`) | Full |
| **Lexer** | Implicit line joining (`()`/`[]`/`{}`) & explicit `\` continuation | Full |
| **Lexer** | All 35 hard keywords + soft keywords (`match`, `case`, `type`, `_`) + Unicode identifiers | Full |
| **Lexer** | All operators & 13 augmented assignments (`+=`..`//=`, `@=`, `:=`, `->`, `...`) | Full |
| **Literals** | Dec/hex/oct/bin ints with `_`, `i64` fast path + `BigInt(str)` fallback, float, imaginary | Full |
| **Literals** | Single/triple/raw/bytes/unicode strings, escapes (`\x`, `\u`, `\U`, octal), implicit concat | Full |
| **Literals** | F-strings (Python 3.11 + PEP 701 reused quotes/nested f-strings, `!s`/`!r`/`!a`, `:spec`, `=`) | Full |
| **Statements** | All 28 Python 3.12 statements (`def`/`async def`, `class`, `match`/`case`, `try`/`except*`, `type`, `with`/`async with`, `for`/`async for`, `while`, `if`/`elif`/`else`, `import`/`from`, etc.) | Full |
| **Expressions** | All 27 Python 3.12 expressions (`BoolOp`, `NamedExpr`, `BinOp`, `UnaryOp`, `Lambda`, `IfExp`, `Dict`, `Set`, all 4 comprehensions, `Await`, `Yield`/`YieldFrom`, `Compare`, `Call`, `JoinedStr`/`FormattedValue`, `Constant`, `Attribute`, `Subscript`/`Slice`, `Starred`, `Name`, `List`, `Tuple`) | Full |
| **Patterns** | All 8 PEP 634 pattern nodes (`MatchValue`, `MatchSingleton`, `MatchSequence`, `MatchMapping`, `MatchClass`, `MatchStar`, `MatchAs`, `MatchOr`) + guards | Full |
| **Generics** | PEP 695 `TypeParam` (`TypeVar`, `ParamSpec`, `TypeVarTuple`) on `def`, `class`, `type` | Full |
| **Unparser** | Canonical `unparse_module` / `unparse_stmt` / `unparse_expr` / `unparse_pattern` | Full |
| **Spans** | Byte-offset `Span { start: u32, end: u32 }` on every token, stmt, expr, and pattern | Full |

## Known Limitations

- Unicode character name escapes `\N{NAME}` (which require a ~1 MB Unicode name database) are preserved as literal escape text rather than resolving named codepoints.
- Legacy `# type: ...` type comments (PEP 484 Python 2 compatibility comments) are ignored as regular comments; standard PEP 484/604/695 inline type annotations are fully parsed.
- Single-expression `parse_expr` and module-mode `parse_module` are provided; REPL `Mode::Interactive` and `Mode::FunctionType` are omitted.

## Verification

```sh
export BLOOD_DB=/tmp/blood-python-ast-db
export BLOOD_PKG_CACHE=/tmp/blood-python-ast-pkg-cache
blood check
blood lint
blood test --engine vm
```

## License & Attribution

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Independently ported in pure Blood with reference to [RustPython/Parser](https://github.com/RustPython/Parser) (`v0.4.0`, MIT License) and the official Python 3.12 Grammar specification.
