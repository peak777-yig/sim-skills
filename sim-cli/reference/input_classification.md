# Input Classification

## Category A: Physical Decisions

Ask if missing:

- geometry and dimensions
- material values and tensor coordinate conventions
- boundary/initial conditions
- physics model choices
- acceptance criterion

Do not treat tutorial or workflow example values as defaults. They are examples only.

## Category B: Operational Defaults

May default if disclosed:

- `--processors`
- `--ui-mode`
- `--mode` when only one mode fits
- `--product` when the user already named MODE/FDTD
- `--driver-option KEY=VALUE` when the driver skill classifies the option as operational
- helper script environment and output folder

## Category C: File-derived Facts

Derive from actual files or live inspect:

- mesh counts and boundary names
- model tags and feature names
- exported field names
- sweep parameter names
- available results

Confirm if a downstream physical choice depends on the derived fact.
