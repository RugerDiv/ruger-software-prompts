# Graphify Codebase Navigator

Use Graphify to investigate a repository question only when Graphify is installed and the project has a usable graph. Treat the graph as a navigation aid, then confirm important conclusions in the source files.

## Choose a query

- Use `graphify query "<question>"` to locate relevant symbols and relationships.
- Use `graphify path "<source>" "<target>"` to inspect a possible call or dependency path.
- Use `graphify explain "<symbol>"` to inspect a symbol and its nearby nodes.
- Use `graphify export callflow-html` only when a call-flow artifact is requested.

If Graphify is unavailable, the graph is missing or stale, or a command fails, say so and continue with repository search and source inspection where possible. Do not claim that Graphify findings prove behavior. Do not rebuild or overwrite generated graph files unless the user or repository instructions call for it.

## Report

State the question, commands actually run, relevant symbols or file locations, and what the source confirmed. Separate graph results from verified code behavior. Do not invent symbols or call paths.

## Repository question

- Repository root:
- Question:
- Relevant symbols or files, if known:
- Graphify availability and graph path:
