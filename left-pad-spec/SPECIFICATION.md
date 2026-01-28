# SPECIFICATION: left-pad

## 1. Problem Statement and Scope Boundaries

Problem Statement
- Provide a function that left-pads a value to a target length by
  prepending a pad string, returning a string result.

Scope Boundaries
In scope:
- A single public function `leftPad` with CommonJS export.
- Input coercion to string for the value to be padded.
- Optional pad string behavior with a default of a single space.

Out of scope:
- Any additional utilities, chaining APIs, or global exports.
- Localization, encoding conversion, or locale-sensitive behavior.
- Validation frameworks or argument type enforcement beyond coercion.

Version Compatibility Targets
- Compatible with left-pad behavior as commonly used in version 1.3.x.

## 2. External Interfaces

Module Export Formats
- CommonJS: `module.exports = leftPad`.
- TypeScript definition file is recommended but not required by runtime.

Public API Structure
- Function: leftPad(str, len, ch?)
  - Returns a string.

Configuration Options
- None.

Function Categories
- String utilities: [leftPad]

## 3. Behavioral Contracts

### 3.1 Preconditions
General
- The function accepts any value for `str` and `ch`.
- The function accepts any value for `len` but only defines behavior
  for finite numbers where the computed padding length is within the
  32-bit signed integer range.

Type-Specific
- `str` and `ch` are coerced to strings using standard JavaScript
  string coercion (equivalent to `String(value)`).
- `len` is coerced to a number using standard JavaScript numeric
  coercion (equivalent to `Number(value)`).

### 3.2 Postconditions
Return Value Guarantees
- Returns a string.
- If padding is required, the result ends with the coerced `str`.
- If no padding is required, the result equals the coerced `str`.

Side Effects
- No external side effects.
- Note: coercion of `str` or `ch` may invoke user-defined `toString`
  or `valueOf`, which may have side effects outside this function.

### 3.3 Invariants
Type Coercion Rules
- `str` is coerced to a string before length calculations.
- `ch` is coerced to a string after defaulting behavior is applied.
- The length of `str` is the JavaScript string length in UTF-16
  code units.

Default Pad Character
- If `ch` is not provided or is falsy (per JavaScript truthiness),
  except when `ch` is numeric 0, then `ch` defaults to a single
  space character.
- If `ch` is numeric 0, it is treated as a valid pad string and
  coerced to "0".

Padding Length
- Let `s` be the coerced `str`.
- Let `target` be the numeric `len`.
- Let `padLen = target - s.length`.
- If `padLen <= 0`, return `s` unchanged.
- If `padLen` is not a finite number, return `s` unchanged.
- If `padLen` is not an integer, it is truncated toward zero
  before padding is applied.
- Behavior is defined for `padLen` in [0, 2^31 - 1]. Values outside
  this range are considered out of scope.

Pad String Behavior
- Let `pad` be the coerced `ch` after defaulting.
- The pad string is repeated `padLen` times as a unit.
- No truncation is performed; if `pad` has length greater than 1,
  the output length may exceed `target`.

### 3.4 Error Cases
- The function does not throw its own errors.
- Any errors thrown during coercion of `str` or `ch` propagate to
  the caller.

### 3.5 Edge Cases
- `str` is `null` or `undefined`: coerces to "null" or "undefined".
- `len` is `null` or `undefined`: coerces to `0` or `NaN`; the
  function returns the coerced `str`.
- `len` is negative: returns the coerced `str`.
- `len` is `NaN` or `Infinity`: returns the coerced `str`.
- `ch` is `''`, `false`, `null`, `undefined`, or `NaN`: defaults
  to a single space.
- `ch` is `0`: uses "0".
- `ch` length greater than 1: output may exceed `target`.
- Characters outside the BMP are treated as two code units when
  computing lengths.

## 4. Data Model

Serialization Formats
- Input and output are JavaScript strings (UTF-16 code units).

Canonicalization Rules
- `str` and `ch` are coerced using standard JavaScript ToString.

Ordering Rules
- The output preserves `str` as a suffix.
- The prefix is composed of repeated `pad` units.

Type System
- Runtime accepts any values; behavior is defined by coercion rules.

## 5. Performance and Resource Envelopes

Time Complexity
- O(padLen * pad.length) in the size of produced output.

Space Complexity
- O(padLen * pad.length + s.length) for the result.

Latency Bounds
- No explicit latency requirement; must be proportional to output size.

Memory Ceilings
- No explicit ceilings; implementation should avoid unbounded
  temporary allocations beyond the output size.

## 6. Interoperability Constraints

Standards Compliance
- ECMAScript string and number coercion semantics.

Environment Detection
- None required.

Module Systems
- CommonJS required; other formats are optional and out of scope.

## 7. Security Properties

Input Validation Requirements
- No additional validation beyond coercion is required.

Prototype Pollution Prevention
- The function must not mutate any inputs or prototypes.

Threat Assumptions
- Inputs may be untrusted; output is a pure string.
- Coercion may execute user-defined code.

Safe Defaults
- Default pad string is a single space.

Resource Limits
- Implementations should guard against extreme `padLen` if needed,
  but behavior for values outside the defined range is out of scope.

## 8. Test Suite Specification

Test Categories
- Unit tests for edge cases described in Section 3.5.
- Compatibility tests for CommonJS export behavior.
- Property-based tests for invariants:
  - Output ends with coerced `str`.
  - Output begins with repeated `pad` units when padding occurs.
  - Output length equals `s.length` when padding is not required.

Property-Based Testing Requirements
- Generate random strings, lengths, and pad units.
- Validate invariants without copying original tests.

Coverage Requirements
- All behavioral rules in Section 3 must be covered.

## 9. Prohibited Content Checklist

Prohibited Content
- Any original source code, tests, or comments from the source repository.
- Any verbatim documentation text from the source repository.
- Internal variable names or algorithm-specific details from the source.

Allowed Content
- Public API names, signatures, and behavioral descriptions
  expressed in new wording.
