# ADO#29853: Add two numbers

## Goal & Scope

Provide a reusable JavaScript operation that accepts two integer numbers and returns their sum. The supplied work item has no acceptance criteria beyond its description.

In scope:

- Implement a callable `add(a, b)` function.
- Add automated coverage for successful addition and input/result boundaries.

No user interface, command-line interface, persistence, decimal arithmetic, or external integration is specified.

## Technical Design

### Affected JavaScript modules

The repository snapshot contains only a README and factory configuration; it has no JavaScript source, package manifest, or test setup. Proposed files are:

- `src/add.js` — export a pure `add(a, b)` function. Require both operands to be JavaScript safe integers, add them, and return the result when it is also a safe integer. Reject operands that are not safe integers with `TypeError`; reject a sum outside the safe-integer range with `RangeError`.
- `test/add.test.js` — test valid sums, invalid operands, and an out-of-range result using the project’s chosen JavaScript test runner.

The operation is synchronous and has no side effects. The exact export syntax, module system, runtime, and test runner remain to be selected when JavaScript project infrastructure is established. No existing module can be identified for integration in this repository snapshot.

### Verification approach

Automated tests should cover positive values, zero, negative values, and mixed signs. They should verify rejection of fractional, non-numeric, and unsafe-integer operands, as well as rejection when two individually safe operands produce an unsafe sum. Run these tests using the JavaScript runtime and test command established for the project.

## Acceptance Criteria

- For two safe integer operands whose sum is safe, `add(a, b)` returns the exact sum.
- Automated tests cover positive, zero, negative, and mixed-sign addition.
- Automated tests verify that fractional, non-numeric, and unsafe-integer operands are rejected with `TypeError`.
- Automated tests verify that a result outside the safe-integer range is rejected with `RangeError`.
- The automated tests pass in the project’s configured JavaScript environment.

## Sandbox Validation

- Run the automated unit tests in the configured JavaScript environment.
- Confirm the tests exercise at least one invalid-input rejection and an out-of-range sum.
- The current snapshot provides no sandbox-specific command, runtime, or test setup; implementation should record and use the selected runtime and test command.

## Open Questions & Assumptions

- **Assumption:** A reusable JavaScript function is the intended interface; the work item does not identify a caller or interface.
- **Assumption:** “Integer” means JavaScript safe integer, and exact representation is required. The requested numeric range is otherwise unspecified.
- **Assumption:** Invalid operands produce `TypeError`, and sums outside the safe-integer range produce `RangeError`; the work item does not define error behavior.
- **Assumption:** `src/add.js` and `test/add.test.js` are suitable paths. The repository has no source layout, package manifest, module convention, runtime, or test runner to confirm them.
- The supplied snapshot contains no acceptance criteria, comments, or revision feedback.
- No project skills were found.
