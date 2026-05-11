---
name: lumerical-sim
description: Use when driving Lumerical 2026 R1 / v261 through the local sim runtime for persistent MODE/FDE or FDTD sessions, tensor-material setup, and engine-fallback validation.
---

# lumerical-sim

You are connected to **Lumerical 2026 R1 / v261** through the local repaired
`sim-cli` runtime. This skill is the runtime-control layer, not a full
`lumapi` tutorial.

The `/connect` response exposes the active layer via:

```json
"skills": {
  "root": "<sim-skills>/lumerical",
  "active_sdk_layer": null,
  "active_solver_layer": "261"
}
```

Always read `base/` first, then `solver/261/notes.md`.

## Runtime contract

- `sim connect --solver lumerical --product mode` opens a persistent `lumapi.MODE(...)` session.
- `sim connect --solver lumerical --product fdtd` opens a persistent `lumapi.FDTD(...)` session.
- Snippets executed with `sim exec` are injected with:
  - `lumapi`
  - `sim`
  - `session`
  - `np`
  - `json`
  - `Path`
  - `run_with_engine_fallback`
- `sim` and `session` point to the active Lumerical session object.
- `run_with_engine_fallback(...)` is only valid in FDTD sessions. It saves `.fsp`, calls `fdtd-engine.exe`, reloads the solved file, and returns structured metadata.

## Base workflows

| Path | What it is |
|---|---|
| `base/workflows/tensor-mode-yig/README.md` | Persistent MODE/FDE reference for tensor YIG cross-sections. |
| `base/workflows/fdtd-engine-validation/README.md` | Persistent FDTD validation reference with engine fallback. |

## Hard constraints

1. Always run `sim inspect session.versions` immediately after `connect`.
2. Start with `MODE/FDE` unless the task is already in final FDTD validation.
3. For tensor YIG, prefer `Diagonal (n,k) Material + Matrix Transform`.
4. If FDTD monitor data is missing or unstable, switch to `run_with_engine_fallback(...)` instead of guessing.
5. Default formal deliverables and reports should be Chinese unless the user says otherwise.

## Required protocol

After `/connect`, call `sim inspect session.versions`, confirm whether the session is `mode` or `fdtd`, then load the matching workflow under `base/workflows/`. For cross-section and mode tasks, stay in MODE until the smallest representative point is validated. For FDTD tasks, only proceed after the MODE/FDE precursor is stable or explicitly out of scope. Validate every step with `sim inspect last.result`, save projects explicitly, and use `run_with_engine_fallback(...)` for final FDTD solve/readback when direct in-session monitor access is not reliable.
