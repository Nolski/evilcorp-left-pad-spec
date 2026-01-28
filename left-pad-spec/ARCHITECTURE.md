# ARCHITECTURE: left-pad

## Overview
left-pad is a minimal utility library that exposes a single function
for left-padding strings. The architecture is intentionally simple and
centered around one public entry point.

## High-Level Architecture
Suggested project layout for a clean-room implementation:
- index.js (or equivalent): public entry point exporting leftPad
- index.d.ts (optional): TypeScript type definitions
- test/ or tests/: unit and property-based tests

## Core Components

Padding Function
- Computes required padding length based on the target length and the
  coerced string length.
- Applies defaulting rules for the pad unit.
- Builds and prepends the repeated pad unit.

Type Coercion
- Uses standard JavaScript coercion rules for strings and numbers.

## Module Organization
- A single module exports the function as the default CommonJS export.
- No internal submodules are required.

## Chaining Architecture
- Not applicable. No wrappers or chaining.

## Module Export Strategy
- CommonJS export (`module.exports = leftPad`) is required.
- ESM interop may be added by the implementer if desired.

## Property Path System
- Not applicable.

## Circular Reference Handling
- Not applicable.

## Performance Optimizations
- Performance should be proportional to output size.
- No specific algorithm is required; any correct implementation is valid.

## Security Considerations
- Do not use eval or dynamic code generation.
- Do not mutate inputs or global state.
- Be aware that coercion can execute user code.

## Testing Architecture
- Unit tests for explicit edge cases.
- Property-based tests for invariants about prefix and suffix.

## Build System
- No build system is required. A simple Node package is sufficient.

## Dependencies
- No runtime dependencies are required.

## Extension Points
- None. The library should remain a single function export.
