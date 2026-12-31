# ADO#29853: Add two numbers

## Goal & Scope

Provide a reusable JavaScript operation that adds two integer values and returns their sum. The supplied work item does not identify a user interface or caller, so this specification scopes the work to a small function that can be called by other code.

In scope:

- Add two integer inputs and return the arithmetic sum.
- Reject values outside the supported integer range or values that are not integers, so the function does not silently return an inaccurate result.
- Add automated tests for valid inputs and rejected inputs.

Out of scope: a user interface, persistence, decimal arithmetic, and choosing or integrating a particular external service.

## Technical Design

### Affected JavaScript modules

Repository inspection found no existing JavaScript modules, package manifest, or test setup. Assuming the project wants a standalone JavaScript utility, add:

- `src/add.js` — export `add(a, b)`, accepting JavaScript safe integers and returning their sum. Validate both inputs with `Number.isSafeInteger`; throw `TypeError` for an invalid input. Validate the result with `Number.isSafeInteger`; throw `RangeError` if the sum exceeds the safe integer range.
- `test/add.test.js` — automated unit tests for the function. Use the test runner adopted by the project when one is available; its choice cannot be derived from the repository snapshot.

The function should be deterministic and have no side effects. No caller or public interface beyond the exported function is specified.

### Verification approach

Run the project’s automated test command once a test runner is established. Tests should cover positive values, zero, negative values, mixed signs, invalid non-integer inputs, and sums outside the safe integer range. If a project-wide lint or build command exists, run it as well. No implementation or test harness currently exists in the repository, so these commands cannot be named from available context.

## Acceptance Criteria

- Given two safe integer inputs, `add(a, b)` returns their mathematical sum.
- Automated tests verify addition of positive values, zero, negative values, and mixed-sign values.
- Automated tests verify that a non-integer or non-numeric input is rejected with `TypeError`.
- Automated tests verify that a sum outside JavaScript’s safe integer range is rejected with `RangeError`.
- The automated test suite passes in the project’s configured test environment.

## Sandbox Validation

- Exercise the function through automated unit tests in the repository’s configured JavaScript test environment.
- Verify that tests cover valid values and the documented invalid-input and overflow behavior.
- The repository currently has no JavaScript source, package manifest, test runner, or sandbox-specific validation instructions; the exact command and environment remain to be established during implementation.

## Open Questions & Assumptions

- **Assumption:** The requested capability is a reusable JavaScript function, not a user-facing calculator or command-line tool. The snapshot does not identify a caller or interface.
- **Assumption:** “Integer” means JavaScript safe integers. Values that are not safe integers are rejected to avoid imprecise arithmetic; the work item does not specify a numeric range or error behavior.
- **Assumption:** Invalid operands cause `TypeError`, and an out-of-range sum causes `RangeError`. These behaviors are proposed because no error semantics were supplied.
- **Assumption:** `src/add.js` and `test/add.test.js` are suitable locations. No project modules, directory conventions, package manifest, or testing tools were present to establish the actual conventions.
- No acceptance criteria, comments, or revision feedback were supplied beyond the short description.
- No project-specific skills were found in the repository.
