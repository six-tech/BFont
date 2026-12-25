# BFont — Parity & Provenance Ledger

Pure-Blood (`caps: []`, zero `unsafe`, zero FFI) replacement for legacy `skrifa`, `read-fonts`, `wuff`, `harfrust`, and `ratex-*`.

## Pinned Upstream Dependencies & References

| Component | Upstream Repository / Spec | Pinned Commit / Version | License | Role in `BFont` |
| --- | --- | --- | --- | --- |
| `woff` (`.Git` dep) | `https://github.com/adonm/blood-woff.git` | `a5b95cecb4bca4eb07c23c631095463c92a81317` | Apache-2.0 | WOFF 1.0 & WOFF 2.0 -> SFNT decompression behind pre-decode DoS ceilings |
| `bfont_shape` (adapted) | `https://github.com/jpowersdev/bloodbuzz.git` | `bf2143180f71536411a51d145e4830d004233c14` | MIT | Pure `caps: []` OpenType & AAT shaping (CLI/Wasm/FFI removed; direct `shape_into_buffer` added) |
| `math.tex` (`.Blood` dep) | `anomalyco/blood` (`pkg/math/tex`) | Blood `0.0.22` | Apache-2.0 / MIT | TeX Appendix G layout & OpenType `MATH` v1.0 parser bridged by `BMathFont` |
| Clean-room outlines | OpenType 1.9 (`glyf`/`loca`, `CFF `/`CFF2`, `name`, `OS/2`, `cmap`, `ttc`) | Spec clean-room | MIT / Apache-2.0 | Pure-Blood `PathOp` vector outline extraction & exact tight `BBox` |

## Explicit Permanent Exclusions (Prohibited Dependencies)

- **`OneNoted/blood-galley`** — Excluded (unlicensed upstream repository).
- **`adonm/blood-font-raster`** — Excluded (pulls competing `fibrin` shaper via `tangled.sh`, `priv` `glyf`, zero CFF).
- **`adonm/blood-web`** — Excluded (unrelated HTML/DOM crate).
- **Zero `Tinto` dependency** — `BFont` is strictly standalone.

## Curated Fixture Provenance & License Ledger (`pkg/bfont/tests/fixtures/`)

| Fixture File | Format / Coverage | Upstream Provenance | License |
| --- | --- | --- | --- |
| `Inter-Regular.ttf`, `Inter-Bold.ttf` | TrueType (`glyf`+`loca` simple + composite, kerning, Latin) | Rasmus Andersson — Inter (`Inter-OFL.txt`) | SIL OFL 1.1 |
| `JetBrainsMono-Regular.ttf` | TrueType monospace with programming ligatures | JetBrains — JetBrains Mono (`JetBrainsMono-OFL.txt`) | SIL OFL 1.1 |
| `Pacifico-Regular.woff`, `Pacifico-Regular.woff2` | WOFF 1.0 & WOFF 2.0 containers | Vernon Adams — Pacifico (`Pacifico-OFL.txt`) | SIL OFL 1.1 |
| `KaTeX_Main-Regular.{ttf,woff,woff2}`, `KaTeX_Math-Italic.ttf` | Math TrueType + WOFF1/WOFF2 | Khan Academy — KaTeX v0.18.10 (`KaTeX-MIT-LICENSE.txt`) | MIT |
| `Inter-JetBrains-Multi.ttc` | Spec-compliant 2-face OpenType Collection (`ttcf` v1.0: `Inter` + `JetBrains Mono`) | Deterministically packed from `Inter-Regular.ttf` + `JetBrainsMono-Regular.ttf` | SIL OFL 1.1 |
| `STIXTwoMath-Regular.otf` | OpenType CFF (`OTTO`, `CFF ` charstrings + subrs) + OpenType `MATH` v1.0 table | STI Pub — STIX Two Fonts `v2.13b171` (`STIXTwoMath-OFL.txt`) | SIL OFL 1.1 |

## Wave Parity Checklist

- [x] **Wave 0 (`REQ-01`, `REQ-02`, `REQ-04`):** Repo scaffold, frozen `types.blood`, pinned `adonm/blood-woff`, curated fixtures, CI/hygiene scripts.
- [x] **Wave 1A (`REQ-05`):** `pkg/bfont_shape` pure `caps: []` `bloodbuzz` adaptation (38 shaping modules, MIT `LICENSE`/`NOTICE`) + direct structured `shape_into_buffer` + OpenType/AAT parity suite (`pkg/bfont_shape/tests/shape_parity_tests.blood`).
- [x] **Wave 1A (`REQ-06`):** `src/woff.blood` WOFF1/WOFF2 pre-decode DoS ceilings + `src/sfnt.blood` SFNT & multi-face `.ttc` metadata reader (`name` UTF-16BE/MacRoman IDs 1/2/16/17, `head`, `hhea`, `OS/2`, `maxp`, `hmtx`, `cmap` 4/12, `loca`, `post`).
- [x] **Wave 1A (`REQ-07`):** `src/outline_glyf.blood` (simple + composite 2×2/anchor, bounded recursion) + `src/outline_cff.blood` (`CFF` v1 + `CFF2` blend/vstore, bounded `<= 10` subrs) emitting `PathOp` + analytic exact tight `BBox`.
- [x] **Wave 1A (`REQ-08`):** `src/font_db.blood` (`FontDatabase` w/ `std.SecureMap.with_key`, 10-family CSS generic fallbacks, `shape_text` facade) + `src/math.blood` (`BMathFont` implementing `math.tex.MathMetrics` w/ `has_exact_extents: true`, `typeset_to_scene` keyed strictly by `glyph_id`, `CurrentColor`, `AXIS = 0.25 em` / `OVERSHOOT = 0.05 em`, `\color`/`\cancel`/`\text`).
- [x] **Wave 1A (`REQ-09`):** `benches/bfont_benches_tests.blood` (`@budget(max_heap_allocs: 0)` proofs + `-O3` bench), `wasm32-unknown-unknown` `cdylib` linkage verified (both minimal 2.8 KB and full-stack 1.37 MB), full Blood `0.0.22` finish gate (`0` lint findings, 28/28 dev + release tests passed).
