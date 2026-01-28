# REQUIREMENTS REGISTER: left-pad

## Module Export Requirements

- REQ-001
  - Source: SPECIFICATION.md Section 2
  - Requirement: The library MUST export a single function via CommonJS.
  - Acceptance: `require("left-pad")` returns a callable function.

- REQ-002
  - Source: SPECIFICATION.md Section 2
  - Requirement: The CommonJS export MUST be the leftPad function itself.
  - Acceptance: No additional wrapping object is required.

- REQ-003
  - Source: SPECIFICATION.md Section 2
  - Requirement: No global variables or globals exports MUST be created.
  - Acceptance: Global scope remains unchanged after loading.

- REQ-004
  - Source: ARCHITECTURE.md Module Export Strategy
  - Requirement: ESM support is optional and out of scope.
  - Acceptance: CommonJS usage works without ESM features.

## Core API Structure Requirements

- REQ-010
  - Source: API_REFERENCE.md leftPad
  - Requirement: The public API MUST include `leftPad(str, len, ch?)`.
  - Acceptance: The function exists and is callable with 2 or 3 args.

- REQ-011
  - Source: SPECIFICATION.md Section 3
  - Requirement: The function MUST return a string.
  - Acceptance: `typeof leftPad(...) === "string"` for defined inputs.

## Behavioral Contract Requirements

- REQ-020
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: `str` MUST be coerced to a string before length checks.
  - Acceptance: `leftPad(null, 5, ".")` uses "null" as the base string.

- REQ-021
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: The padding length MUST be `len - s.length`.
  - Acceptance: For s length 3 and len 5, pad length is 2.

- REQ-022
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: If pad length <= 0, the function MUST return `s`.
  - Acceptance: `leftPad("abc", 2)` returns "abc".

- REQ-023
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: If pad length is not finite, return `s`.
  - Acceptance: `leftPad("abc", NaN)` returns "abc".

- REQ-024
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: Non-integer pad length MUST be truncated toward zero.
  - Acceptance: `leftPad("ab", 4.9, ".")` pads with 2 units.

- REQ-025
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: `ch` defaults to a single space when falsy except 0.
  - Acceptance: `leftPad("ab", 4, "")` equals `leftPad("ab", 4, " ")`.

- REQ-026
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: Numeric 0 for `ch` MUST be treated as "0".
  - Acceptance: `leftPad("ab", 4, 0)` returns "00ab".

- REQ-027
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: `ch` MUST be coerced to string after defaulting.
  - Acceptance: `leftPad("ab", 4, true)` pads with "true".

- REQ-028
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: The output MUST end with the coerced `str`.
  - Acceptance: Output suffix equals `s` for all defined inputs.

- REQ-029
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: If padding is applied, output MUST begin with repeated
    pad units.
  - Acceptance: Prefix consists of `padLen` copies of `pad`.

- REQ-030
  - Source: SPECIFICATION.md Section 3.3
  - Requirement: No truncation is applied for multi-character `ch`.
  - Acceptance: `leftPad("hi", 4, "ab")` returns "ababhi".

- REQ-031
  - Source: SPECIFICATION.md Section 3.5
  - Requirement: String length MUST be based on UTF-16 code units.
  - Acceptance: Surrogate pairs count as length 2.

- REQ-032
  - Source: SPECIFICATION.md Section 3.4
  - Requirement: The function MUST NOT throw its own errors.
  - Acceptance: Errors only arise from coercion of inputs.

## Performance Requirements

- REQ-040
  - Source: SPECIFICATION.md Section 5
  - Requirement: Runtime must be proportional to output size.
  - Acceptance: Implementation does not exceed O(n) in output size.

- REQ-041
  - Source: SPECIFICATION.md Section 5
  - Requirement: Memory usage must be proportional to output size.
  - Acceptance: No super-linear auxiliary memory allocations.

## Security Requirements

- REQ-050
  - Source: SPECIFICATION.md Section 7
  - Requirement: No I/O or dynamic code execution is allowed.
  - Acceptance: No fs/network/eval usage is introduced.

- REQ-051
  - Source: SPECIFICATION.md Section 7
  - Requirement: Inputs and prototypes MUST NOT be mutated.
  - Acceptance: Input objects remain unchanged after execution.

## Testing Requirements

- REQ-060
  - Source: SPECIFICATION.md Section 8
  - Requirement: Unit tests MUST cover edge cases in Section 3.5.
  - Acceptance: Tests exist for null/undefined, falsy `ch`, and negative len.

- REQ-061
  - Source: SPECIFICATION.md Section 8
  - Requirement: Property-based tests MUST cover invariant properties.
  - Acceptance: Automated random tests validate prefix/suffix invariants.

- REQ-062
  - Source: SPECIFICATION.md Section 8
  - Requirement: Compatibility tests MUST verify CommonJS export.
  - Acceptance: A test asserts require returns a function.

## Documentation Requirements

- REQ-070
  - Source: README.md Key Principles
  - Requirement: Documentation MUST state behavioral compliance goals.
  - Acceptance: README includes compliance guidance.

- REQ-071
  - Source: PROHIBITED_CONTENT.md
  - Requirement: Implementation MUST avoid prohibited content usage.
  - Acceptance: Code review finds no copied source or tests.
