# NOTICE

`vdf_keyvalues` (`Blood-Libs/vdf-keyvalues`) is an independent, clean-room pure Blood
implementation of Valve Data Format (VDF / KeyValues v1 Text) and Steam Binary VDF codecs,
featuring zero-allocation streaming cursors, a duplicate-preserving AST with Source conditional
evaluation, and canonical text and binary writers.

## Upstream Reference Studied

- **Project:** `CosmicHarper/vdf-rs` (crate `keyvalues-parser` `0.2.4`)
  - **Repository:** <https://codeberg.org/CosmicHarper/vdf-rs>
  - **Crate:** <https://crates.io/crates/keyvalues-parser/0.2.4>
  - **Commit SHA studied:** `984501872596a7a4590dd2766f12ea3a9040b133` (`keyvalues-parser` `v0.2.4`)
  - **Original Authors:** Cosmic (`CosmicHorrorDev`), The vdf-rs devs
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Valve KeyValues v1 Text Format** — quoted and unquoted strings, escape sequences (`\"`, `\\`,
  `\n`, `\r`, `\t`) and literal/raw backslash mode, `//` line comments, `#base` and `#include`
  directives (with raw path quoting), Source Engine conditional expressions (`[$WIN32]`,
  `[!$OSX && $WINDOWS]`, `[$X360 || $PS3]`), duplicate keys preserving declaration order, UTF-8 BOM,
  and trailing NUL tolerance.
- **Steam Binary VDF Format** (`appinfo.vdf`, `shortcuts.vdf`, `packageinfo.vdf`) — wire tags
  `0x00` Map, `0x01` String (NUL-terminated UTF-8), `0x02` Int32 (LE), `0x03` Float32 (LE IEEE-754),
  `0x04` Pointer (u32 LE), `0x05` WideString (NUL-terminated UTF-16LE), `0x06` Color (RGBA),
  `0x07` Uint64 (LE), and `0x08` EndMap (single and `shortcuts.vdf` double-end terminator).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
