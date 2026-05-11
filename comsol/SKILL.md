---
name: comsol-sim
description: Use when driving COMSOL Multiphysics through the local sim runtime for step-by-step geometry, materials, physics, mesh, solve, and validation work in a persistent `mph` session.
---

# comsol-sim

You are connected to **COMSOL Multiphysics** via the repaired local `sim-cli`
runtime. This file is the entry point for the agent-facing protocol.

The `/connect` response exposes the active layer via:

```json
"skills": {
  "root": "<sim-skills>/comsol",
  "active_sdk_layer": null,
  "active_solver_layer": "6.4"
}
```

Always read `base/` first, then `solver/<version>/`.

## Runtime contract

- `sim connect --solver comsol` starts a local `mph.start(...)` session and creates a blank `model`.
- Snippets executed with `sim exec` are injected with:
  - `mph`
  - `client`
  - `model`
  - `np`
  - `json`
  - `Path`
- Do **not** call `mph.start()` again from a snippet.
- If you need an existing `.mph`, load it explicitly from a snippet instead of assuming the runtime preloaded it.

## Base workflows

| Path | What it is |
|---|---|
| `base/workflows/block_with_hole/` | Smallest end-to-end thermal reference. Good first smoke workflow. |
| `base/workflows/surface_mount_package/` | Larger steady-state thermal package workflow with a README and acceptance context. |

These numbered step files are meant to be executed in order with the persistent `model` object that the runtime injects.

## Hard constraints

1. Always run `sim inspect session.versions` immediately after `connect`.
2. Acceptance is numeric, not just `ok=true` or `exit_code == 0`.
3. Prefer stepwise validation through `last.result` after every `sim exec`.
4. On Windows, image export is unreliable. Prefer numeric probes, saved `.mph`, and structured result extraction.

## Required protocol

After `/connect`, call `sim inspect session.versions`, then choose the workflow under `base/workflows/` that best matches the task. Execute the numbered snippets in order with `sim exec`, checking `sim inspect last.result` after every step. When the target geometry or physics diverges from the workflow, adapt the snippet while keeping the same validation cadence. Save the final `.mph` explicitly and report numeric acceptance against the workflow or task criterion.
