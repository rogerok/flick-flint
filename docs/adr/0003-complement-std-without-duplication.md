---
status: accepted
---

# Complement `std` 0.3 without duplicating official packages

`flick-flint` depends solely on `std = "0.3.0"` with zero `foreign` bindings and deliberately omits domains already covered by Flick's `std` and official `http` packages (`DateTime` instants/timezones, `Duration` typed duration values, `Cron`, `ByteSize`, `Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`), `Path`, `Markdown`, `Redacted`, `Jwt`, `Crypto`, `Http.*`, and the 7 `std.String` casing functions: `camel_case`, `pascal_case`, `snake_case`, `kebab_case`, `constant_case`, `config_case`, `no_case`). This keeps the dependency graph minimal and 100% portable across `js`, `vm`, and `go` targets while avoiding incompatible parallel APIs.

## Consequences

- `Flint.Calendar` models timezone-free civil dates and times rather than instants.
- `Flint.Units` covers physical quantities and omits digital byte storage (`std.ByteSize`).
- `Flint.Format` omits byte sizes (`std.ByteSize`) while providing human-readable string formatting and humanization (`duration_human` for signed whole seconds, `relative_seconds` for English relative-time phrases) that complement `std.Duration` without reimplementing a typed duration domain.
- `Flint.Validate` omits network addresses and hostnames already covered by `std.Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`).
- `Flint.Text` omits case conversions already present in `std.String` (`camel_case`, `pascal_case`, `snake_case`, `kebab_case`, `constant_case`, `config_case`, `no_case`) and focuses on missing operations (`title_case`, `sentence_case`, `slugify`, wrapping, truncation, indentation, masking).
