# CLAUDE.md

This file provides guidance when working with `sim-skills/`.

## What this repo is

`sim-skills/` is a collection of per-solver agent skills for the `sim`
runtime. Each top-level solver directory is one Anthropic-format skill:

```text
<solver>/
  SKILL.md
  <supporting files: workflows/, snippets/, references/, tests/, ...>
```

Current local skills:

- `ansa/`
- `comsol/`
- `flotherm/`
- `fluent/`
- `lumerical/`
- `matlab/`
- `openfoam/`

## How to use a skill

1. Identify the solver from the task.
2. Read `<solver>/SKILL.md`.
3. Follow the protocol there step by step.
4. Load supporting files only when the skill tells you to.
5. Never invent Category A physical inputs when they are missing.

## Cross-skill rules

- Category A inputs: physical decisions such as geometry, materials, boundary conditions, acceptance criteria. Ask the user if missing.
- Category B inputs: operational defaults such as processors, GUI mode, smoke-test counts. May default but must be disclosed.
- Category C inputs: file-derivable facts. Infer from actual files or live inspection, not from examples.
- Acceptance requires outcome-based checks. `ok=true` or `exit_code == 0` alone is not enough.
- Reference examples are not defaults for a new task.
- After every persistent `connect`, the first inspect call must be `session.versions`.

## Runtime expectations

- `sim connect / exec / inspect / disconnect` are the persistent-session surface.
- `sim run` is the one-shot surface.
- Every skill should align with the actual driver behavior in the canonical runtime at `E:\kimi code\sim-cli`.
- If a skill assumes a runtime behavior that the driver does not implement, the skill is wrong and must be updated.

## Local additions in this fork

- `comsol/` now assumes a repaired persistent `mph` session that injects a blank `model` at connect time.
- `lumerical/` is a new local skill for persistent `MODE/FDE` and `FDTD` sessions on v261, with `fdtd-engine.exe` fallback as the validated FDTD route.

## When editing or adding a skill

1. Keep `SKILL.md` concise and trigger-focused.
2. Put bulky detail in supporting files, not in the main skill body.
3. Keep paths and workflow references concrete and local when this fork depends on validated machine-specific projects.
4. Update this file if a new top-level solver skill is added or removed.
