# Agent Guide

This repository is an atopile project whose goal is to generate a simple USB-C charged battery/power PCB for small projects.

## What this project is

- A single PCB that accepts 5V from USB-C and charges a battery (typically 1S Li-ion/LiPo).
- Exposes battery/power to an external project via a connector/test pads.
- Designed in atopile (declarative DSL) and exported/updated into KiCad layout.

## Where to work

- `ato.yaml` defines the build; entrypoint is `main.ato:App`.
- `main.ato` is the top-level design module.
- `layouts/` contains the KiCad PCB used/updated by the atopile build.
- `build/` is generated output/logs (normally not edited by hand).

## How to build

- Preferred: use the atopile editor/extension workflow.
- CLI (if available): run `ato build` from the repo root. This should update the netlist/BOM and the KiCad PCB in `layouts/`.

## Atopile constraints (important)

- The language is declarative: no `if`, no `while`, no functions/classes, no side effects.
- Only connect interfaces of the same type (e.g. `ElectricPower` to `ElectricPower`).
- Always use toleranced values for passives (e.g. `100nF +/- 20%`, `10kohm +/- 1%`) so the picker can find parts.
- Avoid using the `pin` keyword outside `component` blocks (it is used for footprint pinmaps).
- If you need a refresher on syntax/conventions, read `CLAUDE.md`.

## Electrical intent (defaults unless the user specifies otherwise)

- Input: USB-C 5V (sink). Include USB-C CC pull-downs and basic input protection (ESD and/or fuse) as appropriate.
- Battery: single-cell Li-ion/LiPo charge management (CC/CV). Charge current and termination should be chosen based on the intended cell and thermal limits.
- Output: at minimum expose raw battery voltage (VBAT/GND). If a regulated rail (e.g. 3V3 or 5V boost) is added, model it as its own `ElectricPower` rail with voltage assertions.

## Design hygiene

- Prefer existing packages from the `atopile/` registry when possible; only create custom parts/packages if needed.
- Keep changes focused: update `main.ato` and any new modules/packages you introduce; avoid committing generated artifacts unless the workflow expects it.
