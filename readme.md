# zmk-config-xiphos

ZMK firmware config for **xiphos** — a 36-key direct-wired split ergo (nice!nano
per half). xiphos is electrically *cradio + one outboard pinky key per half*
(intended as a SHIFT), so it can't use the stock 34-key `cradio` shield; this
repo carries its own `xiphos` shield instead.

## Building (no toolchain needed)

Push to GitHub and the **Build** Action compiles the firmware in the cloud.
Download the `firmware` artifact from the run; it contains:

- `xiphos_left nice_nano_v2.uf2`  → flash to the **left** half (split central)
- `xiphos_right nice_nano_v2.uf2` → flash to the **right** half (peripheral)
- `settings_reset nice_nano_v2.uf2` → flash to either half to clear BT bonds

Flash by double-tapping reset to enter the bootloader, then dropping the `.uf2`
onto the `NICENANO` USB drive.

## Editing the keymap

Edit `config/xiphos.keymap`. The key-position numbers used by combos are
documented at the top of that file and in `config/boards/shields/xiphos/xiphos.dtsi`.

## Layout

```
 0  1  2  3  4        5  6  7  8  9        top
10 11 12 13 14       15 16 17 18 19        home
20 21 22 23 24 25    26 27 28 29 30 31     bottom  (20 / 31 = outboard pinky SHIFT)
         32 33       34 35                 thumbs
```

## Hardware notes

- Switches are direct-wired (one nice!nano pin per key, to GND). Pin assignments
  are kept in lockstep with the ergogen `config.yaml` in the `xiphos` hardware repo.
- The 18th key per half uses pin **D0** — the last free broken-out GPIO on the
  nice!nano. With it, the controller's header pins are fully used.

The shield definition is derived from the upstream ZMK `cradio` shield
(MIT licensed). Repo layout follows GEIGEIGEIST's TOTEM config.
