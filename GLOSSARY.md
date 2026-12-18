# Flint

A pure-Flick standard-library companion providing domain-typed utilities for everyday application logic without duplicating Flick's `std` or `http` packages.

## Structure

**Domain**:
A cohesive subject area exposed directly under `Flint` (such as `Flint.Color`, `Flint.Calendar`, or `Flint.Money`), owning its own value types, errors, and contracts.
_Avoid_: Category, helper pack, utility bucket, snippet

## Calendar

**Civil Date**:
A calendar date in the proleptic Gregorian calendar (`year`, `month`, `day`) with no time zone and no instant semantics, distinct from `std.DateTime`.
_Avoid_: Date, timestamp, instant, date-time

**Civil Time**:
A wall-clock time of day (`hour`, `minute`, `second`, `millisecond`) with no calendar date and no time zone.
_Avoid_: Time, clock, instant

**Date Range**:
A closed calendar interval `[start, end]` of two civil dates where `start` is never after `end`.
_Avoid_: Period, span, window

**ISO Week**:
A week-numbering year and week index (`1..53`) defined by ISO 8601, where week 1 contains the year's first Thursday.
_Avoid_: Calendar week, week number

**Business Day**:
A civil date that falls on Monday through Friday and is not excluded by a caller-supplied holiday predicate.
_Avoid_: Workday, weekday (when holidays are considered)

## Units

**Quantity**:
A finite physical magnitude tagged with a single physical dimension, comparable and additive only within that dimension.
_Avoid_: Measurement, raw value, unit float

**Dimension**:
A physical kind such as length, mass, area, volume, speed, angle, pressure, energy, power, or frequency that constrains compatible quantities.
_Avoid_: Unit type, category

**Temperature**:
A point on an absolute thermodynamic temperature scale (an affine point, not a vector), which cannot be added to another temperature.
_Avoid_: Thermal quantity, degrees

**Temperature Delta**:
A signed difference between two temperatures, which can be added to or subtracted from a temperature.
_Avoid_: Temperature offset, thermal unit

## Money

**Currency**:
An ISO-4217 three-letter currency code paired with its standard number of minor decimal digits.
_Avoid_: Currency string, ticker, symbol

**Money**:
An exact decimal monetary amount bound to a single currency; operations across mismatched currencies fail explicitly.
_Avoid_: Price, cash, amount

**Allocation**:
An exact partition of a monetary amount into equal parts or weighted shares whose sum equals the original amount down to the smallest minor unit, with zero rounding drift.
_Avoid_: Naive split, division

## Color

**Color**:
A point in normalized sRGB color space with an alpha opacity channel, convertible across hex, 8-bit RGB, HSL, HSV, and CSS notations.
_Avoid_: Hex string, RGB tuple

**Contrast Ratio**:
The WCAG 2.1 luminance ratio between a foreground color (composited over the background when translucent) and an opaque background color.
_Avoid_: Brightness difference, readability score

## Geo

**Coordinate**:
A validated geographic point on WGS-84-style spherical Earth consisting of a latitude in `[-90, 90]` and a longitude in `[-180, 180]`.
_Avoid_: Point, lat-lon tuple, GPS pair

**Bearing**:
An initial clockwise compass azimuth in degrees `[0, 360)` from true north along a great-circle path between two coordinates.
_Avoid_: Heading, direction angle

**Bounding Box**:
An axis-aligned geographic rectangle defined by minimum and maximum latitude and longitude bounds around a region.
_Avoid_: Geo rect, viewport

## Semver

**Semantic Version**:
A version identifier conforming strictly to SemVer 2.0.0 (`major`, `minor`, `patch`, optional prerelease identifiers, optional build metadata).
_Avoid_: Version string, release tag

**Version Range**:
A boolean predicate over semantic versions expressed as OR-joined conjunctions of comparator constraints (`^`, `~`, `=`, `<`, `<=`, `>`, `>=`, `*`).
_Avoid_: Version pattern, semver spec

## Validate & Safe

**Structured Identifier**:
A canonicalized domain format parsed by `Flint.Validate` (such as an email address, UUID, IBAN, payment card number, ISBN, slug, E.164 phone number, hexadecimal string, Base64 string, or username; network addresses and domain names are covered by `std.Net` as `IpAddress`, `IpNetwork`, `MacAddress`, and `DomainName`) whose validity is proven by construction.
_Avoid_: Validator, boolean check

**Boundary Guard**:
An input or output defense in `Flint.Safe` that neutralizes injection or traversal hazards (HTML/XSS, CSV formula injection, open redirects, path traversal, or CRLF header injection).
_Avoid_: Validator, string cleaner
