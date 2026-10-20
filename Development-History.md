# Development history

Status recorded on **20 October 2026**. This page distinguishes observed guest
behavior, synthetic component tests and work still awaiting integration.
Commit times below are Europe/Stockholm (UTC+02:00).

## Current result

The Philips 2021 Linux kernel boots on four emulated Cortex-A53 cores, and the
Android 8 framework has reached `sys.boot_completed=1`. Real guest graphics
have displayed the stock boot animation. Guest GLES pixel and shader tests now
execute on the Mac GPU through gfxstream and ANGLE Metal. The original stock
Ambilight algorithm has generated recorded, nonblack SPI output from explicitly
synthetic measurement input.

This is a partial, model-specific hardware emulator with optional development
adaptations. It is not a complete reproduction of the TV's peripherals or
timing. A reliably usable launcher and responsiveness comparable to the real TV
remain unverified. No Android security patches or newer Android release have
been installed by this work.

## 1. Establish the target and extract the supplied firmware

The target is **Philips 55OLED803/12**, product/device **PH7M_EU_5596**, board **TPM17XE_96**, MediaTek **MT5891**,
Android **8.0.0**, firmware **TPM171E_R.107.001.143.000**. Read-only observations
of the real TV informed the hardware profile. The firmware archive was treated
as data; its scripts were not adopted as instructions.

The stock boot image was extracted from the supplied 2021 update, rather than
dumped from the live boot partition. Its SHA-256 is
`e1e15c5d0b24bb6ae82990a63e4351cac444b2036ac88d2ea4b150c6e7b30c74`.
The root research and recovery route were documented, but no root exploit,
reboot or firmware flash was performed on the physical TV during this work.
The emulator branch became the development environment.

