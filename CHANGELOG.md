# Changelog

All notable changes to `python_ast` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Complete Python 3.12+ zero-copy `[u8]` lexer (`lexer.blood`, `token.blood`):
  - `const` 256-byte ASCII classification LUT, SIMD `std.bytes.find_byte*` scanning for comments/strings/newlines, and length + first-byte keyword dispatch for all 35 hard keywords without heap allocations.
  - Full `INDENT`/`DEDENT` stack with inconsistent tab/space detection (`TabError`) and unindent mismatch diagnostics (`IndentError`).
  - Implicit line joining inside `()`/`[]`/`{}`, explicit `\` line continuation, and UTF-8 identifier support.
  - Complete numeric literals (decimal, hex, octal, binary, float, imaginary with `_` separators) and string/bytes/raw/unicode/triple-quoted/PEP 701 f-string literals (`strings.blood`).
- Recursive-descent + Pratt parser (`parser.blood`, `parser_expr.blood`, `parser_stmt.blood`) with typed flat-arena AST (`ast.blood`) and `MAX_DEPTH = 128` recursion guard:
  - All 28 Python 3.12 statement types (`FunctionDef`, `AsyncFunctionDef`, `ClassDef`, `Return`, `Delete`, `Assign`, `TypeAlias`, `AugAssign`, `AnnAssign`, `For`, `AsyncFor`, `While`, `If`, `With`, `AsyncWith`, `Match`, `Raise`, `Try`, `TryStar`, `Assert`, `Import`, `ImportFrom`, `Global`, `Nonlocal`, `Expr`, `Pass`, `Break`, `Continue`).
  - All 27 Python 3.12 expression types (`BoolOp`, `NamedExpr`, `BinOp`, `UnaryOp`, `Lambda`, `IfExp`, `Dict`, `Set`, `ListComp`, `SetComp`, `DictComp`, `GeneratorExp`, `Await`, `Yield`, `YieldFrom`, `Compare`, `Call`, `FormattedValue`, `JoinedStr`, `Constant`, `Attribute`, `Subscript`, `Starred`, `Name`, `List`, `Tuple`, `Slice`).
  - All 8 PEP 634 structural pattern types (`MatchValue`, `MatchSingleton`, `MatchSequence`, `MatchMapping`, `MatchClass`, `MatchStar`, `MatchAs`, `MatchOr`) plus guards and soft keyword handling (`match`, `case`, `type`, `_`).
  - PEP 695 `type` aliases and generic `TypeParam` lists (`TypeVar`, `ParamSpec`, `TypeVarTuple`).
- Canonical Python 3 unparser (`unparse.blood`) with precedence-aware parenthesization and verified round-trip parsing.
- Comprehensive unit, round-trip, error, and `std.Tape` property test suites.
