# fevoj design notes

These design notes explain why fevoj keeps its commit summary report sorted, small and free of runtime dependencies.

Scope: commit summary for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Merged branches are not always deleted on the remote, so the parser treats that case explicitly.
