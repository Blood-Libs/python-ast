# `python_ast`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/python-ast/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/python-ast/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/python-ast@v0.1.0 --name python_ast`
> **Docs & Benchmarks:** [blood-libs.github.io/python-ast/](https://blood-libs.github.io/python-ast/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.970 ms | 4.851 ms | **Blood 5.00× faster** |
| WASM32 `Oz` gz | 75.5 KiB | 550.6 KiB | -86% |
| Native ELF / RSS | 384.0 KiB / 2496 KiB | 2050.9 KiB / 4244 KiB | -81% ELF |
| LLVM Tests | 24/24 passed (1.49s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rustpython-parser` 0.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`16553180395161651057`), ABBA interleaving, and `5×` liveness gates. Full harness and all 124 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 117-python-ast — Benchmark Workload (Python 3.11/3.12 Full AST Parsing Suite)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.970 ms/call | 4.851 ms/call | **Blood 5.00× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2496 KiB | 4244 KiB | -41% |
| **Native ELF binary** (stripped release) | 384.0 KiB | 2050.9 KiB | -81% |
| **Release build time** (cold) | 3.6s | 18.4s | 5.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.708 ms/call | 8.821 ms/call | **Blood 5.16× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 285.1 KiB / **95.9 KiB** | 1781.7 KiB / 583.5 KiB | -84% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 174.8 KiB / **75.5 KiB** | 1279.7 KiB / 550.6 KiB | -86% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (1.49s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.00× faster natively** (`0.970 ms` vs `4.851 ms`) and **Blood is 5.16× faster in WASM32** (-86% `Oz` gz), with `0 unsafe`, `caps: []`, -81% native ELF, and -41% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Independently ported in pure Blood with reference to [RustPython/Parser](https://github.com/RustPython/Parser) (`v0.4.0`, MIT License) and the official Python 3.12 Grammar specification.
