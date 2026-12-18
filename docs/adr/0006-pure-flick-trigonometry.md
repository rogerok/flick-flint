---
status: accepted
---

# Pure-Flick trigonometry in `Flint.Internal.Math` instead of `foreign` bindings

Flick 0.3's `Float` module provides `pi`, `sqrt`, `log`, and `**`, but not trigonometric functions (`sin`, `cos`, `atan2`, `asin`) needed by `Flint.Geo`. Rather than introducing target-specific `foreign` bindings to JS `Math.*` and Go `math.*` (which would violate ADR-0003 and require per-target native tables), we implement range-reduced polynomial trigonometry in `private module Flint.Internal.Math` in pure Flick.

## Consequences

- `Flint.Geo` stays 100% pure Flick with identical, deterministic results on `js`, `vm`, and `go`.
- If Flick's `std` later adds cross-target `Float.sin`/`cos`/`atan2`/`asin`, `Flint.Internal.Math` can delegate to `std` with zero public API changes.
