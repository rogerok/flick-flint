---
status: accepted
---

# Complement `std` 0.3 without duplicating official packages

`flick-flint` depends solely on `std = "0.3.0"` with zero `foreign` bindings and deliberately omits domains already covered by Flick's `std` and official `http` packages (`DateTime` instants/timezones, `Duration`, `Cron`, `ByteSize`, `Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`), `Path`, `Markdown`, `Redacted`, `Jwt`, `Crypto`, `Http.*`, `String.*_case`). This keeps the dependency graph minimal and 100% portable across `js`, `vm`, and `go` targets while avoiding incompatible parallel APIs.

## Consequences

- `Flint.Calendar` models timezone-free civil dates and times rather than instants.
- `Flint.Units` covers physical quantities and omits digital byte storage (`std.ByteSize`).
- `Flint.Validate` omits network addresses and hostnames already covered by `std.Net` (`IpAddress`, `IpNetwork`, `MacAddress`, `DomainName`).
- `Flint.Text` omits case conversions already present in `std.String` (`camel_case`, `snake_case`, `kebab_case`, `pascal_case`, `constant_case`) and focuses on missing operations (`slugify`, wrapping, truncation, indentation, masking).
