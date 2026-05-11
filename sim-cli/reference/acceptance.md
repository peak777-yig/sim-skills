# Acceptance

`exit_code == 0` and `ok=true` are preconditions. Completion requires an outcome-based check.

A good acceptance criterion is:

- physical, not operational
- bounded by a range or tolerance
- measurable from live session state or artifacts

Examples:

- effective index within a specified tolerance
- insertion loss below a specified dB threshold
- mode overlap above a specified value
- COMSOL residual or derived quantity within range
- energy conservation or S-parameter passivity check

Report the measured value and criterion together:

```text
neff = 2.18342; criterion: within 1e-4 of reference 2.18340; pass.
```
