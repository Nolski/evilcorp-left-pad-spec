# AMBIGUITIES AND ASSUMPTIONS: left-pad

This document records ambiguities found during analysis and the
assumptions used to resolve them in the specification.

## AMB-001: Non-integer target length
- Ambiguity: No explicit definition for fractional `len` values.
- Missing Detail: Whether to round, floor, or reject.
- Assumption (ASM-001): Truncate toward zero after computing pad length.
- Impact/Risk: Implementations using rounding could differ on edge cases.

## AMB-002: Extremely large target length
- Ambiguity: Behavior for `len` values beyond 32-bit range.
- Missing Detail: Expected output or safety limits.
- Assumption (ASM-002): Behavior is defined only for pad length within
  [0, 2^31 - 1]. Outside this range, treat as out of scope.
- Impact/Risk: Implementations may choose to return the original string
  or throw errors for extreme values.

## AMB-003: Non-finite target length
- Ambiguity: Behavior for `NaN` or `Infinity` `len`.
- Missing Detail: Whether to pad or return original string.
- Assumption (ASM-003): Treat non-finite lengths as no padding and
  return the coerced input string.
- Impact/Risk: Alternative implementations might throw for NaN.

## AMB-004: Accepted input types
- Ambiguity: Type definitions mention string and number, but runtime
  behavior could accept any values via coercion.
- Missing Detail: Whether other types are supported.
- Assumption (ASM-004): Accept any value for `str` and `ch` and coerce
  using standard JavaScript ToString semantics.
- Impact/Risk: A stricter implementation might reject booleans or objects.

## AMB-005: Multi-character pad units
- Ambiguity: Documentation suggests a single char but does not clarify
  output length when `ch` has length greater than 1.
- Missing Detail: Whether to truncate to target length.
- Assumption (ASM-005): Repeat the entire pad unit `padLen` times with
  no truncation, even if output exceeds target length.
- Impact/Risk: Implementations that truncate may differ from this spec.

## AMB-006: Falsy pad values
- Ambiguity: Which falsy values default to space.
- Missing Detail: Whether numeric 0 should default or be preserved.
- Assumption (ASM-006): All falsy values except numeric 0 default to
  a single space; numeric 0 is preserved.
- Impact/Risk: If 0 is treated as falsy default, numeric padding differs.
