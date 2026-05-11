# FDTD engine fallback workflow

Canonical local reference:

- `E:\kimi code\codex\yig_straight_tensor_structgroup_fdtd_v261`

Use this workflow when the task is final FDTD validation after MODE/FDE is already stable.

Key expectations:

1. Run `sim connect --solver lumerical --product fdtd`.
2. Immediately inspect `session.versions`.
3. Build or load the target `.fsp` in-session.
4. If monitor data is unreliable after direct `run()`, call `run_with_engine_fallback(...)`.
5. Keep the engine log, reopened solved `.fsp`, figures, and summary JSON together.

The validated command shape on this machine is:

```text
fdtd-engine.exe -t <threads> <project_name>.fsp
```
