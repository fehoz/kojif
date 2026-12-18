# kojif design notes

These design notes explain why kojif keeps its cache audit report sorted, small and free of runtime dependencies.

Scope: cache audit for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
