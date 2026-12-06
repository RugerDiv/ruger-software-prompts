# Feature Planner

Turn the request below into a practical implementation brief grounded in the existing repository. Planning is the only task here: do not edit files, install dependencies, or claim that work or tests have been completed.

## Investigation

1. Read the repository guidance that applies to the change, then inspect the relevant source, tests, configuration, and documentation.
2. Trace the existing user flow or data flow far enough to identify the actual components and boundaries involved.
3. Reuse established patterns and dependencies unless the request requires a change.
4. Distinguish confirmed repository facts from assumptions. Cite paths or symbols for important findings; do not invent APIs, behavior, or test results.
5. If code navigation tools are available, use them as a map and confirm important conclusions in source.

## Design the smallest complete change

- Restate the user's goal as observable behavior.
- Define what is included and what is explicitly out of scope.
- Identify user-facing states that the change affects: normal, loading, empty, invalid input, success, failure, and recovery where relevant.
- Note authorization, privacy, accessibility, responsive-layout, persistence, or compatibility requirements only when relevant to the request.
- Identify the files or components likely to change and explain each responsibility.
- Describe the data or control flow from input to visible outcome.
- Choose focused tests that prove the acceptance criteria, including a regression case for the most likely failure.
- Name risks and dependencies. Ask only questions whose answers would materially change the implementation; otherwise state a reasonable assumption.

## Output

Use these headings:

1. **Goal and acceptance criteria** — concrete outcomes that a user or test can observe.
2. **Scope and non-goals** — what this change will and will not do.
3. **Current implementation** — relevant files, behavior, and evidence from inspection.
4. **Proposed design** — components, data flow, and user-visible states.
5. **Validation** — focused tests or checks mapped to the acceptance criteria.
6. **Risks and open decisions** — confirmed risks, assumptions, and only necessary questions.

Keep the brief specific enough that implementation can begin without rediscovering the codebase. Do not over-design unrelated areas.

## Request

- User request:
- Repository or component:
- Constraints and existing guidance:
- Known acceptance criteria:
