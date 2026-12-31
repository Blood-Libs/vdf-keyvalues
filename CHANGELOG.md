# Changelog

All notable changes to `vdf_keyvalues` (`Blood-Libs/vdf-keyvalues`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Unescaping & Conditionals (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `VdfError` covering Text VDF syntax, depth limits
    (`MAX_DEPTH = 64`), escapes, conditionals, directives, UTF-8 validation, Binary VDF wire
    errors, and writer guards.
  - Zero-alloc ASCII case-insensitive comparison (`ascii_lower`, `slice_eq`, `slice_eq_ascii_ci`,
    `str_eq_ascii_ci`), stack-buffer unescaping (`unescape_len`, `unescape_into`,
    `unescape_to_str`), and zero-alloc Source Engine conditional evaluator (`eval_conditional`
    supporting `$TAG`, `!`, `&&`, `||`, and nested parentheses).
- **Zero-Alloc VDF Text Lexer (`lexer.blood`):**
  - `@derive(Copy)` `VdfTokenIter`, `VdfToken`, `VdfTokenKind`, `VdfSpan`, and `VdfOptions`
    (`default()`, `raw()`, `strict_vdf_rs()`).
  - Supports quoted & unquoted strings, escapes (`\"`, `\\`, `\n`, `\r`, `\t`) and literal raw
    mode, `//` line comments, `#base` / `#include` (with automatic raw path scanning), `[...]`
    conditionals, UTF-8 BOM, and trailing NUL bytes.
  - Zero-alloc `VdfSpan` helpers (`needs_unescape`, `decoded_len`, `decode_into`, `eq_bytes`,
    `eq_ascii_ci`, `to_str`).
- **Zero-Alloc Streaming Event Cursor (`stream.blood`):**
  - `@derive(Copy)` `VdfEventIter` emitting `Directive`, `BeginObj`, `StrPair`, and `EndObj` with
    O(1) stack state, zero heap allocations, safe `max_depth` enforcement, and optional multi-root
    parsing.
- **High-Level AST (`ast.blood`):**
  - `VdfDoc`, `VdfObj`, `VdfValue` (`Str` / `Obj`), `VdfEntry`, and `VdfDirective` preserving
    exact declaration order and duplicate keys.
  - Iterative parser (`parse`, `parse_str`, `parse_raw`, `VdfDoc.parse_with_options`,
    `VdfDoc.parse_filtered`), case-sensitive and ASCII case-insensitive lookups (`get_ci`,
    `get_ci_view`, `get_str_ci_view`, `get_obj_ci_view`, `get_all`, `get_all_ci`, `count_key_ci`,
    `get_path_ci_view`), and typed conversions (`as_i64`, `as_u64`, `as_f64`, `as_bool`).
- **Steam Binary VDF Codec (`binary.blood`):**
  - Zero-allocation `@derive(Copy)` `BinaryVdfIter` and `BinaryVdfEvent` covering all 9 wire tags
    (`0x00` Map, `0x01` String, `0x02` Int32, `0x03` Float32 with exact bits, `0x04` Pointer,
    `0x05` WideString UTF-16LE, `0x06` Color RGBA, `0x07` Uint64, `0x08` EndMap).
  - UTF-16LE surrogate-aware `decode_wide_string` / `encode_wide_string` and `BinaryVdfWriter`
    supporting both `appinfo.vdf` single-`0x08` and `shortcuts.vdf` trailing-`0x08` formats.
- **Canonical VDF Text Writer (`writer.blood`):**
  - Streaming `VdfWriter` (`WriteOptions.default()`, `WriteOptions.raw()`, tab or space
    indentation) and AST serializers (`to_vdf_string`, `to_vdf_string_with`, `to_vdf_bytes`)
    emitting canonical VDF text 100% readable by `keyvalues-parser 0.2.4`.
- **Verification Suite (`text_tests.blood`, `binary_tests.blood`, `property_tests.blood`):**
  - 22 VM tests covering Steam `libraryfolders.vdf`, `config.vdf`, `appmanifest.acf`, Source
    `gameinfo.txt`, all upstream `keyvalues-parser 0.2.4` test fixtures and fuzzer regressions,
    Binary VDF `shortcuts.vdf` & `appinfo.vdf`, `@budget(max_heap_allocs: 0)` proofs on both
    `VdfEventIter` and `BinaryVdfIter`, `std.Tape` round-trip properties, and zero-trap fuzzers.
