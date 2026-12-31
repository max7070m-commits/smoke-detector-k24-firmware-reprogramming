# Bringing a Retired Smoke Detector Back to Life: Reprogramming the K24 MCU

**Successful embedded lab experiment — 31 December 2026, 17:18 CET**

> **Milestone achieved:** We wrote a small custom test program into the K24's internal flash, verified the programmed bytes, reset the microcontroller, and observed the program executing from flash. This is a retired, disassembled board used only for experimentation. It is not a repaired or safety-certified smoke or carbon-monoxide alarm.

## Latest result

| Test | Verified outcome |
|---|---|
| ESP32-S3 programmer V11 | Installed, verified, started and answered over USB |
| K24 SWD connection | Valid debug ID and successful target identification |
| Original K24 flash backup | Two independent complete 1 MiB reads with matching SHA-256 |
| Original flash comparison immediately before the write | All 1,024 block checksums matched; zero differences |
| Own program loaded into SRAM | Read-back and execution verified; counter advanced from 25 to 50 |
| K24 internal flash | One 4 KiB sector programmed and read-back verified |
| Own program executing after reset | Counter advanced from 107 to 140 |
| Final programmer result | `FLASH VERIFIED`, `LAEUFT`, exit code 0 |

Only the first 4 KiB of the 1 MiB K24 flash was changed for this test. The remaining flash was not intentionally modified. The new firmware is a minimal laboratory counter demo, not a complete replacement for the original product software.

## Hardware and software that worked

- **Target:** NXP Kinetis MK24FN1M0VLL12, ARM Cortex-M4, up to 120 MHz, 1 MiB internal flash, 256 KiB SRAM, 100-pin LQFP.
- **Programmer:** ESP32-S3-N16R8 development board, 16 MiB flash, 8 MiB PSRAM, native USB.
- **Interface:** Five-wire Serial Wire Debug (SWD) connection, as recorded below, on the isolated retired bench board.
- **Host:** Lenovo Windows laptop, external power connected during the final flash test.
- **Software:** Custom Arduino-based ESP32-S3 programmer V11, esptool 5.3.1 for the ESP programmer, and a Python/pyserial host utility for the laboratory tests. V11 was developed collaboratively with Claude; GPT carried out and recorded the hardware tests. Muse provided independent review.

## How we reached a working solution

This is a research log of the successful experiment, rather than a universal repair or flashing instruction.

1. Repeated SWD transport tests isolated an earlier one-clock sampling-alignment error. The valid ARM debug-port ID was subsequently reproduced.
2. A later custom read-capable revision enabled a complete private read of the K24's original internal flash. Two 1 MiB backups matched exactly.
3. Before replacing the ESP programmer application, its full 16 MiB flash was backed up privately. An earlier USB communication error was resolved by restarting the ESP in its ROM download mode and using esptool without loading a new helper stub. A separate 128 KiB control read also matched the backup.
4. The new V11 programmer application was installed on the ESP32-S3 without replacing its partition table or stored profiles. After an ESP reset, the programmer reported its version correctly over USB.
5. The V11 target probe succeeded. A small non-peripheral laboratory application was then written to K24 SRAM, read back and executed; its increasing counter provided direct evidence of execution.
6. Before the permanent proof-of-concept write, a complete checksum comparison of the target flash against the verified original backup was performed. All 1,024 blocks matched.
7. With the owner's explicit approval and the laptop connected to its power supply, the controlled experiment programmed one 4 KiB sector with custom laboratory code. The programmer verified the bytes and the new counter program executed following reset. No full-chip erase or security-unlock procedure was used.

## Recorded bench setup (historical)

The following table documents the previously reported connections on this individual board. It is not a recommendation to reproduce the connections on a different board or on any installed safety device. Do not connect additional supplies to an unverified USB or power rail.

The probe used in this experiment was an **ESP32-S3-N16R8** board (16 MB flash, 8 MB PSRAM, native USB). The target was the **MK24FN1M0VLL12**, a 100-lead LQFP Kinetis K24. The five wires in this particular retired-board setup were:

