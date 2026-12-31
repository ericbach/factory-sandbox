# Low-level plan for AB#29853

## Phase 1 - Add two safe integer values

[User Story AB#29854](https://dev.azure.com/amaabca/factory-sandbox/_workitems/edit/29854) - Key `add-safe-integers`

Dependencies: None

### Tasks

- [ ] Establish the JavaScript runtime, module convention, and test command in package.json, then record the supported runtime and command; assumption: because the snapshot has no JavaScript infrastructure or dependencies, use Node.js and its built-in node:test runner unless implementation-time repository conventions require a compatible choice. The test command must run the suite in test/add.test.js.
- [ ] Implement the synchronous, side-effect-free add(a, b) export in src/add.js using the selected module convention: require Number.isSafeInteger for both inputs and throw TypeError otherwise; compute the sum and throw RangeError unless the result is a safe integer. Preserve exact results for all accepted inputs.
- [ ] Create test/add.test.js using the configured runner with cases for positive, zero, negative, and mixed-sign sums; fractional, non-numeric, and unsafe-integer operands; and safe operands whose sum exceeds the safe-integer range. Assert exact values for accepted calls and the specified error class for each rejection, then run the configured test command and resolve failures.

### Verification

- Call add with safe operands such as (2, 3), (0, 0), (-2, -3), and (-2, 5); confirm each exact sum is returned.
- Run the automated suite and confirm it contains and passes positive, zero, negative, and mixed-sign cases.
- Run the automated suite with fractional, non-numeric, and unsafe-integer operands; confirm each case throws TypeError.
- Run the automated suite with individually safe operands whose sum exceeds Number.MAX_SAFE_INTEGER; confirm the call throws RangeError.
- Run the configured JavaScript test command; confirm the full suite exits successfully, including at least one invalid-input rejection and the out-of-range sum check.
