# flick-flint

Pure-Flick 0.3 standard-library companion (`rogerok/flick-flint`) providing domain-typed utilities across 10 domains.

- Zero `foreign` declarations
- Zero third-party dependencies beyond Flick's implicit `std` 0.3 package
- Verified identically across `vm`, `js`, and `go` targets
- Strict default Flick lints with zero `[lint]` suppressions

Requires Flick `>=0.3, <0.4`.

## Installation

Add `flick-flint` from a git tag with the Flick CLI:

```sh
flick add flick-flint --git https://github.com/rogerok/flick-flint --tag v0.1.0
```

Or declare it directly in `flick.toml` and run `flick install`:

```toml
[dependencies]
flick-flint = { git = "https://github.com/rogerok/flick-flint", tag = "v0.1.0" }
```

## Quick Start

Import domain modules directly with qualified aliases (or import `Flint` for primary domain types and `Flint.version`):

```flick
import Flint.Calendar as Calendar
import Flint.Color as Color
import Flint.Format as Format
import Flint.Geo as Geo
import Flint.Money as Money
import Flint.Safe as Safe
import Flint.Semver as Semver
import Flint.Text as Text
import Flint.Units as Units
import Flint.Units.Length as Length
import Flint.Units.Temperature as Temperature
import Flint.Validate.Email as Email

// Normalized sRGB color parsing and WCAG 2.1 contrast check
let readable =
  match (Color.from_hex "#ff6f61", Color.from_hex "#111111") with
  | (Ok fg, Ok bg) -> Color.meets_wcag Color.AA fg bg
  | _ -> false

// Timezone-free civil dates and business-day arithmetic
let next_business_day =
  Calendar.parse_iso_date "2026-07-03"
    |> Result.map (Calendar.add_business_days 1)
    |> Result.map Calendar.to_iso_date // Ok "2026-07-06"

// Exact BigDecimal money and penny-exact allocation
let shares = Money.split 3 (Money.from_minor Money.usd 1000)
// Ok [3.34 USD, 3.33 USD, 3.33 USD]

// Dimension-tagged SI quantities and affine thermodynamic temperatures
let total_km =
  match (Length.kilometers 1.5, Length.meters 500.0) with
  | (Ok a, Ok b) -> Length.to_kilometers (Units.add a b)
  | _ -> 0.0

let boiling_f =
  Result.map Temperature.to_fahrenheit (Temperature.celsius 100.0) // Ok 212.0

// Pure-Flick spherical geometry returning Units.Quantity Length.Length
let london_paris_km =
  match (Geo.coord 51.5074 (-0.1278), Geo.coord 48.8566 2.3522) with
  | (Ok london, Ok paris) -> Length.to_kilometers (Geo.distance london paris)
  | _ -> 0.0

// Strict SemVer 2.0.0 range matching
let compatible =
  match (Semver.parse_range "^1.2.0", Semver.parse "1.4.2") with
  | (Ok range, Ok ver) -> Semver.satisfies range ver
  | _ -> false

// Structured identifiers, boundary guards, text transforms, and formatting
let contact = Email.parse "Ada@Example.ORG" |> Result.map Email.value // Ok "Ada@example.org"
let safe_next = Safe.parse_redirect_path "/dashboard?tab=overview"
let escaped = Safe.escape_html "<script>alert('xss')</script>"
let slug = Text.slugify "Café & Crème Brûlée!" // "cafe-creme-brulee"
let rank = Format.ordinal 21 // "21st"
```

## Domain Catalog

| Domain | Module(s) | Scope |
| --- | --- | --- |
| **Color** | `Flint.Color` | Opaque normalized sRGB + alpha `Color`, hex/RGB8/HSL/HSV/CSS parsing and formatting, Porter-Duff alpha compositing, lighten/darken/saturate/mix/grayscale/invert, WCAG 2.1 luminance & contrast (`contrast_ratio`, `meets_wcag`, `readable_text`), JSON codec. |
| **Calendar** | `Flint.Calendar` | Timezone-free proleptic Gregorian `CivilDate`, `CivilTime`, closed `DateRange`, `IsoWeek`, leap-year/quarter/ordinal conversions, weekend and holiday-aware business-day arithmetic, JSON codecs. |
| **Units** | `Flint.Units` + 11 submodules: `Length`, `Mass`, `Temperature`, `Area`, `Volume`, `Speed`, `Angle`, `Pressure`, `Energy`, `Power`, `Frequency` | Dimension-tagged SI `Quantity d` with compile-time dimension checking across 10 linear dimensions (`add`, `sub`, `scale`, `divide`, `ratio`, `approx_eq`), plus affine `Temperature` and signed `TemperatureDelta`, JSON codecs. |
| **Money** | `Flint.Money` | Exact `std.BigDecimal` `Money` bound to opaque ISO-4217 `Currency`, currency-mismatch errors, `HalfEven` banker's rounding, penny-exact `split` and weighted `allocate`, tax/discount/margin/compound-interest/loan helpers, JSON codecs. |
| **Text** | `Flint.Text` | `slugify`, `title_case`, `sentence_case`, whitespace and EOL normalization, `indent`/`dedent`, word wrapping, truncation (`truncate`, `truncate_words`, `truncate_middle`), masking (`mask_left`, `mask_right`, `mask_middle`, `mask_email`), word count, affix/delimiter helpers. |
| **Format** | `Flint.Format` | Deterministic, locale-independent formatting for grouped integers (`thousands`, `signed`, `ordinal`), decimals (`decimal`, `decimal_with`, `compact_number`, `percent`), English lists (`list_and`, `list_or`), signed durations (`duration_human`), and relative times (`relative_seconds`). |
| **Semver** | `Flint.Semver` | Strict SemVer 2.0.0 `Semver` and `PrereleaseId`, total precedence ordering (`Eq`/`Ord`/`Hash` ignoring build metadata + `exact_equal`), major/minor/patch bumps, npm/Cargo `VersionRange` (`^`, `~`, `=`, `<`, `<=`, `>`, `>=`, `*`, `\|\|`), JSON codecs. |
| **Geo** | `Flint.Geo` | Validated `Latitude`, `Longitude`, `Coord`, DMS conversion and formatting, pure-Flick spherical `distance` (returning `Units.Quantity Length.Length`), initial `bearing`, 8-wind `compass_point`, `destination`, `BoundingBox`, JSON codecs. |
| **Validate** | `Flint.Validate` + 10 identifier submodules (`Email`, `Uuid`, `Iban`, `CardNumber`, `Isbn`, `Slug`, `E164`, `Hex`, `Base64`, `Username`) + `Error` | Opaque structured identifiers proven valid by construction with canonical accessors, shared `ValidationError`, default PAN masking on `CardNumber`, and JSON codecs. |
| **Safe** | `Flint.Safe` | Security boundary guards: `escape_html`, `escape_html_attr`, `html_to_text`, `escape_csv_formula`, `SafeRedirectPath`, `SafeFilename`, `sanitize_header_value`, typed `Csp` and `Hsts` header builders, JSON codecs. |

