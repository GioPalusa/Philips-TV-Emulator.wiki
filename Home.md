# Philips 55OLED803/12 emulator

This wiki records the development of the emulator for the Philips **55OLED803/12** and its **TPM171E / MT5891** platform.

## Development record

- **[Development history](Development-History)** — chronological steps, breakthrough commits, measurements, evidence and unresolved work.
- [Target hardware and software](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/TARGET-HARDWARE.md) — observations from the actual TV and firmware identity.
- [Source and reproduction](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/README.md).

## Current status

The stock Android 8 framework has booted, and actual guest GLES pixel/shader tests execute through ANGLE Metal on the Mac. The stock Ambilight algorithm has produced captured SPI output in controlled tests. Performance parity, complete peripheral emulation, a reliably usable TV launcher and a safe custom firmware update are not established.

The history separates component tests from full guest results. Each verified breakthrough is committed and pushed, with the wiki updated to explain the change and its practical limits.

Last updated: **20 October 2026**.
