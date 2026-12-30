# Smoke Detector Firmware Reprogramming Project

**Research log — 30 December 2026**

## Scope and safety
This is a read-only embedded-debugging investigation on a disassembled, retired smoke-detector board. It is not a repaired or safety-certified alarm. Do not rely on modified or unverified hardware for smoke or carbon-monoxide detection. No original target firmware, credentials, personal information or bypass procedures are included.

## Hardware and tools
- ESP32-S3 development board used as the SWD probe.
- NXP Kinetis MK24FN1M0VLL12 (ARM Cortex-M4) target.
- Arduino-based experimental probe software; serial logging; earlier CMSIS-DAP/OpenOCD attempts.

## Documented bench wiring

The probe used in this experiment was an **ESP32-S3-N16R8** board (16 MB flash, 8 MB PSRAM, native USB). The target was the **MK24FN1M0VLL12**, a 100-lead LQFP Kinetis K24. The five wires in this particular retired-board setup were:

| Wire colour | ESP32-S3 connection | Target board connection | K24 pin (official package numbering) | Signal |
|---|---|---|---:|---|
| Orange | GPIO10 | Test pad 1 | 34 | SWD_CLK |
| Blue | GPIO8 | Test pad 2 | 37 | SWD_DIO |
| Green | GND | Test pad 4 | 41 | VSS / ground |
| Yellow | 3.3 V | J5 solder point 21 | 40 | VDD |
| Turquoise | GPIO7 | Reset connection | 52 | RESET_b |

These are recorded connections from our individual bench experiment, not a universal board connector assignment or manufacturer-endorsed repair procedure. The original orange connection was corrected from pin 33 to pin 34. Approx. 3.3 V was measured between yellow and green and between turquoise and green. Measurements on the detached target indicated no direct ground short on either signal line. The board was isolated from mains and no separate power source was connected in parallel.

## Probe firmware and test history

| Revision | Observation |
|---|---|
| Original ESP USB bridge / OpenOCD | ESP enumerated over USB; no valid target debug ID. |
| V1 | All-high raw responses at 1 and 5 kHz. |
| V2 | Repeated apparent ACK=4 with reset held. |
| V3 | Apparent ACK=4 repeated after reset release across multiple delays. |
| V4 | Captured raw responses; corrected bit alignment; eight valid DPIDR reads. |
| V5 | Confirmed DPIDR and read CTRL/STAT; debug power acknowledgement bits still zero. |

The custom probe revisions were built as Arduino sketches for ESP32-S3 and flashed to the ESP32-S3 only. The ESP flash writes were checksum verified. The K24 target was not flashed.

## Problem and investigation
The original probe could be detected over USB, but the target did not return a valid debug-port response. Early tests displayed all-high samples (111) or ACK=4. Multiple clock speeds, reset states and input pull configurations were tested. Rather than assuming a locked or damaged target, the fourth probe revision logged the raw response and compared bit alignments.

## Verified result
A one-clock sampling offset explained the apparent ACK=4 in the experimental probe. With the corrected alignment, the read-only ARM Debug Port ID Register (DPIDR) returned a consistent result.

| Property | Result |
|---|---|
| SWD ACK | 1 (OK) |
| DPIDR | 0x2BA01477 |
| Parity | Correct |
| Repeated observations | 8/8 |
| Tested clock rates | 1 and 5 kHz |
| Target flash modifications | None |

Example comparison from the same raw capture:

```text
Offset 0: ACK=1, DPIDR=0x2BA01477, parity valid
Offset 1: ACK=4, DPIDR=0x15D00A3B, parity valid
```

A valid parity bit alone is therefore insufficient. Check the ACK, expected register structure and consistency across repeated observations. The DPIDR identifies the debug-port architecture, not the unique target or its flash contents.

## Current status
A fifth test confirmed the DPIDR again and read the DP CTRL/STAT register. The debug power-up request was acknowledged at the protocol level, but the corresponding status bits remained zero. Access to the target flash and its protection status has **not** been established. No target firmware has been written, erased or extracted.

## References
- [NXP K24 datasheet](https://www.nxp.com/docs/en/data-sheet/K24P144M120SF5.pdf)
- [Espressif USB Bridge](https://github.com/espressif/esp-usb-bridge)
- [Espressif SWDIO direction pull request](https://github.com/espressif/esp-usb-bridge/pull/40) (related investigation; not established as the cause of the original bridge failure).

## Takeaway
When an SWD probe repeatedly reports unexpected acknowledgements, verify sampling alignment and protocol framing before drawing conclusions about the target. For a beginner, a supported commercial or manufacturer-provided debug probe can reduce time spent implementing the transport.
