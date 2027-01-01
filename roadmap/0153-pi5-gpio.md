# 0153: the Raspberry Pi 5's own two GPIO controllers are regions

Kind: language
Status: done, changelog "The Raspberry Pi 5's own two GPIO controllers are
regions"; both suites and `--virt` green; not run on a Pi 5
Needs: 0146

## Why

L0S's `probes/driver/REQUEST-pi5-gpio.md`. Its `sdhci` driver runs the
microSD card at 3.3 V, 25 MB/s at most, where the slot goes to 104 at
1.8 V. The switch, and the power cycle that undoes a failed one, are pins
3 and 4 of `gio_aon`, over which the host gives no region. L0S's roadmap
0094 would go further with it.

## The plan

- spec boards/pi5.md: the Devices table gains `gio_aon`, 0x107D517C00,
  and `gio`, 0x107D508500, 0x40 each; a paragraph on their registers and
  pins, which pins hold up the board, and that a write is of a whole bank;
  `sdio1`'s paragraph no longer says `gio_aon` is no region
- `runtime/board/pi5-aarch64.devices`: the two lines, and
  `pi5-aarch64-devices.ll` written again from it; no interrupt
- `tests/virt/pi5/gpio`: opens both, and ranges beside them that are none
- not `pinctrl_aon` and `pinctrl`, which the request made optional: their
  sizes and layouts differ between the two silicons, and nothing waits
- no emulator: checked by building and linking; a first run is L0S's

## Done when

- the checklist in the `l0-bootstrap` skill

## Log

- 2027-01-01: opened from L0S's request; done the same day, on Linux.
  macOS was not run.
