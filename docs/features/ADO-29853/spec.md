# ADO#29853: Add two numbers

## Goal & Scope

Provide a callable JavaScript operation that accepts two integer values and returns their sum.

In scope:

- Define and implement a reusable `add(a, b)` function.
- Cover valid integer addition and invalid inputs with automated tests.

No user interface, command-line interface, persistence, decimal arithmetic, or external integration is requested by the work item.

## Technical Design

### Affected JavaScript modules

The repository currently has no JavaScript source files, package manifest, or test setup. The following files are proposed for the implementation:

- `src/add.js` — export a pure `add(a, b)` function. Validate both operands as JavaScript safe integers (`Number.isSafeInteger`) before adding. Return the sum if it is also a safe integer. Throw `TypeError` for operands outside the accepted input type/range and `RangeError` if the sum is outside the safe-integer range.
- `test/add.test.js` — automated unit tests for valid sums, invalid operands, and an out-of-range result. Use the test runner and module format selected when the project’s JavaScript runtime is established.

The function has no side effects. The work item does not identify a caller, public API convention, module system, runtime, or test runner; the proposed paths and interface are therefore provisional.

### Verification approach

Automated tests should cover positive values, zero, negative values, and mixed signs. They should also cover fractional, non-numeric, and unsafe integer operands, plus a pair of safe integer operands whose sum exceeds the safe-integer range. Run the tests in the project’s configured JavaScript environment. The current repository snapshot does not define a test command or runtime, so implementation must establish these before selecting the exact verification command.

## Acceptance Criteria

- Given two safe integer operands whose sum is also safe, `add(a, b)` returns their exact sum.
- Automated tests cover positive, zero, negative, and mixed-sign additions.
- Automated tests verify that fractional, non-numeric, and unsafe integer operands are rejected with `TypeError`.
- Automated tests verify that an unsafe result is rejected with `RangeError`.
- The automated tests pass in the project’s configured JavaScript environment.

## Sandbox Validation

- Run the automated unit tests in the project’s configured JavaScript environment and confirm valid addition and validation behavior.
- Confirm sandbox validation includes both an input rejection case and a result outside the safe-integer range.
- No sandbox-specific command or JavaScript environment is present in the repository snapshot; record the selected runtime and test command as part of implementation setup.

## Open Questions & Assumptions

- **Assumption:** The requested capability is a reusable JavaScript function because the work item does not name a user interface or calling component.
- **Assumption:** “Integer” means a JavaScript safe integer so results can be represented exactly. The requested numeric range is unspecified.
- **Assumption:** Invalid operands produce `TypeError`, and a sum outside the safe-integer range produces `RangeError`; the work item does not define error behavior.
- **Assumption:** `src/add.js` and `test/add.test.js` are suitable locations. No existing source layout, module format, runtime, or test convention is available to confirm them.
- No acceptance criteria, comments, or revision feedback were included in the supplied work item snapshot.
- No project skills were found.
