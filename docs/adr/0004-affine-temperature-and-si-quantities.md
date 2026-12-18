---
status: accepted
---

# Separate affine `Temperature` from `Quantity d` with canonical SI storage

`Flint.Units` represents linear physical quantities as `opaque type Quantity d` stored in a single canonical SI base unit per phantom dimension (`Length`, `Mass`, `Area`, `Volume`, `Speed`, `Angle`, `Pressure`, `Energy`, `Power`, `Frequency`), while modeling `Temperature` and `TemperatureDelta` as separate opaque types. Because Celsius and Fahrenheit are affine scales with non-zero offsets, adding two temperatures (`20°C + 20°C`) is physically meaningless; separating `Temperature` from `TemperatureDelta` prevents that bug at compile time while keeping all other dimensions uniform under `Quantity d` without an `O(N^2)` conversion matrix.

## Consequences

- Cross-dimension arithmetic (`5 km + 3 kg`) and temperature-plus-temperature addition fail at compile time.
- All unit constructors reject `NaN` and infinite floats with `UnitError`, keeping quantities finite.
- Converting between two non-SI units routes through the canonical SI unit, trading a single IEEE-754 rounding step for linear code size and uniform semantics.