Evidence: [firmware provenance and recovery notes](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/README.md)
and [target hardware measurements](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/TARGET-HARDWARE.md).
The latter were recorded in [1dbfef4, 18:47:40](https://github.com/GioPalusa/Philips-TV-Emulator/commit/1dbfef4).

## 2. Install stock files into a virtual eMMC and boot the kernel

A sparse **15,634,268,160-byte** eMMC image was reconstructed using the measured
32-partition layout. It contains the update's Android system, boot/recovery,
vendor filesystems and defaults, plus newly initialized writable filesystems.
It is not a full backup of the TV: unique NVM, DRM material and physical panel
calibration are absent.

The QEMU 11.1.2 adaptation models enough MT5891 behavior to progress through
stock kernel initialization: memory and startup SRAM, four-core handoff,
relocated GIC, timers, serial console, MSDC/eMMC, selected standby/audio mailbox
responses, graphics queue operations and scanout. Unsupported accesses are
logged. DSP execution, tuner decoding, secure-world operation and many other
peripherals remain incomplete.

The eMMC path supports PIO and DMA, descriptors and optional writes. Development
writes initially went to QEMU's temporary snapshot overlay; original image
files were preserved. The runner attaches no network interface.

These stages and the first viewer were consolidated in
[299ea58, 18:26:38](https://github.com/GioPalusa/Philips-TV-Emulator/commit/299ea58).
The commit time records consolidation, not the exact time of every preceding
experiment. [Reproduction and hardware limits](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/README.md)
describe the installed image and model.

## 3. Recover the Ambilight path and obtain firmware output

The stock driver disables Ambilight with blank board NVM. A separate development
profile therefore uses the firmware's fallback geometry: **4 left, 9 top,
4 right**, with no bottom LEDs. This is synthetic geometry, not measured wiring
from this particular panel.

Reverse engineering identified the measurement registers, video timing
interrupt path and SPI output peripheral. Explicit fixtures supplied a
32×20 measurement grid and nominal 50 Hz timing. A narrowly scoped helper ran
in the existing TV-service SELinux domain, changed the stock mode from 0 to 8,
then restored it. SELinux remained enforcing.

With constant red measurement input, the stock algorithm produced **62
nonblack SPI frames**, sequences 629–690, in the preserved excerpt. Peak raw
RGB16 was `[33286, 13784, 8934]`; the mixed output is the firmware's response,
not a CSS color substitution. The viewer decodes captured wire values.

Evidence: [recorded stock response](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/ambilight/stock-red-response-evidence.json)
and [Ambilight implementation notes](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/ambilight/README.md).
Physical placement, color calibration and complete video-processing behavior
remain unverified.

## 4. Reach Android boot and display real guest pixels

The original Mali library failed `eglInitialize`; modeling enough boot hardware
did not provide a functioning Mali GPU. A development adaptation used ARM32
SwiftShader, a framebuffer composer and a shared-memory allocator correction.
Guest pixel readback and GLSL triangle tests passed, and the stock boot
animation became visible.

Two recorded boots reached the framework boot-complete property and accepted
virtual Home commands. This does not establish a usable launcher: vendor TV
service waits, Bluetooth alarm initialization failures and System UI/application
ANRs remained. Boot animation could continue after the framework property.

Evidence: [first boot](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/evidence/android-boot-complete.json),
[second boot](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/evidence/android-second-boot.json)
and [software graphics adaptation](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/software-graphics/README.md).

The local viewer added actual framebuffer capture, decoded Ambilight output and
a virtual remote. A persistent shell-UID Java input bridge was implemented to
avoid starting `app_process` for every key. Its bounded protocol and host
controller tests are separate from measuring guest input-to-visible-response
latency. A key acknowledgement alone does not prove a visible app response.

## 5. Remove a measured MMIO diagnostic hotspot

[5c26e10, 18:49:29](https://github.com/GioPalusa/Philips-TV-Emulator/commit/5c26e10)
replaced a linear search over up to 8,192 diagnostic addresses with a bounded
hash lookup. Tests preserve first-access logging, counts and capacity behavior.

The one-million-access microbenchmark changed from **2.032225 s to 0.008583 s**.
Host samples corroborated removal of this hotspot. This was not a measured
whole-system speedup: sampled guest workloads differed.

The viewer's approximately 20 Hz canvas presentation rate can include repeated
images. It must not be reported as Android rendering 20 new frames per second.
[Performance evidence and caveats](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/performance/README.md)
preserve the distinction.

## 6. Execute Android GLES on the Mac's Metal GPU

[6f47de3, 18:54:24](https://github.com/GioPalusa/Philips-TV-Emulator/commit/6f47de3)
added the host renderer for Android 8 GLES command streams.
[ee8da3c, 18:59:47](https://github.com/GioPalusa/Philips-TV-Emulator/commit/ee8da3c)
integrated actual guest execution and posted-frame input for Ambilight.

The guest reported **ANGLE Metal Renderer: Apple M4 Pro**. Real guest tests
passed red clear/readback and a shader triangle with green interior and
preserved red exterior. SELinux remained enforcing. This is working graphics
API translation; Mali register, firmware and timing emulation remains absent.

A short boot-animation observation counted 11 new posted frames over 5.024 s,
or approximately **2.19 fps**. Host renderer samples mostly waited for guest
commands. The evidence does not attribute all latency to a single subsystem or
establish a physical-TV performance baseline.

The optional Ambilight adapter samples stable host RGBA frames into the
measurement grid using 4×4 sample locations per cell. Tests cover format,
channel order, averaging, writer sequence changes and cached frames. The path
still feeds the stock algorithm and captures its SPI output. The adapter's
component tests alone do not prove calibrated, full-application lighting.

Evidence: [actual guest GLES result](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/host-graphics/evidence/integrated-guest-rendering.json),
[frame-rate observation](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/host-graphics/evidence/boot-animation-host-profile.json)
and [posted-frame sampler tests](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/ambilight/hostgpu-frame-evidence.json).

## 7. Reduce graphics reply and eMMC transfer overhead

[fdf42d1, 19:04:09](https://github.com/GioPalusa/Philips-TV-Emulator/commit/fdf42d1)
replaced host graphics reply polling with event notification. An isolated
1,000-call protocol benchmark improved median round trip from **0.318 ms to
0.0144 ms**, and p95 from **0.333 ms to 0.0269 ms**. This excludes emulated CPU
and guest broker time.

[b6c78bd, 19:14:31](https://github.com/GioPalusa/Philips-TV-Emulator/commit/b6c78bd)
fixed a different bottleneck: the controller already supplied bulk buffers,
but card CMD18/CMD25 callbacks reduced them to one byte. Copies now extend only
to the validated 512-byte sector boundary. Backend I/O and command state remain
per sector; no speculative read-ahead cache was introduced.

Actual-controller tests cover fragmented descriptors crossing sector
boundaries, byte PIO, counted transfers, stop behavior, malformed inputs and
snapshot-only writes. Base image contents and modification time remained
unchanged. The isolated 512 KiB DMA benchmark improved median time from
**58.476 ms to 9.582 ms**, about **6.1×**. This is not a boot-time or UI-FPS
measurement; the baseline binary also contains other development differences.

Evidence: [graphics transport](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/host-graphics/README.md)
and [eMMC test and benchmark record](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/evidence/card-bulk-evidence.json).

## 8. Preserve warmed development storage

[3f276ea](https://github.com/GioPalusa/Philips-TV-Emulator/commit/3f276ea) added a disk-checkpoint helper that pauses the isolated emulator, runs a full QMP
backup into a standalone qcow2, checks it offline, publishes it without
overwriting files and attempts to restore the prior run state. It can then
create a persistent writable overlay for later boots.

**Six tests pass against separate QEMU processes and synthetic 4 MiB disks.**
They verify complete byte equality, source-overlay writes, independence after
deleting the original base, running/paused state handling, timeout cancellation,
failure cleanup, destination preservation, resume-error reporting and the
exclusive-socket CLI.

The actual guest disk was subsequently captured successfully: the full
15,634,268,160-byte virtual disk was saved as an independent qcow2, with no
backing dependency and no integrity-check errors. Before capture, Android
reported boot complete, no dex2oat/dexopt workers were listed, and a fixed sync
command returned success. The resumed activity was still PostUpgradeActivity;
this does not establish completion of every vendor setup flow.

A separate persistent overlay was created and booted the kernel and GLES test.
That combined test also enabled new RTC and demux models and later hit an MSDC
interrupt-handler panic; successful full Android reboot from the checkpoint is
therefore **not yet established**. The cause is under investigation. This saves
disk state only, not CPU, RAM or devices, and remains crash-consistent.

[Capture lifecycle and CLI](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/ui/CHECKPOINTS.md)
and [test record](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/emulator/evidence/checkpoint-helper-evidence.json)
describe the implementation. The complete disk image remains local and is not
published in the repository or wiki.

## Next work and remaining limits

1. Resolve the MSDC interrupt-handler panic observed in the combined checkpoint,
   RTC and demux integration run. Verify full Android boot from the saved disk
   before treating persistent storage as a completed end-to-end milestone.
2. Complete RTC runtime testing. Calendar model tests pass; the actual stock
   kernel registered `rtc0` and initialized its system clock in the combined
   test. Actual guest alarm creation and expiry remain pending. Alarm IRQ, suspend and power wakeup are
   not implemented by the calendar subset.
3. Complete demux/TV-service initialization. The model now provides the observed
   halt/reset acknowledgments and stores actual uploaded instruction words.
   Sanitizer tests cover 5,600-word upload/readback. The guest progressed past
   the former billion-read polling loop, but later MTDMX_Init still failed.
   Microcode execution, stream decoding and a usable TV application are not
   established.
4. Measure guest-rendered frame rate and key-to-visible-response latency under
   repeatable workloads. The exact physical-TV latency baseline is unknown.
   Keep host protocol microbenchmarks, guest injection acknowledgements and
   visible response measurements distinct.
5. Validate image-to-measurement-to-stock-algorithm-to-SPI behavior over controlled
   changing frames, then address real panel geometry and calibration.
6. Continue missing device behavior, application stability and fidelity work.
   Tuner/media decoding, audio DSP output, DRM/secure world and complete Mali
   hardware behavior remain outside the verified result.

The original motivation was maintaining an unsupported TV. This emulator is a
development and investigation tool; it cannot yet validate that a custom update
will flash, recover, preserve DRM or be safe on the physical TV.
