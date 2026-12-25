# BFont — Agent Rules & Architecture

Pure-Blood (`caps: []`, zero `unsafe`, zero FFI) OpenType/TrueType/WOFF/WOFF2 font loader, HarfBuzz-compatible OpenType/AAT text shaper (`pkg/bfont_shape`), TrueType `glyf` + OpenType `CFF`/`CFF2` vector glyph outliner, in-memory `FontDatabase`, and `pkg/math/tex` vector math bridge (`pkg/bfont`).

## Mandatory Blood Skill Rule

**ALWAYS load and follow the Blood and BloodPort skills before writing, editing, or debugging ANY `.blood` or `package.blood` file:**
- Load the installed `blood` skill (`blood/SKILL.md` + `references/{language,errors,traps}.md`) and `bloodport` skill (`bloodport/SKILL.md` + `references/{rust-to-blood-patterns,blood-0022-traps-and-targets}.md`).
- Use the native `blood` CLI:
  - `blood guide <topic>` (`std`, `language`, `ownership`, `effects`, `packages`, `traps`, `perf`)
  - `blood map --sig pkg/bfont/src/` / `blood show --docs <sym>`
  - Inner loop: `blood --db .blood/worker-<name> test -k '<pat>' <file>` (always pass `--db` per parallel worker; omit `--db` on `blood pkg *`; use default `.blood/store` for final verification)
  - Finish gate: `blood check`, `blood lint --json pkg/` (**0 findings**), `blood test --all-reaching` and `blood test --release --all-reaching` (**0 failed, 0 skipped, 0 refused**).

## Blood Language Rules (Never Violate)

- **Visibility:** Always write explicit `pub` on exported items/fields and `priv` on internal items/fields. Never leave new definitions bare.
- **Idiomatic Blood:**
  - `let i: u64 = 0; i += 1` (never `let mut`).
  - `@derive(Copy, std.Eq)` on plain `<= 64`-byte value structs/enums (never `copy struct`).
  - `f(mut x)` / `f(move x)` explicit at call sites (dot-call `mut` is automatic).
  - Trailing `needs { ... } fails { ... }` AFTER `-> ReturnType`.
  - `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` (never `Option.Some { value: x }`).
  - `//` and `///` comments ONLY (`/* */` is a syntax error).
  - No `as` casts — use `.to_u64()`, `.to_i64()`, `.to_u32()`, `.to_u8()`, `.to_f32()`, `.to_f64()`.
  - Zero `unsafe`, zero C/Rust FFI (`allow_ffi: false`), zero `Tinto` dependency.
  - No operator overloading on structs — use `.add()`, `.sub()`, `.mul()`.
  - No associated types on traits — use concrete types or `service` seams.
  - Second-class closures only; omit trailing `;`.
  - Never call `str.clear()` in pure code/tests (use `""` or `std.bytes.Bytes.clear()`).
  - Use `std.SecureMap.with_key(SipKey)` for untrusted font family/name tables.
  - Keep all library `package.blood` manifests strictly `caps: []` with NO `batches:` and NO `main`.
  - Name benchmark files `benches/*_benches_tests.blood` and place `@budget(max_heap_allocs: 0)` only on private test wrapper functions.

## Blood-Native Performance Principles

- Reuse caller-supplied scratch `Vec<PathOp>` / `Vec<ShapedGlyph>` / `std.bytes.Bytes` buffers in hot shaping and outlining loops.
- Prefer `get_view` / `: view str` / `Map.lookup` (for `Copy` values) over cloning.
- Enforce WOFF1/WOFF2 DoS ceilings (`MAX_WOFF_TABLES = 128 MiB`, WOFF1 `comp_len <= orig_len`, WOFF2 `<= 100x` ratio) BEFORE full decompression.

## Workspace & Module Map

- `pkg/bfont_shape` (`namespace bfont_shape`, `caps: []`, `deps: []`): MIT-adapted pure-Blood OpenType/AAT shaping engine (`jpowersdev/bloodbuzz` adaptation, zero CLI/Wasm/FFI, direct structured `shape_into_buffer`).
- `pkg/bfont` (`namespace bfont`, `caps: []`, `deps: [bfont_shape, woff, math.tex]`):
  - `src/types.blood` — Frozen shared public value types (`GlyphId`, `FontStyle`, `PathOp`, `BBox`, `FontError`, `FontMetadata`, `GlyphOutline`).
  - `src/woff.blood` — WOFF1/WOFF2 decoding via pinned `adonm/blood-woff` with pre-decode DoS ceilings + SFNT/TTC passthrough.
  - `src/sfnt.blood` — SFNT directory, multi-face `.ttc` collection enumeration, `name`, `head`, `hhea`, `OS/2`, `maxp`, `hmtx`, `cmap` 4/12, `loca`, `post`.
  - `src/outline_glyf.blood` — Clean-room TrueType `glyf` + `loca` simple & composite vector outlines + tight bboxes.
  - `src/outline_cff.blood` — Clean-room OpenType `CFF` + `CFF2` Type 2 charstring vector outlines + tight bboxes.
  - `src/font_db.blood` — Pure in-memory `FontDatabase` with CSS generic fallbacks + shaping facade.
  - `src/math.blood` — `BMathFont` implementing `math.tex.MathMetrics` (`has_exact_extents: true`) + `typeset_to_scene`.

## Verification Standard

- Gate: `blood check`, `blood lint --json pkg/` (`0` findings), `blood test --all-reaching`, `blood test --release --all-reaching`, `blood build --target wasm32-unknown-unknown --emit cdylib pkg/bfont`, and `python tools/check_core_size.py`.
- Prohibited dependencies: NEVER depend on `OneNoted/blood-galley`, `adonm/blood-font-raster`, or `adonm/blood-web`.

## Releases (BloodyRelease)

Configured by `bloody-release.toml` (`version_group = "bfont"`, tag `vX.Y.Z` owned by `bfont`). Use Conventional Commits (`feat:`, `fix:`, `perf:`, `feat!:`).
