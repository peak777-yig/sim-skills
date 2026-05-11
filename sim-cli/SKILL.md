---
name: sim-cli
description: Shared sim-cli runtime guidance for solver skills. Use when choosing between live sim-cli sessions, one-shot runs, file-side Python helpers, and generic driver launch options.
---

# sim-cli

Use this skill as the shared runtime layer underneath solver-specific skills such as COMSOL, Lumerical, Fluent, MATLAB, OpenFOAM, and PyBaMM. Solver-specific physics and SDK constraints stay in the driver skill; cross-driver command choice and lifecycle rules live here.

## Reference files

- `reference/tool_choice.md`: choose live `sim ...` vs file-side Python/vendor SDK helpers.
- `reference/command_surface.md`: current command shape, including `--driver-option KEY=VALUE`.
- `reference/input_classification.md`: physical vs operational vs file-derived inputs.
- `reference/lifecycle.md`: persistent session and one-shot control flow.
- `reference/acceptance.md`: outcome-based completion checks.

## Core rules

1. Use `sim connect` when the task needs a live solver session, vendor-only Python inside the solver, GUI actuation, runtime version probing, or session inspection.
2. Use ordinary file-side Python, MATLAB, or Wolfram when the task is post-mortem artifact reading, plotting, CSV/JSON parsing, or a small acceptance calculation closer to files than to the live solver.
3. Keep physical decisions explicit. Geometry, materials, boundary conditions, physics model choices, and acceptance criteria are Category A inputs and must not be invented.
4. Keep operational knobs transparent. Processor count, UI mode, workspace, and driver-owned launch options can be defaulted if disclosed.
5. Prefer `uv run python ...` or `uv run --with <pkg> python ...` for host-side helper scripts when uv is available. Do not wrap `sim` in `uv run` unless intentionally using a source checkout or project-local environment.
6. Use `--driver-option KEY=VALUE` for plugin-owned launch settings instead of adding new top-level sim-cli flags. The driver skill owns valid keys and semantics.
