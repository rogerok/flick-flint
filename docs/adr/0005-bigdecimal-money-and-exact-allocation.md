---
status: accepted
---

# Back `Money` with `std.BigDecimal` and penny-exact allocation

`Flint.Money` stores monetary amounts using `std.BigDecimal` paired with an opaque ISO-4217 `Currency`, defaulting percentage/tax/interest rounding to `HalfEven` (banker's rounding) with explicit `RoundingMode` variants and offering penny-exact `split`/`allocate`. Unlike integer minor-unit representations, `std.BigDecimal` is natively supported across Flick's `js`, `go`, and `vm` backends and handles sub-cent unit prices, exchange rates, and arbitrary currency precisions (`0`, `2`, `3` decimals) without fixed-width integer overflow.

## Considered Options

- **Integer minor units (`Int` / `BigInt` cents)**: rejected because fractional unit prices and interest formulas still require decimal scaling and rounding rules, while `Int` is 32-bit in Flick and risks overflow on large ledgers.
- **`Float`**: rejected because binary floating point introduces representation drift on base-10 currency amounts.
