# CLAUDE.md — zmk-config-xiphos

Notes for future sessions. Workspace-wide conventions live in `../CLAUDE.md`; this file is thin.

## What this is

ZMK config + bundled shield for **xiphos** (the 36-key board in `../xiphos`). Tier 1, Hunter's own.
Modeled on `../zmk-config-totem`'s out-of-tree-shield layout, but xiphos is **direct-wired**
(`zmk,kscan-gpio-direct`, `&pro_micro`) like cradio — not a matrix like Totem, and **nice!nano**,
not XIAO.

## Key facts

- xiphos = **cradio (34) + one outboard pinky key per half**, the extra key wired to **D0**
  (`&pro_micro 0`), the last free nice!nano header pin. All 18 broken-out GPIO per half are now used.
- Pin↔key mapping is the source of truth in `../xiphos/config.yaml` (the `Pn:` assignments in the
  MCU footprint). The overlays here mirror it exactly. **If the PCB wiring changes, update both.**
- Transform: 36 cols × 1 row; left = cols 0–17, right pushed to 18–35 via `col-offset = <18>`.
- Keymap (`config/xiphos.keymap`) is ported from `../zmk-config-sweep-pro` but **stripped of the
  trackpad / encoder / pointing behaviors** (xiphos has none). The two new pinky keys are SHIFT on
  the base layer, `&trans` elsewhere.

## Build

GitHub Actions (`build-user-config.yml`) → artifacts: `xiphos_left`, `xiphos_right`,
`settings_reset` (all `nice_nano_v2`). `west.yml` pins the same ZMK revision as zmk-config-totem.

## git — hands off

Per workspace policy, don't run git; hand Hunter the commands. HTTPS remote
`https://github.com/jusdisgi/zmk-config-xiphos` (not yet created as of scaffolding).
