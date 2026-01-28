# USER INTERACTION GUIDE: left-pad

## Basic Usage
The library provides a single function to left-pad values.

Conceptual examples:
- leftPad("dog", 5, ".") -> "..dog"
- leftPad("dog", 3) -> "dog"
- leftPad(7, 4, "0") -> "0007"

## Module Loading Patterns
CommonJS:
- const leftPad = require("left-pad")

ESM (interop, optional):
- import leftPad from "left-pad"

## Value Coercion Patterns
- Any input for `str` is converted to a string:
  - leftPad(true, 6) -> "  true"
  - leftPad(null, 6, ".") -> "..null"

## Pad Unit Patterns
- Default pad unit is a space:
  - leftPad("hi", 4) -> "  hi"
- Numeric 0 is preserved:
  - leftPad("hi", 4, 0) -> "00hi"
- Multi-character pad units are repeated:
  - leftPad("hi", 4, "ab") -> "ababhi"

## Common Patterns
- Aligning console output:
  - leftPad("42", 5, " ") -> "   42"
- Normalizing identifiers:
  - leftPad("A9", 6, "0") -> "0000A9"

## Best Practices
- Use a single-character pad unit for predictable lengths.
- Use explicit pad units instead of relying on default where possible.
- Avoid extremely large target lengths to prevent excessive memory use.