The root [`Flint`](src/Flint.fl) module re-exports primary domain types alongside `Flint.version`.

### What Flint Intentionally Leaves to `std` and `http`

Per [ADR-0003](docs/adr/0003-complement-std-without-duplication.md), `flick-flint` does not reimplement capabilities already provided by Flick's `std` or official `http` packages:

- **Instants, time zones, typed durations, cron**: use `std.DateTime`, `std.Duration`, and `std.Cron` (`Flint.Calendar` models timezone-free civil values; `Flint.Format` provides string humanization only).
- **Digital storage sizes**: use `std.ByteSize` (`Flint.Units` models physical dimensions only).
- **Network addresses and hostnames**: use `std.Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`, `Host`, `SocketAddress`).
- **Identifier casing**: use `std.String` (`camel_case`, `pascal_case`, `snake_case`, `kebab_case`, `constant_case`, `config_case`, `no_case`); `Flint.Text` covers missing prose transforms (`title_case`, `sentence_case`, `slugify`).
- **Paths, Markdown, redaction, crypto, JWT, HTTP**: use `std.Path`, `std.Markdown`, `std.Redacted`, `std.Crypto`, `std.Jwt`, and the official `http` package.

## Architecture & Quality

- **Single pure-Flick package**: shipped as one `kind = "lib"` package without a compiler plugin ([ADR-0001](docs/adr/0001-single-pure-library-without-plugin.md)); spherical trigonometry runs in pure Flick under `Flint.Internal.Math` ([ADR-0006](docs/adr/0006-pure-flick-trigonometry.md)).
- **Opaque domain types**: every invariant-bearing type is an `opaque type` with explicit `parse -> Result <DomainError> T` (or smart constructors) rather than `refined type`, ensuring full portability to `go` without `FLICK-P012` ([ADR-0002](docs/adr/0002-opaque-types-over-refined-types.md)).
- **Type-safe physical & financial math**: phantom SI dimensions separate incompatible units and affine `Temperature` from `TemperatureDelta` ([ADR-0004](docs/adr/0004-affine-temperature-and-si-quantities.md)); `Money` is backed by `std.BigDecimal` with `HalfEven` rounding and zero-drift allocation ([ADR-0005](docs/adr/0005-bigdecimal-money-and-exact-allocation.md)).
- **JSON codecs**: primary domain types expose `PureCodec Json T` codecs via `Codec.transform_result`.
- **Unweakened lints & verification**: zero `[lint]` suppressions in `flick.toml`, zero `let assert`, unit tests plus `Test.property` invariant suites across all domains, and checkable `///` documentation examples.
- **Evidence-based review policy**: repository invariants (`FLINT-01`..`FLINT-06`) are codified in [`.sych/rules.yaml`](.sych/rules.yaml) and [`.sych/contracts/library-invariants.md`](.sych/contracts/library-invariants.md).

## Commands

| Command | Purpose |
| --- | --- |
| `flick check --warnings-as-errors` | Type-check and lint all source and test modules with warnings treated as errors |
| `flick fmt --check` | Verify canonical Flick formatting |
| `flick test --forbid-only --target vm` | Run full unit and property test suite on the Flick VM |
| `flick test --forbid-only --target go` | Compile and run full test suite on the Go target |
| `flick test --forbid-only --target js` | Compile and run full test suite on the JavaScript target |
| `flick run ci` | Run `[scripts].ci` (`@lint`, `@test-vm`, `@test-go`, `@test-js`) |
| `flick doc --check-examples --out-dir .flick/doc-check --target vm` | Verify fenced Flick examples in public `///` doc-comments |
| `flick pack --out-dir .flick/pack` | Build the deterministic release source tarball and print its SHA-256 |
| `sych config validate --repo .` | Validate `.sych/` review configuration, rules, and contract hashes |
| `sych review` | Run local evidence-based policy review against `.sych/rules.yaml` |

## Documentation & License

- [GLOSSARY.md](GLOSSARY.md) — canonical domain terminology and avoided synonyms
- [docs/adr/](docs/adr/) — architectural decision records (`0001`–`0006`)
- [CONTRIBUTING.md](CONTRIBUTING.md) — contributor workflow, policy rules, and verification checklist
- [LICENSE](LICENSE) — MIT License
