# OpenDrone Betaflight

The Betaflight firmware for the OpenFC Lite (30x30, RP2354B) and OpenFC Lite Mini (20x20, RP2354A), and how it was tested. Reviewers and maintainers start here.

## Where everything is

| What | Where |
| --- | --- |
| Board targets (`config.h`, `config.mk`, `pico_flash_mem.ld`) | [OpenDrone-hw/betaflight-config](https://github.com/OpenDrone-hw/betaflight-config), branch `odro-openfc-lite`, folder `configs/ODRO/`; upstream PR [betaflight/config#1284](https://github.com/betaflight/config/pull/1284) |
| Firmware source | This repository, branch `opendrone/2026.6` |
| Schematics, pin maps | [OpenFC-Lite](https://github.com/OpenDrone-hw/OpenFC-Lite), [OpenFC-Lite-Mini](https://github.com/OpenDrone-hw/OpenFC-Lite-Mini) |

`opendrone/2026.6` is upstream `2026.6-maintenance` plus:

| Commit | Upstream |
| --- | --- |
| PICO: SD card init timeout, asyncfatfs cache, PIO UART state machines, LED strip inversion | merged on master: #15787, #15788, #15901, #15900, #15967 |
| BMI270 `ALIGN_AS_ICM` rotation direction (BMI270 part only) | backport of #15971 |

Without the #15971 backport a BMI270 with `ENABLE_BMI270_ALIGN_AS_ICM` on 2026.6 comes out rotated 180 degrees from the ICM-42688-P on the same footprint.

## Targets

| | OpenFC Lite Mini | OpenFC Lite |
| --- | --- | --- |
| Board name | `OPENFC_LITE_MINI` | `OPENFC_LITE` |
| Manufacturer ID | `ODRO` | `ODRO` |
| Flash | 2 MB in package | 2 MB in package |
| Gyro | BMI270 fitted, ICM-42688-P footprint | BMI270 fitted, ICM-42688-P footprint, CLKIN |
| `GYRO_1_ALIGN` | `CW180_DEG` | `CW90_DEG` |
| UART0 | digital VTX, MSP DisplayPort | digital VTX, MSP DisplayPort |
| UART1 | receiver, CRSF | receiver, CRSF |
| PIO UART0 | spare, RX shared with ESC telemetry | receiver connector |
| PIO UART1 | | peripheral connector, RX shared with ESC telemetry |
| Analog OSD | FB OSD on PIO2 | FB OSD on PIO2 |
| LED strip | PIO1, inverted (N-FET level shifter) | PIO1 |
| PINIO1 | 10 V VTX rail, on at boot, mode USER1 turns it off | same |
| VBAT scale | 110 (100k/10k) | 110 (100k/10k) |
| Current scale | 200 (OpenESC 20x20) | 100 (OpenESC 30x30) |
| DShot telemetry | on | on |

Choices made on purpose:

- **OSD defaults to MSP DisplayPort on UART0.** The kits ship with a DJI O4. Analog users select FB OSD in the OSD tab.
- **LED strip on PIO1.** On PIO2 it shares the PIO with the FB OSD, whose program then no longer fits and the OSD stays blank.
- **PIO budget on the OpenFC Lite.** PIO0 DShot, PIO1 both PIO UARTs (TX3/RX3; TX4/RX4 with ESC telemetry on RX4) plus the LED strip, PIO2 the FB OSD. With #15901 receive-only ESC telemetry takes one state machine, so GPS on PIOUART0 + ESC telemetry + LED strip fit; both PIO UARTs fully used plus the LED strip do not.
- **`DEFAULT_VOLTAGE_METER_SCALE 110` is set explicitly.** The PICO platform default is 100, not the 110 of the other platforms.
- **Modes, rates, beacon and port roles beyond the defaults go in a Betaflight preset, not in the target**, per Betaflight's target guidance.

## Build

```sh
make CONFIG=OPENFC_LITE_MINI CONFIG_DIR=<betaflight-config checkout> OPTIONS="USE_MAG USE_BARO"
make CONFIG=OPENFC_LITE      CONFIG_DIR=<betaflight-config checkout> OPTIONS="USE_MAG USE_BARO"
```

Arm GCC 13.3 (`make arm_sdk_install`); a newer system GCC fails.

The build options stay `USE_MAG USE_BARO`. Betaflight resets every setting when a new firmware has a settings group the saved config lacks, so changing the options between releases wipes users' setups. Always `diff all` before flashing.

### The images on opendrone.be

**OpenFC Lite**, for rev3.3 and rev3.4. Check out [betaflight `d6939ca`](https://github.com/OpenDrone-hw/betaflight/tree/d6939ca84d12bfe4b0f56fbb3495af1af1c97d0f)
and [betaflight-config `3b9d568`](https://github.com/OpenDrone-hw/betaflight-config/tree/3b9d568418e1f9f9987ab29de2426f628fd30091/configs/ODRO/OPENFC_LITE)
side by side. The target uses `config.h`, `config.mk` and `pico_flash_mem.ld`.
Start in a clean `betaflight/` tree with Arm GCC 13.3.Rel1
and `picotool` 2.3.0 on your path. The submodule pins Pico SDK `ee68c78d`.

```sh
git submodule update --init --checkout --recursive -- lib/modules/pico-sdk
SOURCE_DATE_EPOCH=1796315832 make \
  CONFIG=OPENFC_LITE \
  CONFIG_DIR=../betaflight-config \
  OPTIONS="USE_MAG USE_BARO" \
  PICOTOOL="$(command -v picotool)"
```

The timestamp reproduces the release build date. Compare the resulting
`obj/betaflight_2026.6.3_RP2350B_OPENFC_LITE.uf2` with the [rev3.3 file](https://github.com/OpenDrone-hw/OpenFC-Lite/tree/main/firmware).

**OpenFC Lite Mini**, for rev3.3 and rev3.4: betaflight [`f5f05a4`](https://github.com/OpenDrone-hw/betaflight/tree/f5f05a4fce)
and betaflight-config [`673b338`](https://github.com/OpenDrone-hw/betaflight-config/tree/673b3380f1), target
`OPENFC_LITE_MINI_RP2350A` (manufacturer `OPDR`). The build of the `ODRO` target above uses
`CONFIG=OPENFC_LITE_MINI` and `SOURCE_DATE_EPOCH=1796315823`; that file is in the
[archive](https://github.com/OpenDrone-hw/OpenFC-Lite-Mini/tree/main/firmware/archive) and did not go through board QC.

The boards have different pin assignments. Use only the image for your board.

## Tested on hardware

Two complete builds: a 3 inch on the OpenFC Lite Mini rev3.3 and a 5 inch on the OpenFC Lite rev3.3, OpenESC, OpenRX, DJI O4 Pro. Each check passed on both unless noted.

| Check | Result |
| --- | --- |
| Every pin in the target against the KiCad netlist | Mini 30/30, Lite 35/35 |
| Board orientation in the Setup tab, default alignment | correct |
| CRSF receiver on UART1, link and telemetry | works |
| O4 OSD over MSP DisplayPort | works (only warnings show until OSD elements are enabled) |
| USER1 on a switch cuts and restores the VTX rail | works |
| Status LED | works |
| Motor order, props in, bidirectional DShot | correct, 0 % invalid RPM telemetry |
| VBAT reading | plausible against the bench supply (supply not calibrated) |
| Same-options reflash keeps settings | 7 of 7 reflashes |
| Flight | both flew normally |
| Beeper pad | not tested, no buzzer fitted |
| SD card blackbox | not tested, no card fitted |

## Difference to betaflight/config #1281

| #1281 | Effect | Here |
| --- | --- | --- |
| No `ENABLE_BMI270_ALIGN_AS_ICM`, no `GYRO_1_ALIGN` | board orientation wrong by default | both set, verified |
| LED strip on the default PIO2 | FB OSD program no longer fits, analog OSD blank | `PIO_LEDSTRIP_INDEX 1` |
| No `config.mk` / linker file | flash size and boot stage 2 not set for the 2 MB in-package flash | 2 MB set |
| No `BEEPER_INVERTED`, `LED0_INVERTED`, LED strip inversion | beeper and status LED drive with the wrong polarity on these boards | set |
| No `PINIO1_BOX` | no mode to switch the VTX rail | USER1 |
| No current scale, no DShot telemetry default | wrong current, no RPM filter out of the box | set |
| `GPS_UART` on PIO UART0 | on the Lite that is the receiver connector | no GPS default |
| ICM-42688-P drivers missing | second-source gyro not detected | included |
| Lite file says "OpenFC-Lite-Mini Rev 2: 20x20" and links incutec-hw | wrong board in the header | corrected |
| `ODRO` not in `Manufacturers.md` | target not accepted | `ODRO` added |
