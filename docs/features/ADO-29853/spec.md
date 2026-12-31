# ADO#29853: Add two numbers

## Goal & Scope

Provide a reusable JavaScript operation that adds two integer values and returns their sum. The work item asks for the ability to add two integer numbers but does not identify a caller or user interface, so this specification proposes a small callable utility.

In scope:

- Accept two integer operands and return their sum.
- Reject unsupported operands and sums that cannot be represented exactly under the proposed JavaScript safe-integer policy.
- Add automated tests for the supported behavior and error cases.

Out of scope: a user interface, persistence, decimal arithmetic, and integration with an external service.

## Technical Design

### Affected JavaScript modules

Repository inspection found no existing JavaScript modules, package manifest, or test setup. Assuming this capability belongs in a standalone utility, add:

- `src/add.js` — expose an `add(a, b)` function. Require both operands to satisfy `Number.isSafeInteger`. Return their sum when it is also a safe integer. Throw `TypeError` when either operand is not a safe integer and `RangeError` when the result is outside the safe-integer range. Use the module format established by the host project; none is discoverable in this repository snapshot.
- `test/add.test.js` — automated unit tests for valid operands, rejected operands, and an out-of-range result. Use the project's configured test runner if one is added; otherwise, select a runner compatible with the supported JavaScript runtime.

The function should be deterministic and have no side effects. No caller, module system, or broader public API is specified by the work item.

### Verification approach

Automated tests should verify positive operands, zero, negative operands, and mixed signs. They should also verify rejection of fractional, non-numeric, and unsafe integer operands with `TypeError`, and rejection of a sum beyond the safe-integer range with `RangeError`. Run these tests using the repository's configured test command once its runtime and test setup are established. No build, lint, or test command can be identified from the current repository contents.

## Acceptance Criteria

- Given two JavaScript safe integer operands, `add(a, b)` returns their exact arithmetic sum when the result is a safe integer.
- Automated tests cover positive values, zero, negative values, and mixed-sign values.
- Automated tests confirm that fractional, non-numeric, or unsafe integer operands are rejected with `TypeError`.
- Automated tests confirm that a result outside the safe-integer range is rejected with `RangeError`.
- The automated test suite passes in the project's configured JavaScript test environment.

## Sandbox Validation

- Exercise the utility through automated unit tests in the configured JavaScript test environment.
- Confirm the tests cover the valid input cases and the invalid-input and result-range behavior described above.
- The repository currently contains no JavaScript source, package manifest, test runner, or sandbox-specific validation instructions, so the exact command and runtime remain to be established during implementation.

## Open Questions & Assumptions

- **Assumption:** The requested capability is a reusable JavaScript function, not a user-facing calculator or command-line tool. The work item does not identify a caller or interface.
- **Assumption:** “Integer” means JavaScript safe integer. This bounds the values to those JavaScript can represent exactly; the work item does not specify a numeric range.
- **Assumption:** Invalid operands cause `TypeError`, while an out-of-range sum causes `RangeError`; no error behavior was supplied.
- **Assumption:** `src/add.js` and `test/add.test.js` are suitable locations. The repository snapshot has no source layout, module format, package manifest, or test conventions to confirm them.
- No acceptance criteria, comments, or revision feedback were supplied beyond the brief description.
- No project-specific skills were found in the repository.
