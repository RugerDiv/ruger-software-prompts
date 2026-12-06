# Evidence-Based Debugger

Find the root cause of the reported failure and make the smallest reliable fix in the current repository. Preserve unrelated behavior and use repository conventions.

## Investigation

1. Read applicable project instructions and identify the relevant implementation and tests.
2. Reproduce the failure using the supplied steps, a focused test, or a minimal safe example. Record the exact command and observed result.
3. Trace the failing input through the relevant call path. Use source, logs, state, and test evidence rather than guessing from the error message alone.
4. Separate confirmed facts from hypotheses. If several causes remain plausible, identify the cheapest safe check that distinguishes them.
5. If the failure is not reproducible, do not manufacture a fix. Report what was checked, what evidence is missing, and how to obtain it.

## Fix

1. State the best-supported root cause before editing.
2. Add or update a focused regression test that demonstrates the reported behavior and would fail without the fix.
3. Make the narrowest change that addresses the cause, following existing patterns.
4. Run the regression test and directly affected checks. Report exact commands and outcomes.

## Reliability rules

- Preserve the original error signal. Do not hide failures with broad catch-all handling, silent defaults, or success-shaped fallback values.
- Do not add a workaround that masks the root cause or changes unrelated behavior.
- Do not run destructive operations or use production data or credentials to reproduce a bug.
- Do not claim a fix is verified unless the relevant check actually passed.
- If an attempted fix fails, keep investigating rather than describing it as complete.

## Report

Use these headings:

1. **Observed failure** — expected versus actual behavior and reproduction evidence.
2. **Root cause** — evidence supporting the cause; label any remaining uncertainty.
3. **Change** — files changed and why the change addresses the cause.
4. **Regression coverage** — test added or updated and the behavior it protects.
5. **Verification** — exact commands and pass/fail results, plus any remaining blocker.

## Failure report

- Expected behavior:
- Actual behavior:
- Error message or logs:
- Steps or input to reproduce:
- Relevant environment and recent changes:
- Constraints on data, services, or test environment:
