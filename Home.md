# Philips 55OLED803/12 emulator

This wiki records the development of the emulator for the Philips **55OLED803/12** and its **TPM171E / MT5891** platform.

## Development record

- **[Development history](Development-History)** — chronological steps, breakthrough commits, measurements, evidence and unresolved work.
- [Target hardware and software](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/TARGET-HARDWARE.md) — observations from the actual TV and firmware identity.
- [Source and reproduction](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/README.md).

## Physical TV: Google TV Home

An adapted Google TV Home launcher is now installed on the real TV. Android remains **8 / API 26**. The owner has confirmed the Spotify focus fix and long-OK app pinning; native HDMI/Ambilight, Play Store and Assistant have separate earlier physical test results. Signed-in Google TV Home and full Google TV setup remain unresolved.

**[Physical TV changes, verification and remaining limits](Google-TV-on-the-Physical-TV)** covers the installed build, notifications, app ordering, account/token tests and rollback preparation.

## Emulator status

The stock Android 8 framework has booted, and actual guest GLES pixel/shader tests execute through ANGLE Metal on the Mac. The stock Ambilight algorithm has produced captured SPI output in controlled tests. Performance parity, complete peripheral emulation, a reliably usable launcher inside the model-specific emulator and a safe custom firmware update are not established.

The history separates component tests from full guest results. Repository commits and the physical-TV findings are linked separately. Local APKs and raw diagnostic captures are not implied to be published by a wiki entry.

Last updated: **21 October 2026**.
