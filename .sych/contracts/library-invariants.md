# `flick-flint` Library Invariants

This contract summarizes the non-negotiable architectural invariants for `flick-flint` (see `GLOSSARY.md` and `docs/adr/0001-*.md` through `0006-*.md`).

## 1. Pure Flick & Minimal Dependencies (ADR-0001, ADR-0003, ADR-0006)
- Zero `foreign` declarations anywhere in `src/` or `test/`.
- No Flick package dependencies beyond Flick's `std` 0.3 (`std` implicit package, pinned in `flick.lock`).
- All code must check and pass tests identically across `vm`, `js`, and `go` targets.
- Private implementation helpers live under `private module Flint.Internal.*`.

## 2. Unweakened Compiler Lints & Safety
- `flick.toml` must not suppress warnings (`lint.allow`), relax complexity/length/nesting/parameter thresholds, or set `no-let-assert = false` or `short-functions = "off"`.
- No `let assert` in `src/` or `test/`; handle fallible cases explicitly with `match` or `let ... else`.
- Keep all functions within Flick's default lint thresholds (`max-function-lines <= 60`, `max-nesting <= 4`, `max-complexity <= 10`, `max-params <= 5`, preferring `<= 4` params).
- `flick check --warnings-as-errors`, `flick fmt --check`, and `flick test --forbid-only` must pass cleanly.

## 3. Opaque Domain Types with Explicit Parsing (ADR-0002, ADR-0004, ADR-0005)
- Every invariant-bearing domain type must be declared `opaque type` (hiding constructors) with a `parse : ... -> Result <DomainError> T` (or smart) constructor and explicit accessors (`value` or field getters).
- Never use `refined type` (rejected on Go with `FLICK-P012`) and never expose raw tuples or untyped strings/floats where a domain invariant applies.
- Transparent `type alias` records are reserved for plain read-only converter output projections (such as `Color.Rgb8`, `Color.Hsl`, `Color.Hsv`, `Calendar.IsoWeek`, `Geo.Dms`) and configuration option records (such as `Format.DecimalOptions`) so callers can destructure fields cleanly; they are never accepted as unchecked domain inputs (any converter accepting them, such as `Geo.from_dms_lat`, validates all fields and returns `Result`).
- Affine values such as `Temperature` are separated from signed differences (`TemperatureDelta`); monetary amounts use `std.BigDecimal` paired with an opaque ISO-4217 `Currency`.

## 4. Complement `std` Without Duplication (ADR-0003)
- Do not reimplement functionality already provided by Flick `std` or official `http`:
  - `DateTime` instants/timezones, `Duration` typed duration values, `Cron`
  - `ByteSize`
  - `Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`, `Host`, `SocketAddress`)
  - `Path`, `Markdown`, `Redacted`, `Jwt`, `Crypto`, `Http.*`
  - `std.String` casing functions: `camel_case`, `pascal_case`, `snake_case`, `kebab_case`, `constant_case`, `config_case`, `no_case`
- Complementary helpers omitted by `std` are explicitly in scope, including `Flint.Text.title_case` and `Flint.Text.sentence_case`, and human-readable formatting/humanization helpers such as signed `Flint.Format.duration_human` and relative-time `Flint.Format.relative_seconds`.

## 5. Verification, Property Testing & Documentation
- Every public domain module under `src/Flint/` must ship with:
  - Unit tests covering edge cases, error paths, and boundary values.
  - `Test.property` invariant tests over `Gen` generators.
  - `///` doc-comments on public modules, types, and functions, including checkable fenced Flick examples where appropriate.

## 6. Ubiquitous Language (`GLOSSARY.md`)
- Public module names, type names, error names, and function names align with `GLOSSARY.md` and avoid the listed `_Avoid_` terms.
