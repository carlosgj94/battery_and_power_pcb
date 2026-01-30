# Charger Helper PCB - Specs (v0)

Goal: a small PCB that takes 5V from USB-C, charges a 1-cell LiPo battery, and provides a clean 3.3V rail for an ESP32-C3 + peripherals (e.g. Sharp Memory LCD).

## Electrical

- Input: USB-C (USB2.0), 5V sink (no USB-PD)
- Battery: 1S LiPo pouch (3.0V to 4.2V), protected pack recommended
- Charging: 1S Li-ion charger with power-path (load sharing)
- Charge current target: ~500mA (tunable)
- Outputs:
  - `3V3` regulated output rail (switchable)
  - `VBAT` raw battery rail available for measurement/debug

Notes:

- Primary target is a custom 3.3V design (ESP32-C3 + peripherals). No 5V boost in v1.
- If a dev board requires 5V input, it will not be supported from battery unless a boost stage is added in a future revision.

## UX / Indicators

- Output on/off: switch controls `3V3` rail enable
- LEDs:
  - Charge status: 1x LED (single-color OK); blink while charging, solid when charge complete
  - Power status: 1x LED on when `3V3` output is enabled

## USB Data (Future-Proofing)

- D+ and D- are brought to accessible pads/test points for future use.
- No data function is required for v1 (power-only behavior is OK).

## Mechanical / Manufacturing

- Assembly: PCB house assembly (no hand-solder requirement)
- Size: as small as reasonable (no fixed constraints)
