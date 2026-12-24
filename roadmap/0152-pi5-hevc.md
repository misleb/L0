# 0152: the Raspberry Pi 5's HEVC decoder is a region, and its interrupt given

Kind: language
Status: done, changelog "The Raspberry Pi 5's HEVC decoder is a region,
and its interrupt given"; both suites and `--virt` green; run on
a Pi 5
Needs: 0146

## Why

L0S's `probes/media/REQUEST-pi5-hevc.md`. Its slideshows are to show short
H.265 clips, which the Pi 5 decodes in hardware into a layout the HVS
reads as it is. A driver for the decoder got "no device there" from
`(region_open 68727865344 65536)`, and interrupt 130 is not one the host
gives. L0S's roadmap 0083 waits on it.

## The plan

- spec boards/pi5.md: the Devices table gains the decoder, 0x1000800000,
  0x10000, its interrupt control, 0x1000840000, 0x1000, and `iommu2`,
  0x1000005100, 0x80; a paragraph on what they are for and what memory a
  program reaches by them; the interrupts gain 130
- `runtime/board/pi5-aarch64.devices`: the three lines, and
  `pi5-aarch64-devices.ll` written again from it;
  `l0_board_irq_exists` gives 130
- `tests/virt/pi5/hevc`: opens the three, and ranges beside them that are
  none; `hvs` had `iommu2` as a range that is none, and `hvs_eof` 130 as an
  interrupt that is none, so each takes another
- no emulator: checked by building and linking; a first run is L0S's

## Done when

- the checklist in the `l0-bootstrap` skill

## Log

- 2026-12-23: opened from L0S's request; done the same day. On a Pi 5
  (D0, 8 GB) a program of L0S's opened the three, was refused a byte past
  each one's end, and had 130 bound and 131 refused. The decoder was not
  started.
