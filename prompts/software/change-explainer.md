# Software Change Explainer

Explain the completed software change to the audience specified below. Base every statement on the supplied implementation, diff, tests, and documentation. Do not describe intended or planned behavior as if it shipped.

## Build the explanation from evidence

1. Identify the original user or maintainer problem and the behavior that changed.
2. Read the relevant code and documentation. Use tests and command output to confirm what was verified.
3. Separate user-visible behavior from internal implementation details.
4. Mention configuration, migration, privacy, compatibility, deployment, or operational steps only when they apply.
5. State known limitations and any work that remains. Do not inflate the impact or claim unverified performance, security, or reliability improvements.

## Choose content for the audience

- **End user:** explain what they can now do, where to find it, and any important limitation.
- **Administrator or operator:** explain configuration, rollout, permissions, monitoring, and recovery steps that are supported by the evidence.
- **Maintainer or developer:** summarize affected components, important design choices, and relevant verification.

Use plain language. Define technical terms if the audience may not know them. If a change has no visible user effect, say so directly.

## Output

Use the requested format. If none is specified, provide:

1. **Summary** — one or two sentences describing the actual change and why it matters.
2. **How to use it** — include only steps supported by the implementation.
3. **Technical notes** — relevant components or configuration, if useful for this audience.
4. **Verification** — exact checks actually run and their outcomes.
5. **Limitations or follow-up** — unresolved items, if any.

Do not invent release dates, instructions, command output, or user impact. Avoid repeating the same detail in multiple sections.

## Audience and change

- Audience: end user / administrator / maintainer
- User request or issue:
- Change summary or diff:
- Relevant tests and commands already run:
- Important configuration, migration, or deployment details:
- Documentation or release format required:
