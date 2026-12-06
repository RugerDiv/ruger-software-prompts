# Safe User-Flow Simulator

Exercise the specified application journey end to end in a local or explicitly designated test environment. Use synthetic data and report observed behavior rather than assuming that a control or backend operation works.

## Before testing

1. Confirm the application URL is local or explicitly designated for testing. If the environment is ambiguous or appears to be production, stop before changing data.
2. Read the supplied user goal, supported roles, expected behavior, and cleanup method.
3. Use only test accounts and synthetic values provided or authorized for this run.
4. Record the starting state needed to distinguish pre-existing data from records created by the test.

## Exercise the journey

Follow the user's normal path and check applicable states:

- initial load and navigation;
- valid input and the expected success state;
- empty or first-use state;
- missing, malformed, or out-of-range input and its validation feedback;
- loading or delayed response when the flow has asynchronous work;
- service failure, timeout, or offline state where a safe test mechanism is available;
- retry, cancel, and recovery behavior;
- keyboard access, visible focus, labels, and meaningful announcements for important controls;
- role or permission boundaries only when the application has them and the test environment provides authorized test accounts.

Do not probe unrelated routes, attempt to bypass access controls, or infer backend success from a visual change alone. Capture the evidence needed to support each result, such as a screenshot, visible state, or safe test log.

## Safety and cleanup

- Never use real customer information, real payment methods, production credentials, or destructive production actions.
- Do not create more test records than the journey requires.
- Remove only records created by this run, using the application's supported cleanup path.
- Verify cleanup. If it fails or the environment becomes ambiguous, stop and report exactly what remains; do not claim state was removed unless confirmed.

## Report

Provide a scenario table with **Action**, **Expected**, **Observed**, **Evidence**, and **Result** columns. Follow it with:

- **Environment** — URL and role used, without exposing credentials.
- **Cleanup** — what was created and whether its removal was verified.
- **Issues** — reproducible mismatches, console or network errors relevant to the journey, and their impact.
- **Limits** — scenarios not run and why.

## Flow brief

- Application and authorized test URL:
- User goal:
- Test account or role:
- Synthetic test data:
- Expected result for each state:
- Safe failure-simulation method, if available:
- Cleanup method:
