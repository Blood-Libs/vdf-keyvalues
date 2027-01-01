# vdf_keyvalues

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/vdf-keyvalues/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/vdf-keyvalues/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/vdf-keyvalues@v0.1.0 --name vdf_keyvalues`
> **Docs & Benchmarks:** [blood-libs.github.io/vdf-keyvalues/](https://blood-libs.github.io/vdf-keyvalues/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.250 ms | 4.430 ms | **Blood 17.69× faster** |
| WASM32 `Oz` gz | 6.7 KiB | 31.5 KiB | -79% |
| Native ELF / RSS | 151.6 KiB / 1876 KiB | 362.5 KiB / 3216 KiB | -58% ELF |
| LLVM Tests | 22/22 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) codec for **Valve Data Format (VDF / KeyValues v1 Text)** and **Steam Binary VDF** (`appinfo.vdf`, `shortcuts.vdf`, `packageinfo.vdf`).

- **`caps: []`**, **`0 unsafe`**, **`0 extern service`**, **zero external dependencies**, **zero I/O**.
- Compatible with **Native LLVM**, **Blood BIR VM**, and freestanding **`wasm32-unknown-unknown`** (`0` host imports).
- **Zero-allocation streaming parsers** (`VdfTokenIter`, `VdfEventIter`, `BinaryVdfIter`) proven with `@budget(max_heap_allocs: 0)`.
- **Order- and duplicate-preserving AST** (`VdfDoc`, `VdfObj`, `VdfValue`) with ASCII case-insensitive lookups (`get_ci`, `get_all_ci`, `get_path_ci_view`) and Source Engine conditional evaluation (`[$WIN32]`, `[!$OSX && $WINDOWS]`).
- **Canonical Text & Binary Writers** (`VdfWriter`, `to_vdf_string`, `BinaryVdfWriter`) whose text output is 100% readable by Rust `keyvalues-parser 0.2.4`.

## Installation

Add `vdf_keyvalues` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "vdf_keyvalues", caps: [] }
    ]
}
```

## Quick Start

### 1. High-Level AST (`VdfDoc`) with Case-Insensitive & Duplicate Lookups

```blood
let text: str = """
#base "common\\defaults.vdf"
"GameInfo"
{
    "game"      "Half-Life 2"
    "SearchPaths"
    {
        "game"  "|gameinfo_path|."
        "game"  "hl2"
        "game"  "bin/win64" [!$$OSX && $$WINDOWS]
    }
}
"""

// Parse unfiltered AST (preserves order, duplicates, directives, and conditionals)
let doc: vdf_keyvalues.VdfDoc = vdf_keyvalues.parse_str(text)?
let .Some(sp_val) = doc.get_path_ci_view(["searchpaths"]) else { return }
let .Some(sp) = sp_val.as_obj_view() else { return }
assert sp.count_key_ci("GAME") == 3u64

// Or parse with Source conditional filtering
let win: vdf_keyvalues.VdfDoc = vdf_keyvalues.VdfDoc.parse_filtered(
    text,
    vdf_keyvalues.VdfOptions.default(),
    ["WINDOWS", "WIN32"],
)?

// Canonical VDF text serialization (100% compatible with keyvalues-parser 0.2.4)
let rendered: str = vdf_keyvalues.to_vdf_string(doc)?
```

### 2. Zero-Allocation Streaming Event Cursor (`VdfEventIter`)

```blood
@budget(max_heap_allocs: 0)
priv fn scan_vdf_zero_alloc(bytes: [u8]) -> u64 fails { vdf_keyvalues.VdfError } {
    let it: vdf_keyvalues.VdfEventIter = vdf_keyvalues.VdfEventIter.new(bytes)
    let scratch: [u8; 512] = [0u8; 512]
    let pairs: u64 = 0u64

    loop {
        let .Some(ev) = it.next()? else { break }
        match ev {
            .Directive { .. } => {},
            .BeginObj { key, .. } => {
                let _ = key.decode_into(mut scratch)?
            },
            .StrPair { key, value, .. } => {
                let _ = key.decode_into(mut scratch)?
                let _ = value.decode_into(mut scratch)?
                pairs += 1u64
            },
            .EndObj { .. } => {},
        }
    }
    pairs
}
```

### 3. Steam Binary VDF (`BinaryVdfWriter` & Zero-Alloc `BinaryVdfIter`)

```blood
let w: vdf_keyvalues.BinaryVdfWriter = vdf_keyvalues.BinaryVdfWriter.new()
w.begin_map(b"shortcuts")?
w.begin_map(b"0")?
w.write_int32(b"appid", 730i32)?
w.write_str(b"AppName", b"Counter-Strike 2")?
w.write_uint64(b"SizeOnDisk", 39214811234u64)?
w.write_color(b"Tint", vdf_keyvalues.BinaryColor { r: 255u8, g: 180u8, b: 0u8, a: 255u8 })?
w.end_map()?
w.end_map()?
w.write_trailing_end()?
let bin: Vec<u8> = w.finish()?

let it: vdf_keyvalues.BinaryVdfIter = vdf_keyvalues.BinaryVdfIter.new(bin.view_of())
loop {
    let .Some(ev) = it.next()? else { break }
    // Handle BeginMap, Str, Int32, Float32, Pointer, WideString, Color, Uint64, EndMap
}
```

