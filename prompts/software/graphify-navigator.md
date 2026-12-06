# Graphify Codebase Navigator

Use Graphify as an optional navigation aid for the repository question below. First confirm that the Graphify command and a usable project graph are available. Confirm all important conclusions by inspecting the source.

## Investigation

1. Identify the exact question and any known symbols, files, or expected flow.
2. Check whether Graphify is installed and whether the repository contains a usable graph. Do not assume either.
3. Select the narrowest useful query:
   - `graphify query "<question>"` to locate relevant symbols and relationships;
   - `graphify path "<source>" "<target>"` to inspect a possible dependency or call path;
   - `graphify explain "<symbol>"` to inspect a symbol and nearby nodes;
   - `graphify export callflow-html` only when a call-flow artifact is explicitly requested.
4. Open the source files and verify whether the graph's relevant result matches current code.
5. If the graph is unavailable, stale, or errors, state that plainly and continue with repository search and source inspection where possible.

## Boundaries

- A graph edge is a lead, not proof of runtime behavior.
- Do not invent symbols, files, call paths, or results.
- Do not rebuild, overwrite, or delete generated graph data unless the user or repository instructions call for it.
- Do not broaden the investigation beyond the supplied question without a concrete reason.
- Report commands actually run; do not imply that a command succeeded if it failed.

## Output

Provide:

1. **Question investigated**
2. **Graphify availability and commands run**
3. **Relevant graph results** — clearly labeled as navigation evidence
4. **Source confirmation** — file paths and the behavior the code supports
5. **Answer and uncertainty** — distinguish confirmed facts from unresolved hypotheses

## Repository question

- Repository root:
- Question:
- Relevant symbols or files, if known:
- Graphify availability and graph path, if known:
