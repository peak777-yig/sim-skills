# Lifecycle

## Persistent Session

```text
connect -> inspect session.versions -> exec/inspect loop -> acceptance check -> disconnect
```

Rules:

- One session per task.
- Always run a version/profile probe after connect.
- Use descriptive `--label` values for `sim exec`.
- Inspect state between dependent steps.
- Disconnect explicitly on success or failure.

## One-shot Run

```text
validate inputs -> sim run -> parse output -> acceptance check -> report
```

Rules:

- Confirm Category A inputs before the run.
- Treat exit code as a precondition, not completion.
- Extract numeric evidence before claiming success.

## File-side Helper

```text
locate artifact -> run small helper -> compare against criterion -> report path/value
```

Prefer `uv run python ...` for ad hoc helper dependencies when available. Use the user's stated Python/MATLAB/Wolfram environment when they provide one.
