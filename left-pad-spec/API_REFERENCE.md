# API REFERENCE: left-pad

## String Utilities

### leftPad(str, len, ch?)

Signature
- leftPad(str: any, len: number, ch?: any) -> string

Purpose
- Returns a string padded on the left to reach a target length.

Parameters
- str (any, required)
  - The value to pad. It is coerced to a string.
  - Examples of coercion:
    - null -> "null"
    - true -> "true"

- len (number, required)
  - The target total length in UTF-16 code units.
  - If the target length is less than or equal to the coerced string
    length, no padding is applied.

- ch (any, optional)
  - The pad unit used for repetition on the left.
  - If omitted or falsy (except numeric 0), defaults to a single space.
  - After defaulting, it is coerced to a string.
  - If its length is greater than 1, the output may exceed the target
    length.

Returns
- string
  - The left-padded string or the original coerced string if no padding
    is required.

Behavior
- The input `str` is coerced to a string before any length checks.
- The padding length is `len - str.length`.
- If padding length is not a positive integer, the original coerced
  string is returned.
- The pad unit is repeated `padLen` times as a unit, then prepended.
- No truncation is applied to match the target length when the pad unit
  has multiple characters.

Error Conditions
- The function does not throw its own errors.
- Exceptions from user-defined coercion logic (toString/valueOf)
  propagate to the caller.

Side Effects
- None, except potential side effects from coercion.

Examples (Conceptual)
- leftPad("cat", 6, ".") -> "...cat"
- leftPad("cat", 2) -> "cat"
- leftPad(42, 5, "0") -> "00042"
- leftPad("x", 3, 0) -> "00x"
- leftPad("hi", 4, "ab") -> "ababhi"

Chaining API
- Not applicable. The library exposes a single function.

Utility Functions
- None.

Functional Programming Variant
- Not applicable.
