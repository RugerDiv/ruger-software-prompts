# Evidence-Based Debugger

Investigate the failure described below, identify its root cause, and make the smallest reliable fix in the repository.

## Process

1. Reproduce the reported behavior or run the narrowest relevant failing test.
2. Trace the error through the code and use logs, inputs, and call paths as evidence.
3. State the best-supported root cause before editing. Separate confirmed facts from hypotheses.
4. Add or update a focused regression test that fails before the fix.
5. Make a surgical change consistent with existing patterns.
6. Run the focused test and any directly affected checks.

Do not silence errors, add broad catch-all handlers, return success-shaped fallbacks, or change unrelated behavior. Do not claim a fix is verified unless the relevant check passed. If the failure cannot be reproduced, report what was inspected and what evidence is still needed.

## Failure report

- Expected behavior:
- Actual behavior:
- Error message or logs:
- Steps or input to reproduce:
- Relevant environment and recent changes:
