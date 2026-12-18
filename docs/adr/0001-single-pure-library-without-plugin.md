---
status: accepted
---

# Single pure-Flick library package without a compiler plugin in v0.1

We ship `flick-flint` as one `kind = "lib"` package (`[package]` in `flick.toml`) with cohesive domain modules and a root `Flint` facade (`exposing (module ...)`), rather than a multi-package workspace or a WebAssembly compiler plugin. Flick only compiles reachable library code for a consumer's target, so a single package avoids unnecessary bloat while letting domains share `private module Flint.Internal.*` helpers cleanly and package into a single deterministic `flick pack` tarball.

## Considered Options

- **Multi-package `[workspace]` (`packages/<domain>`)**: rejected for v0.1 because independent `flick pack` tarballs cannot carry relative `path` dependencies across sibling packages, forcing either code duplication or cross-tag version pinning between domains.
- **Flick compiler WASM plugin (`flick:plugin/plugin@0.6.0`)**: deferred because compile-time DSL blocks/literals couple the library to `plugin-sdk`, `flick-wit`, and an alpha WIT ABI (`0.6.0`). A separate optional plugin package can layer compile-time literals on top of `flick-flint` later without breaking the core library.

## Consequences

- Flick 0.3.0 does not yet support `exposing (module M)` (`FLICK-S007`), so `Flint`, `Flint.Units`, and `Flint.Validate` re-export shared types and operations while consumers import domain modules directly (`import Flint.Color as Color`).