| Wire colour | ESP32-S3 connection | Target board connection | K24 pin (official package numbering) | Signal |
|---|---|---|---:|---|
| Orange | GPIO10 | Test pad 1 | 34 | SWD_CLK |
| Blue | GPIO8 | Test pad 2 | 37 | SWD_DIO |
| Green | GND | Test pad 4 | 41 | VSS / ground |
| Yellow | 3.3 V | J5 solder point 21 | 40 | VDD |
| Turquoise | GPIO7 | Reset connection | 52 | RESET_b |

These are recorded connections from our individual bench experiment, not a universal board connector assignment or manufacturer-endorsed repair procedure. The original orange connection was corrected from pin 33 to pin 34. Approx. 3.3 V was measured between yellow and green and between turquoise and green. Measurements on the detached target indicated no direct ground short on either signal line. The board was isolated from mains and no separate power source was connected in parallel.

## Historical troubleshooting (30 December 2026)

The early tests below were **read-only with respect to the K24**. They are retained for transparency; the successful V11 results above supersede the earlier limitations.

## Probe firmware and test history

| Revision | Observation |
|---|---|
| Original ESP USB bridge / OpenOCD | ESP enumerated over USB; no valid target debug ID. |
| V1 | All-high raw responses at 1 and 5 kHz. |
| V2 | Repeated apparent ACK=4 with reset held. |
| V3 | Apparent ACK=4 repeated after reset release across multiple delays. |
| V4 | Captured raw responses; corrected bit alignment; eight valid DPIDR reads. |
| V5 | Confirmed DPIDR and read CTRL/STAT; debug power acknowledgement bits still zero. |

The custom probe revisions were built as Arduino sketches for ESP32-S3 and flashed to the ESP32-S3 only. The ESP flash writes were checksum verified. The K24 target was not flashed during these early V1–V5 tests. Later results are documented above.

## Problem and investigation
The original probe could be detected over USB, but the target did not return a valid debug-port response. Early tests displayed all-high samples (111) or ACK=4. Multiple clock speeds, reset states and input pull configurations were tested. Rather than assuming a locked or damaged target, the fourth probe revision logged the raw response and compared bit alignments.

## Early verified result (V4–V5)
A one-clock sampling offset explained the apparent ACK=4 in the experimental probe. With the corrected alignment, the read-only ARM Debug Port ID Register (DPIDR) returned a consistent result.

| Property | Result |
|---|---|
| SWD ACK | 1 (OK) |
| DPIDR | 0x2BA01477 |
| Parity | Correct |
| Repeated observations | 8/8 |
| Tested clock rates | 1 and 5 kHz |
| Target flash modifications during V4–V5 | None |

Example comparison from the same raw capture:

```text
Offset 0: ACK=1, DPIDR=0x2BA01477, parity valid
Offset 1: ACK=4, DPIDR=0x15D00A3B, parity valid
```

A valid parity bit alone is therefore insufficient. Check the ACK, expected register structure and consistency across repeated observations. The DPIDR identifies the debug-port architecture, not the unique target or its flash contents.

## Current limitations and next research goals

- The K24 starts the new laboratory counter program after reset. A true cold-power-cycle test has not yet been documented.
- The original backups are retained privately. Restoration has not been demonstrated on real hardware.
- LED-ring, light sensor, speaker, wireless and USB functions have not yet been implemented or verified in the custom firmware.
- The original firmware no longer starts because its first sector was replaced. This board must remain an experiment, never a functioning smoke or CO safety device.
- The product's Micro-USB port is a service connector. Its ability to supply the full board has not been established, and external power must not be assumed from firmware behavior.

## References

- [NXP K24 datasheet](https://www.nxp.com/docs/en/data-sheet/K24P144M120SF5.pdf)
- [NXP MK24FN1M0VLL12 product information](https://www.nxp.com/part/MK24FN1M0VLL12)
- [Espressif USB Bridge](https://github.com/espressif/esp-usb-bridge)
- [Espressif SWDIO direction pull request](https://github.com/espressif/esp-usb-bridge/pull/40) (related investigation; not established as the exact cause of the original bridge failure).
- [ESPTool documentation](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/)
- [Google Nest Protect USB port information](https://support.google.com/googlehome/answer/9247635)

**Privacy and scope:** Original firmware dumps, device-specific identifiers, credentials, Wi-Fi data, private files and protection-bypass procedures are not published. The test demonstrates a programmable microcontroller on a retired board, not a restored smoke detector.
