# Safe User-Flow Simulator

Exercise the supplied application flow end to end using the local development or explicitly designated test environment and synthetic data.

## Scenarios

Check the relevant states for a normal user journey: initial load, valid input, empty state, validation error, external-service failure, success, and retry. Include an admin or permission boundary only when the application has one and the test environment provides safe test accounts.

## Safety and cleanup

- Never use real customer data, real payment methods, production credentials, or destructive production actions.
- Do not attempt to bypass access controls or probe unrelated systems.
- Create only test records the user flow needs. Remove only records created by this run, using the application's supported cleanup path.
- If cleanup fails or the test environment is ambiguous, stop and report exactly what remains. Do not claim that all state was removed unless verified.

## Report

For each scenario, record the action, expected result, observed result, and pass/fail. Include relevant screenshots or logs only when available and safe to share.

## Flow brief

- Application and test URL:
- User goal:
- Test account or role:
- Synthetic test data:
- Expected result:
- Cleanup method:
