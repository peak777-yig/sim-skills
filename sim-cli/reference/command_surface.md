# Command Surface

This file records the local sim-cli command shape used by the Windows optics/quantum workflow.

## Global

```powershell
sim [--host HOST] [--port PORT] [--json] <command> ...
```

- `--json`: prefer for machine parsing.
- `--host` / `--port`: use for remote `sim serve`; local host auto-starts when possible.

## Persistent Session

```powershell
sim connect --solver <solver> [--mode MODE] [--product PRODUCT] [--ui-mode UI] [--processors N] [--driver-option KEY=VALUE]...
```

Core launch flags:

| Flag | Meaning |
| --- | --- |
| `--mode meshing|solver` | Runtime mode when the driver supports modes. |
| `--product mode|fdtd` | Lumerical product selector in the local v261 driver. |
| `--ui-mode gui|no_gui` | GUI visibility. GUI requires an interactive Windows desktop/RDP session. |
| `--processors N` | Operational parallelism. |
| `--driver-option KEY=VALUE` | Driver-owned launch option passthrough; repeatable. |

`--driver-option` values are parsed as booleans, ints, floats, or strings. It must not override reserved connect keys such as `solver`, `mode`, `product`, `ui_mode`, or `processors`.

## Inspect

Common targets:

- `session.summary`
- `session.versions`
- `session.mode`
- `last.result`
- `project.summary`

Driver-specific targets are owned by the solver skill.
