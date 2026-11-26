# DP2VGA - DisplayPort to VGA DAC (njz3)

The DP2VGA developed by njz3 is an active DisplayPort-to-VGA digital-to-analog converter (DAC) based on the Realtek RTD2166-CG. It is designed with native CRT gaming in mind, including low pixel clocks, progressive and interlaced video modes, and EDID passthrough.

It allows compatible GPUs with DisplayPort outputs to provide analog RGB to CRT displays and downstream analog video interfaces. It is not a scaler or a scan converter: the GPU must generate the correct CRT-compatible video timings.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-PCB-Front.jpg" alt="njz3 DP2VGA - assembled prototype PCB" width="650" />
  <br/><b>njz3 DP2VGA - assembled prototype PCB</b>
</p>

---

<details>
<summary>📚 Table of Contents (click to expand)</summary>

- [Why This DAC Was Developed](#why-this-dac-was-developed)
- [Features and Specifications](#features-and-specifications)
- [PCB Overview](#pcb-overview)
  - [Status LEDs and Diagnostics](#status-leds-and-diagnostics)
- [Power Supply](#power-supply)
  - [Powering a downstream encoder through VGA pin 9](#powering-a-downstream-encoder-through-vga-pin-9)
- [EDID Passthrough](#edid-passthrough)
- [Low Pixel Clocks and CRT Timings](#low-pixel-clocks-and-crt-timings)
  - [High Refresh Rates and Minimum Pixel Clock](#high-refresh-rates-and-minimum-pixel-clock)
- [Resolution Switching](#resolution-switching)
  - [Testing Resolution Switching](#testing-resolution-switching)
- [Connecting the DAC to Batocera](#connecting-the-dac-to-batocera)
  - [RGBHV and RGBS Compatibility](#rgbhv-and-rgbs-compatibility)
- [Firmware and Programming Interface](#firmware-and-programming-interface)
  - [RTD2166 Firmware Architecture](#rtd2166-firmware-architecture)
  - [SPI Flash and Programmers](#spi-flash-and-programmers)
  - [In-Circuit Programming Limitations](#in-circuit-programming-limitations)
- [Enclosure and Production](#enclosure-and-production)
  - [Production and Quality Control](#production-and-quality-control)
- [Troubleshooting](#troubleshooting)
- [Availability and Ordering](#availability-and-ordering)
- [Related Wiki Pages](#related-wiki-pages)

</details>

---

## Why This DAC Was Developed

Commercial DisplayPort-to-VGA adapters are generally intended for conventional PC displays. For native CRT gaming, low pixel clock support, interlaced modes, EDID handling and reliable resolution changes are particularly important. Even adapters using the same converter chip can behave differently depending on their firmware and circuit design.

The DP2VGA provides a dedicated hardware solution with downstream EDID passthrough, separate USB power and an accessible firmware programming interface.

## Features and Specifications

| Feature | Description |
| --- | --- |
| DAC | Realtek RTD2166-CG |
| Input | Full-size DisplayPort |
| Output | DE-15 VGA, analog RGBHV |
| Power | External 5 V USB-C; alternate VGA-side supply with appropriate configuration |
| Internal regulator | 3.3 V |
| EDID | Passthrough from compatible downstream devices |
| Firmware | External SPI flash (Macronix MX25L512EOI on the tested board, 512 Kbit / 64 KiB, 3.3 V) |
| Programming | Dedicated six-pin PROG interface |
| RGB output | 75-ohm resistors on the R, G and B paths |
| Status indicators | LED5V, LED3V3, LED_HPD |
| CRT video | Native 15 kHz progressive and interlaced modes with compatible source timings |
| Low pixel clock | Demonstrated down to 4 MHz at 15 kHz |
| Vertical frequency | Demonstrated from 43 to 67 Hz at 15 kHz |
| VGA pin 9 | Supplies 5 V to compatible downstream devices in normal USB-powered configuration |
| Enclosure | 3D-printable design |

The green prototype PCB shown in the photographs is marked `DP2VGA by njz3 2026-05-04`. Later production photographs show blue boards. Check the markings and instructions on your own board before changing its configuration.

## PCB Overview

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-PCB-Back.jpg" alt="Rear PCB and power supply instructions" width="650" />
  <br/><b>Rear PCB and power supply instructions</b>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-RTD2166-Chip-Closeup.jpg" alt="Realtek RTD2166-CG and surrounding components" width="350" />
  <br/><b>Realtek RTD2166-CG and surrounding components</b>
</p>

| Marking | Function |
| --- | --- |
| DP_IN | DisplayPort input |
| USB_5V | External 5 V USB-C power |
| VGA_OUT | Analog RGB output |
| REG3V3 | 3.3 V voltage regulator |
| LED5V / LED3V3 | Power rail indicators |
| LED_HPD | Hot plug detect indicator |
| J_POWER | Alternate power supply configuration |
| PROG | SPI flash programming interface |

### Status LEDs and Diagnostics

| Indicator | Meaning |
| --- | --- |
| `LED5V` | Presence of the 5 V power rail |
| `LED3V3` | Presence of the regulated 3.3 V rail |
| `LED_HPD` | DisplayPort Hot Plug Detect (HPD) status |

The HPD indicator provides a useful visual reference when investigating DisplayPort disconnects or link resets during resolution switching. If it goes out when the picture disappears, check the power supply and DisplayPort connection as well as the source mode.

An illuminated HPD LED does not guarantee that a valid video stream is present or that link training has not occurred. Brief HPD events may not be visible to the eye. Use the LEDs as diagnostic aids rather than definitive proof of the cause of a switching delay.

## Power Supply

The adapter does not use the DisplayPort 3.3 V supply on pin 20. The normal power source is a suitable 5 V USB supply connected to the USB-C port. In this configuration, the adapter also supplies power to the VGA port, as described on the rear PCB.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-DisplayPort-and-USB-C-Inputs.jpg" alt="DisplayPort and USB-C input connectors" width="500" />
  <br/><b>DisplayPort and USB-C input connectors</b>
</p>

> [!IMPORTANT]
> If a compatible downstream VGA device provides 5 V on VGA pin 9, the board offers an alternate power arrangement via `J_POWER`. The rear PCB explicitly warns not to use the USB power plug in this configuration. Disconnect all power before changing the jumper and verify the exact setting for your hardware revision. Use the normal USB power configuration if unsure.

USB-C is for power, not USB video or DisplayPort Alt Mode. The video input is the separate DisplayPort connector.

### Powering a downstream encoder through VGA pin 9

In the normal USB-powered configuration, the DP2VGA supplies 5 V on VGA pin 9. The njz3 AD723 VGA to S-Video / CVBS encoder can receive its power through this connection when its `JVGA_VCC` jumper is configured for VGA power. This combination has been demonstrated to operate from a single USB power supply.

```text
Batocera PC / GPU
        |
    DisplayPort
        |
    njz3 DP2VGA <--- 5 V USB-C supply
        |
    VGA (RGBHV + 5 V on pin 9)
        |
    njz3 AD723 encoder (JVGA_VCC enabled)
        |
    S-Video or Composite (CVBS)
        |
    Compatible CRT television
```

Use a VGA cable or adapter that actually carries pin 9. The DP2VGA must be in its normal USB-powered configuration, and the downstream encoder must be configured to receive rather than supply power.

> [!WARNING]
> Do not also connect the downstream encoder's USB power supply while its VGA power jumper is closed. Disconnect power before changing jumpers. The maximum permissible current on the DP2VGA's VGA pin 9 has not been established here. A USB supply's current rating does not by itself establish the DAC's safe output current. Confirm the power requirements of other downstream devices before relying on this feature.

See [VGA to S-Video and CVBS Encoder (njz3)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) for encoder configuration details.

## EDID Passthrough

The DP2VGA supports downstream EDID passthrough. A compatible monitor or an EDID-capable analog interface can supply display identification information through the DAC to the GPU.

This is especially useful with an EDID-capable VGA CRT or VideoAmp with optional EDID emulation. A CRT connected through SCART, Component, S-Video or Composite does not necessarily provide an EDID. Batocera CRT Script's EDID and monitor profile configuration remains relevant.

EDID passthrough is not a scan-rate protection feature and does not make incompatible modelines safe.

A compatible downstream EDID and a software-supplied EDID serve different purposes. Batocera can still use the CRT Script's configured EDID and monitor profile even when the downstream hardware provides its own display identification information. Do not assume that the presence of EDID passthrough removes the need for the CRT Script or Switchres.

If EDID is missing, check the downstream device and the VGA cable's DDC connections before investigating the DAC. An RGB SCART television itself normally does not supply an EDID; an intermediate device such as VideoAmp may supply one instead.

## Low Pixel Clocks and CRT Timings

The DP2VGA supports low pixel clock operation. Reported development test results include:

| Test | Observed result |
| --- | --- |
| Native 15 kHz signal | Successful conversion |
| Pixel clock | Operation demonstrated down to 4 MHz |
| Vertical frequency at 15 kHz | Operation demonstrated from 43 to 67 Hz |
| Interlaced video | Successful output |

These are observed test results, not guaranteed minimum or maximum specifications. The GPU, graphics driver, operating system, monitor profile and display also determine which modes can be used.

Low pixel clock support is useful when running native game resolutions rather than relying exclusively on super resolutions. The DAC does not remove minimum pixel clock restrictions imposed by the graphics hardware or driver.

> [!WARNING]
> Only use timings supported by the connected CRT. The DAC is not a downscaler and does not automatically restrict the output to 15 kHz.

### High Refresh Rates and Minimum Pixel Clock

Low-resolution 120 Hz modes can be useful for refresh-rate doubling on compatible higher-frequency CRTs. Initial testing found that some 120 Hz modes required attention to Switchres' `dotclock_min` setting, despite successful operation across a wide range of lower pixel clocks and refresh rates in other modes.

`dotclock_min` defines the minimum pixel clock used when generating a modeline. Where appropriate, Switchres can increase the horizontal pixel count to meet this constraint while preserving the target scan timing. This can help with low-resolution modes that cannot otherwise be generated reliably by the complete GPU and DAC combination.

No universal value has been established for this adapter. The appropriate setting depends on the GPU, driver, video mode and display. The 4 MHz test at 15 kHz does not establish a universal minimum for 120 Hz modes.

> [!WARNING]
> Only use 120 Hz modes on a CRT that explicitly supports the generated horizontal and vertical scan rates. Do not send a 120 Hz PC CRT mode to a fixed-frequency 15 kHz consumer television.

The maximum pixel clock, maximum horizontal scan frequency and full compatibility range for 25 kHz, 31 kHz and higher-frequency CRTs have not yet been established by the available tests.

## Resolution Switching

The DAC is suitable for native-resolution workflows that switch between progressive and interlaced modes. The time needed for a picture to become visible depends on the GPU and driver, DisplayPort link configuration, adapter firmware and CRT synchronization behaviour.

A fixed switching time is not specified. Experimental DAC firmware and Linux graphics-driver optimizations are separate topics and are not required to use the standard adapter.

### Testing Resolution Switching

For practical testing, PlayStation games such as *Castlevania: Symphony of the Night*, *Silent Hill* and *The Adventures of Lomax* are useful candidates. In particular, *The Adventures of Lomax* changes between progressive and interlaced modes during startup. The exact transitions can depend on the game version, emulator and configuration.

The Switchres grid tool can also be used outside RetroArch and GroovyMAME to separate the underlying video-mode change from emulator-specific rendering or reinitialization delays. Use the correct backend for the active session (X11 or KMS where supported).

Example resolution requests for a repeated switching test:

| Requested resolution | Requested refresh | Purpose |
| --- | ---: | --- |
| 320 × 240 | 60 Hz | Low-resolution progressive mode |
| 640 × 480 | 60 Hz | Higher vertical resolution; interlaced on an appropriate 15 kHz profile |
| 256 × 224 | 60 Hz | Lower native horizontal resolution |
| 854 × 480 | 60 Hz | Wider mode request; interlaced if required by the monitor profile |
| 384 × 216 | 60 Hz | Alternative progressive mode |
| 480 × 270 | 60 Hz | Alternative mode request; validate against the profile |

These are proposed test requests, not prevalidated modelines or a list of guaranteed modes. Switchres must generate a safe mode for the selected CRT profile. Confirm the actual scan frequencies and progressive/interlaced status; skip any request that cannot be generated safely. In particular, 480p is not a valid mode for a fixed-frequency 15 kHz display.

Start with a comfortable dwell time between mode changes, such as five seconds, so that the picture can stabilize. Compare like-for-like modes and note the time from the mode request to a stable visible picture. If investigating performance, keep the GPU, driver, display, downstream interface and measurement method unchanged.

A perceived improvement is not a measured DAC switching time. Do not infer internal conversion latency or a fixed switching delay from subjective observations or firmware timer values. The time until the CRT displays a stable image is also not the same as steady-state gaming latency.

## Connecting the DAC to Batocera

1. Configure Batocera CRT Script for the appropriate GPU, output and monitor profile.
2. Connect the GPU's DisplayPort output to `DP_IN` using a compatible DisplayPort cable.
3. Connect the DAC to a suitable 5 V USB power source in the normal power configuration.
4. Connect `VGA_OUT` to a compatible VGA CRT or appropriate downstream analog RGB interface, encoder or transcoder.
5. Verify the output timing and signal compatibility before connecting a fixed-frequency CRT.

```text
Batocera PC / GPU
        |
    DisplayPort
        |
    njz3 DP2VGA <--- 5 V USB-C power
        |
    Analog RGB (VGA)
        |
        +--> Compatible VGA CRT
        +--> VideoAmp or suitable VGA-to-SCART interface
        +--> RGB-to-YPbPr transcoder
        +--> njz3 VGA-to-S-Video / CVBS encoder
```

The branches represent alternative connections. Use a suitable powered VGA distribution amplifier if multiple outputs are required simultaneously.

VGA from the DAC does not carry audio. Connect audio separately from the PC.

### RGBHV and RGBS Compatibility

The DP2VGA provides analog RGBHV over VGA, with separate horizontal and vertical sync. It is not a dedicated hardware sync combiner or an RGB-to-Component, S-Video or Composite transcoder.

| Destination | Connection requirements |
| --- | --- |
| VGA CRT accepting RGBHV | Direct VGA connection with supported timings |
| Consumer RGB SCART CRT | Suitable VGA-to-SCART sync interface with correct sync levels and blanking voltage where required |
| PVM/BVM requiring RGBS | Suitable sync combining and level conditioning for the monitor |
| VideoAmp | Compatible VGA RGBHV input, configured for the intended downstream display |
| njz3 AD723 encoder | Direct RGBHV connection, with matching 15 kHz timings and PAL/NTSC selection |
| Component CRT | Suitable RGB-to-YPbPr transcoder |

Do not assume that setting a composite-sync capability in an EDID causes the GPU or DAC to output combined sync. Support depends on the complete hardware and driver path. Use a suitable external sync solution where RGBS is required.

See [Recommended Adapters, Sync Solutions & Transcoders](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Adapters,-Sync-Solutions-%26-Transcoders) for downstream hardware options.

## Firmware and Programming Interface

Unlike many sealed commercial adapters, this board provides a dedicated programming interface for the external SPI flash.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-Programming-Adapter-Connected.jpg" alt="Dedicated SPI programming adapter connected to the DP2VGA" width="650" />
  <br/><b>Dedicated SPI programming adapter connected to the DP2VGA</b>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-Programming-Adapter-Standalone.jpg" alt="SPI programmer adapter" width="420" />
  <br/><b>SPI programmer adapter</b>
</p>

The six-pin interface is marked `GND`, `CLK`, `SI`, `SO`, `CS` and `3V3` on the photographed board. A separate programmer adapter and compatible SPI flash programmer are required for hardware programming.

The USB-C power port is not a USB firmware update interface. Normal users do not need to reprogram the DAC. Firmware updates should only be attempted with revision-specific instructions and an approved firmware image from the developer. Disconnect normal power and other cables before programming unless the developer's procedure explicitly states otherwise.

### RTD2166 Firmware Architecture

The RTD2166 contains an embedded microcontroller. The RTD2166-CG variant used in this design relies on the external SPI flash for its firmware; the internal factory-programmable firmware memory of the parts used for this design is unprogrammed. This external storage and the dedicated PROG interface make firmware maintenance possible without replacing the entire DAC.

```text
RTD2166-CG
    |
    +-- SPI flash (firmware)
            |
            +-- Dedicated PROG interface
                    |
                    +-- Programming adapter / SPI programmer
```

### SPI Flash and Programmers

| Feature | Description |
| --- | --- |
| Flash manufacturer | Macronix |
| Flash model | MX25L512EOI (tested board; check the marking on your own revision) |
| Capacity | 512 Kbit (64 KiB) |
| Logic / supply voltage | 3.3 V |
| Interface | SPI |
| Programmer adapter | DIP-8 compatible connection |

| Programmer | Development experience |
| --- | --- |
| XGecu T48 | Used for firmware programming; lower-cost option compared with the T56 |
| XGecu T56 | Used for firmware programming |
| CH341A | Failed to communicate with the in-circuit flash in one tested configuration; compatibility is not established |
| XGecu T76 | Not validated for this board in the available tests |

The T48 is a practical candidate for future supported firmware updates. This does not mean that every hardware revision or programmer configuration has been validated. A programmer is not required for ordinary use.

The programming adapter must be oriented correctly, and its pinout and voltage must match the programmer. Check the exact flash identification and the developer's instructions before connecting anything. The flash uses 3.3 V logic, not 5 V. Do not assume that a programmer is safe merely because its software lists the flash family.

### In-Circuit Programming Limitations

During in-circuit programming, the programmer can also energize the RTD2166. The DAC can then interfere with SPI communication, producing unreliable readback data, communication errors or verification failures. Poor contact or incorrect adapter orientation can also cause read errors.

> [!IMPORTANT]
> A verification failure does not establish that a write succeeded or failed. A working picture after programming does not prove that the intended firmware image was written. Do not treat an unverified firmware dump as a recovery backup, and do not proceed with further experimental writes until a reliable verification and recovery method is available.

The prototype includes provisions for isolating flash communication lines, but revision-specific isolation and recovery instructions are not part of this general user guide. Do not remove components or attempt soldering based on instructions intended for a different PCB revision.

Approved firmware downloads, the exact programming procedure and a validated recovery method will be documented when available for public release.

## Enclosure and Production

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-Production-Batch.jpg" alt="Assembled production DP2VGA boards" width="650" />
  <br/><b>Assembled production DP2VGA boards</b>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-Enclosure-DP2VGA-Render.png" alt="DP2VGA enclosure design render" width="500" />
  <br/><b>DP2VGA enclosure design render</b>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-Enclosure-Open-Render.png" alt="Enclosure with top cover removed" width="500" />
  <br/><b>Enclosure with top cover removed</b>
</p>

A dedicated 3D-printable enclosure is designed to protect the board and connectors. The enclosure images are CAD renders. Choose DisplayPort and USB-C cables with plugs that fit side by side.

STL download links and revision-specific enclosure instructions will be added when the files are available for publication.

### Production and Quality Control

The DP2VGA is produced in small batches using professionally assembled PCBs. Each adapter is programmed and individually tested by the developer before distribution.

The dedicated programming interface also provides a means of future firmware maintenance. Individual testing is part of the production process; it does not establish a measured failure rate or a guarantee that every GPU, modeline or display combination will work.

## Troubleshooting

| Symptom | Things to check |
| --- | --- |
| No picture | USB power, DP cable, active output, VGA connection and compatible monitor timings |
| No EDID | Downstream device supports EDID, VGA cable includes DDC lines, correct OS display configuration |
| Low-resolution mode rejected | GPU/driver pixel clock limits, Switchres monitor profile and display timing |
| Interlaced mode unavailable | GPU/driver interlace support and compatible modeline |
| Slow mode switching | GPU/driver path, DAC firmware, CRT sync acquisition |
| No sound | Separate audio connection from PC |
| Downstream encoder does not power on | VGA pin 9 continuity, correct power configuration on both devices, suitable 5 V USB supply |
| 120 Hz mode fails | Check display scan limits, generated modeline, GPU/driver limits and Switchres `dotclock_min` |
| HPD LED goes out | Check USB power, DP connection and whether the source or DAC is resetting the link |
| HPD LED stays on but picture disappears | Check video mode, sync compatibility and display lock; HPD alone does not prove video is present |
| RGBS-only display does not synchronize | Use a suitable sync combiner and correct signal levels |
| SPI flash read or verification fails | Stop and check the approved programmer setup, orientation, 3.3 V levels and possible in-circuit interference; contact the developer |

## Availability and Ordering

The DP2VGA is produced in small batches by njz3.

**Price for EU customers:** €20

### How to Order

Contact njz3 directly through either of the following:

- **Discord:** `njz3` (Private Message)
- **Email:** `videoamp dot info at gmail.com`

Please contact njz3 to confirm current stock, shipping costs and ordering arrangements.

Pricing outside the EU may be higher due to international shipping, customs duties and import fees.

## Related Wiki Pages

- [Batocera CRT Script Wiki](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki)
- [Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-%28DAC%29)
- [VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- [VGA to S-Video and CVBS Encoder (njz3)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- [Recommended Adapters, Sync Solutions & Transcoders](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Adapters,-Sync-Solutions-%26-Transcoders)
- [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF)

Special thanks to njz3 for developing the DP2VGA.

**No CRT Left Behind.**