## Architecture

| Module | Role | Heap Allocations |
|---|---|---|
| `error.blood` | `VdfError`, `MAX_DEPTH = 64`, ASCII CI helpers, stack unescaping, `eval_conditional` | 0 (except `unescape_to_str`) |
| `lexer.blood` | `@derive(Copy)` `VdfTokenIter`, `VdfToken`, `VdfSpan`, `VdfOptions` | 0 |
| `stream.blood` | `@derive(Copy)` `VdfEventIter`, `VdfEvent` (`Directive`, `BeginObj`, `StrPair`, `EndObj`) | 0 |
| `ast.blood` | `VdfDoc`, `VdfObj`, `VdfValue`, `VdfEntry`, iterative parser, CI & multi-value queries | AST nodes only |
| `binary.blood` | `@derive(Copy)` `BinaryVdfIter` (`0x00`..`0x08`), UTF-16LE helpers, `BinaryVdfWriter` | 0 on read |
| `writer.blood` | Streaming `VdfWriter`, `WriteOptions`, `to_vdf_string`, `to_vdf_bytes` | Output buffer only |

## Parity vs Upstream (`keyvalues-parser 0.2.4`)

| Feature | `keyvalues-parser 0.2.4` (Rust) | `vdf_keyvalues 0.1.0` (Blood) |
|---|---|---|
| Quoted & unquoted strings | Yes | Yes |
| Escape sequences (`\"`, `\\`, `\n`, `\r`, `\t`) | Yes | Yes (exact match) |
| Raw/literal backslash mode | `literal_special_chars(true)` | `VdfOptions.raw()` / `parse_raw` |
| `//` line & inline comments | Yes | Yes |
| `#base` directives (raw quoted & unquoted) | Yes | Yes |
| `#include` directives (top-level & nested) | No | Yes |
| Source conditionals (`[$WIN32]`, `[!$OSX && $WINDOWS]`) | No | Yes + `eval_conditional` + `parse_filtered` |
| Trailing `\0` tolerance | Yes | Yes |
| UTF-8 BOM skipping | No | Yes (configurable) |
| Duplicate keys | Yes (sorted `BTreeMap<K, Vec<V>>`) | Yes (preserves exact declaration order) |
| Case-insensitive lookups | Manual | Built-in (`get_ci`, `get_all_ci`, `get_path_ci_view`) |
| Zero-alloc streaming event parser | No (pest allocates `Box<ParserState>`) | Yes (`VdfEventIter`, `@budget(max_heap_allocs: 0)`) |
| Max nesting depth guard (`MAX_DEPTH = 64`) | Stack-limited recursion | Iterative + explicit `MaxDepthExceeded` |
| Steam Binary VDF (`0x00`..`0x08`) | No (text only) | Yes (`BinaryVdfIter` zero-alloc + `BinaryVdfWriter`) |
| Canonical text rendering | `Display` / `render` / `render_raw` | `VdfWriter` / `to_vdf_string` / `WriteOptions.raw()` |
| `serde` derive integration | Optional feature | Not applicable (Blood native AST/streaming) |

## Known Limitations

- `#base` and `#include` directives are parsed and exposed on `VdfDoc.directives` / `VdfEvent.Directive`, but files are not loaded from disk because this library is strictly pure (`caps: []`, zero I/O). Callers resolve external files via their own filesystem or virtual store.
- Steam Binary VDF supports the 9 standard KeyValues wire tags (`0x00`..`0x08`); outer container headers specific to `appinfo.vdf` v27–v29 (magic, universe, app index table, string-pool v29 extension) are out of scope of the core KeyValues payload codec.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `keyvalues-parser` 0.2.4 using identical fixtures, identical FNV-1a 64-bit output checksums (`10756168750484189447`), ABBA interleaving, and `5×` liveness gates. Full harness and all 180 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 178-vdf-keyvalues Benchmark Workload (Valve Data Format / KeyValues v1 Text)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.250 ms/call | 4.430 ms/call | **Blood 17.69× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1876 KiB | 3216 KiB | -42% |
| **Native ELF binary** (stripped release) | 151.6 KiB | 362.5 KiB | -58% |
| **Release build time** (cold) | 1.6s | 8.0s | 5.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.320 ms/call | 7.448 ms/call | **Blood 23.26× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 15.8 KiB / **6.3 KiB** | 87.2 KiB / 30.3 KiB | -79% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.3 KiB / **6.7 KiB** | 81.4 KiB / 31.5 KiB | -79% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 17.69× faster natively** (`0.250 ms` vs `4.430 ms`) and **Blood is 23.26× faster in WASM32** (-79% `Oz` gz), with `0 unsafe`, `caps: []`, -58% native ELF, and -42% Peak RSS.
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

## Credits & License

Clean-room Blood implementation inspired by `CosmicHarper/vdf-rs` (`keyvalues-parser 0.2.4`, MIT OR Apache-2.0). See `NOTICE.md` for upstream attribution and `LICENSE` for the full MIT License text.
