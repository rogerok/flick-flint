---
status: accepted
---

# Use opaque types with `parse`/`value` instead of `refined type`

All invariant-bearing domain types in `flick-flint` are encoded as `opaque` types (hiding constructors) paired with `parse : ... -> Result <DomainError> T` and an explicit accessor (`value` or field getters), instead of Flick's `refined type`. Flick 0.3's Go backend rejects `refined type` with `FLICK-P012`, whereas `opaque` ADTs compile across `js`, `vm`, and `go` — and small non-recursive ADTs unbox into allocation-free value structs on Go.

## Consequences

- We give up compile-time checking of constant literals provided by `refined type` (until either Go supports `refined type` or an optional companion plugin adds compile-time literal blocks).
- Every validated domain type has a uniform, explicit `Result` error channel explaining *why* parsing failed, rather than collapsing failures into `Bool` or untyped messages.
