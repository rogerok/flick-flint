# Contributing to `flick-flint`

Thank you for contributing to `flick-flint`. This library is maintained as a pure-Flick, cross-target (`vm`, `js`, `go`) companion to Flick `std` 0.3.

## Development Setup

Required toolchain:

- **Flick**: `0.3.x` (`>=0.3, <0.4`)
- **Go**: `1.23+` (required for `--target go`)
- **Node.js**: `24.18+` and **pnpm `12.16.1`** (pinned in `package.json`, required for `--target js`)
- **sych** (optional locally): for `.sych/` policy validation and evidence-based review

Install locked Flick and JS runtime dependencies before running checks:

```sh
flick install --locked
pnpm install --frozen-lockfile
```

## Ubiquitous Language (`GLOSSARY.md`)

Public module, type, error, and function names must align with [`GLOSSARY.md`](GLOSSARY.md) and avoid every synonym listed under `_Avoid_`. If a contribution introduces a new domain term or clarifies an existing boundary, update `GLOSSARY.md` in the same pull request.

## Architectural Criteria (`docs/adr/`)

Before adding modules or changing public contracts, review the accepted ADRs in [`docs/adr/`](docs/adr/):

- [ADR-0001](docs/adr/0001-single-pure-library-without-plugin.md) — single pure-Flick `kind = "lib"` package without a compiler plugin in v0.1
- [ADR-0002](docs/adr/0002-opaque-types-over-refined-types.md) — `opaque type` + `parse -> Result <DomainError> T` instead of `refined type` (Go `FLICK-P012` portability)
- [ADR-0003](docs/adr/0003-complement-std-without-duplication.md) — complement Flick `std` 0.3 and official `http` without duplicating them
- [ADR-0004](docs/adr/0004-affine-temperature-and-si-quantities.md) — phantom SI `Quantity d` separated from affine `Temperature` / `TemperatureDelta`
- [ADR-0005](docs/adr/0005-bigdecimal-money-and-exact-allocation.md) — `std.BigDecimal` monetary arithmetic with `HalfEven` rounding and penny-exact allocation
- [ADR-0006](docs/adr/0006-pure-flick-trigonometry.md) — pure-Flick trigonometry in `Flint.Internal.Math` instead of `foreign` bindings

New cross-cutting architectural changes should add a numbered ADR under `docs/adr/`.

## Policy Rules (`.sych/`)

Repository invariants are enforced by [`.sych/rules.yaml`](.sych/rules.yaml) and documented in [`.sych/contracts/library-invariants.md`](.sych/contracts/library-invariants.md):

| Rule | Severity | Requirement |
| --- | --- | --- |
| `FLINT-01` | high (required) | Zero `foreign` declarations in `src/` or `test/`; no dependencies beyond Flick `std` in `flick.toml`. |
| `FLINT-02` | high (required) | No weakened `[lint]` settings in `flick.toml` and no `let assert` in `src/` or `test/`. |
| `FLINT-03` | high (required) | Invariant-bearing domain types are `opaque` with `Result`-returning `parse`/smart constructors (no `refined type`; transparent aliases only for read-only projections or option records). |
| `FLINT-04` | high (required) | Do not duplicate functionality already in Flick `std` or official `http` (ADR-0003). |
| `FLINT-05` | medium (required) | Public domain modules ship with unit tests, `Test.property` invariant tests, and `///` doc-comments with checkable Flick examples. |
| `FLINT-06` | low (preference) | Public names align with `GLOSSARY.md` and avoid `_Avoid_` terms. |

Keep all functions within Flick's default lint thresholds (`max-function-lines <= 60`, `max-nesting <= 4`, `max-complexity <= 10`, `max-params <= 5`, preferring `<= 4`) by decomposing private helpers cleanly under `Flint.Internal.*` or module-private functions.

## Verification Checklist

Run every check below before opening a pull request:

```sh
# 1. Formatting and static checks
flick fmt --check
flick check --warnings-as-errors

# 2. Full test suite across all three targets
flick test --forbid-only --target vm
flick test --forbid-only --target go
flick test --forbid-only --target js

# 3. Checkable documentation examples
flick doc --check-examples --out-dir .flick/doc-check --target vm

# 4. Deterministic package tarball verification
flick pack --out-dir .flick/pack

# 5. Evidence-based policy validation and local review (when sych is installed)
sych config validate --repo .
sych review --worktree
```

You can also run steps 1–2 in one command with `flick run ci`, and format files automatically with `flick fmt`.
