# PROHIBITED CONTENT CHECKLIST

This CSP is a clean-room artifact. The following content MUST NOT be
used, referenced, or copied during implementation or test creation.

## 1. Code Prohibition
- Source code from the original repository
- Snippets, algorithms, or function bodies derived from the original
- Internal variable names or helper function names
- Comments or inline documentation from the original code

## 2. Documentation Prohibition
- Verbatim README text from the original repository
- Original usage examples copied verbatim
- Original inline documentation or comments

## 3. Test Prohibition
- Original test files or test cases
- Original test data or fixtures
- Property-based test statements copied from the original

## 4. Implementation Details Prohibition
- Specific algorithms or optimization strategies used in the original
- Internal caching mechanisms or data structures from the original
- Implementation-specific control flow copied from the original

## 5. Constants and Magic Numbers
- Any constants copied from the original implementation
- Any numeric thresholds derived from the original code

## 6. Regular Expressions
- Any regex patterns copied or translated from the original

## 7. Error Messages
- Error strings or phrasing copied from the original

## 8. Configuration
- Original build scripts or configuration files
- Original CI or tooling configs

## 9. Naming Conventions
- Internal naming conventions from the original codebase
- File layout copied directly from the original repository

## 10. Code Style
- Formatting and style rules copied from the original repository

## 11. Architecture
- Architectural diagrams or internal module structure copied verbatim
- Internal file names other than the public entry point

## 12. Verification Checklist
- [ ] No original source code was consulted during implementation.
- [ ] No original tests were used or adapted.
- [ ] No original documentation text was copied.
- [ ] No internal algorithm details were used.

## 13. What IS Allowed
- Public API names and signatures as documented in this CSP.
- Behavioral descriptions expressed in new wording.
- Independently created examples that demonstrate behavior.
- Independently created tests based on this CSP.
