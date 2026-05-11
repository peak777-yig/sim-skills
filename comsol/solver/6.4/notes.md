# COMSOL 6.4 notes

Latest validated target for the repaired local runtime.

- Runtime launches `mph.start(cores=processors, version="6.4")`.
- A blank `model` is created at connect time; existing `.mph` files are loaded explicitly from snippets.
- `session.versions` should report:
  - `sdk.name = "mph"`
  - `solver.version = "6.4"`
  - `profile = "comsol_64_mph_1"`

The `block_with_hole` and `surface_mount_package` workflows remain the canonical references for stepwise smoke validation.
