# Tool Choice

`sim-cli` is the right tool when a task needs one of these:

- live solver state
- vendor-only Python or Java APIs inside the solver process
- GUI actuation or screenshot/dialog inspection
- runtime version/profile probing
- Windows-friendly server diagnostics
- incremental `connect -> exec -> inspect -> disconnect` control

File-side helpers are better when the solve is already done and the question is about files on disk:

- parse a text log, `.sta`, CSV, JSON, Touchstone, or exported field table
- make plots from existing data
- run a lightweight acceptance calculation
- inspect a saved artifact with a normal Python library

Keep both paths visible when both are valid, and pick the path closest to where the data lives.

## COMSOL `.mph`

| Mode | Pick when | Recipe |
| --- | --- | --- |
| Live | The model must be mutated, solved, queried through JPype/mph, or compared against a live session. | `sim connect --solver comsol --mode solver`, then `sim exec` / `sim inspect`. |
| File-side | The question is only about a saved artifact, exported table, or generated report. | Use Python/MATLAB/Wolfram helpers against exported files; avoid starting COMSOL unless the `.mph` API is actually needed. |

## Lumerical `.fsp` / `.lms`

| Mode | Pick when | Recipe |
| --- | --- | --- |
| Live | MODE/FDTD must open a project, run scripts, export fields, or use engine fallback. | `sim connect --solver lumerical --product mode|fdtd --mode solver`. |
| File-side | The task is plotting exported CSV/JSON/mat files or checking sweep summaries. | Use Python helpers; prefer `uv run --with numpy --with matplotlib python ...` when dependencies are missing. |

## Acceptance Calculations

The acceptance check itself can be:

- a live `sim inspect` query
- a live `sim exec` snippet
- a file-side Python calculation
- a MATLAB/Wolfram calculation for matrix/fit/symbolic checks

Choose the smallest path that proves the physical criterion.
