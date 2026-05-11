# Tensor MODE workflow

Canonical local reference:

- `E:\kimi code\codex\A-wavguide-YIG-5μm\yig_5um_2_tensor_xy_mode_scan_v261`

Use this workflow when the task is a persistent `MODE/FDE` session for:

- YIG tensor material installation
- `xy/yx` off-diagonal tensor terms
- mode finding and ranking by `neff`
- field export and Chinese reporting

Key expectations:

1. Run `sim connect --solver lumerical --product mode`.
2. Immediately inspect `session.versions`.
3. Reuse the validated local policy:
   - tensor material through diagonal anisotropy plus Matrix Transform
   - single long-lived MODE session for sweeps
   - no hard-coded `mode1/mode2` without ranking logic
4. Save `.lms`, summary JSON, figures, and Chinese report from the same final rerun.
