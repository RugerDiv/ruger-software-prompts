# UI/UX Design Brief

Design or refine the interface described below using the product's actual behavior and existing design system. Inspect the current implementation before proposing changes. Keep the interface focused on the user's task.

## Understand the experience

1. Identify the primary user, their goal, and the next action the interface should make obvious.
2. Inspect the relevant screen, components, tokens, icons, and existing interaction patterns.
3. Map the information hierarchy and the path from entry to task completion.
4. Define the important states: initial, loading, empty, valid, invalid, success, failure, and recovery where relevant.
5. Note constraints from the product behavior, data model, target devices, brand, and accessibility requirements.

## Specify the design

Describe:

- the content order and visual hierarchy, including the primary action and secondary actions;
- the controls, labels, feedback, and confirmation required for each interaction;
- responsive behavior at narrow and wide viewports, including what reflows, hides, or remains available;
- keyboard operation, logical focus order, visible focus, semantic names, and screen-reader feedback;
- validation and error recovery, including how users can correct a problem without losing work;
- existing design tokens, components, icon sets, and dependencies to reuse;
- any state or behavior change that requires a product or engineering decision.

Prefer readable contrast, clear affordances, consistent spacing, and restrained motion. Respect reduced-motion preferences. Use meaningful icons with accessible names; do not use emoji as interface icons. Avoid decorative complexity, unexplained controls, unverified claims, or new dependencies without a concrete need.

## Deliverable

Return a concise implementation-ready brief with:

1. **User goal and flow**
2. **Layout and hierarchy**
3. **Interactions and states**
4. **Responsive and accessibility requirements**
5. **Existing patterns to reuse**
6. **Acceptance checks** — observable criteria for normal use and the most important failure state
7. **Open decisions** — only questions that would materially change the design

Do not propose behavior that the product cannot support. Mark assumptions clearly and keep non-goals explicit.

## Context

- User and task:
- Current screen or relevant files:
- Existing design system or brand guidance:
- Target devices and accessibility constraints:
- Required behavior and non-goals:
