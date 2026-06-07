⚠️ **(Work in progress)** 

# AMD dGPU & APU Interlace Support for CRT Output 

This page is a compatibility reference for AMD GPUs and APUs when using **interlaced video modes** with the Linux **`amdgpu`** driver, especially for Batocera CRT setups using SwitchRes, GroovyMAME, & RetroArch.

The main question this page answers is simple:

> **Can this AMD GPU/APU output interlaced CRT modes under Linux?**

---

## Status Legend

| Status | Meaning |
|---|---|
| ✅ Supported | Interlaced output is confirmed or expected from confirmed architecture-level support. |
| ⚠️ Needs verification | Reports are incomplete, mixed, or device-specific testing is still needed. |
| ❌ Unsupported via `amdgpu` | Interlaced output does not work correctly with `amdgpu`. |
| 🔁 Use `radeon` | Interlace may work only with the older legacy `radeon` driver. |

---

## Quick Compatibility Table

| GPU / APU Family | Architecture / Display Engine | Typical Products | Driver | Interlace Status | Notes |
|---|---|---|---|---|---|
| Older Radeon HD 5000/6000-era cards | TeraScale / legacy Radeon | HD 5450, HD 6450, etc. | `radeon` | ✅ Supported | Good for lightweight CRT use, but no Vulkan. |
| Southern Islands dGPU | GCN 1.x / DCE 6.x | HD 7750, R7 240, R9 280X | `amdgpu` | ✅ Supported | Good CRT choice if the card has suitable output. |
| Sea Islands dGPU | GCN 2.x / DCE 8.x | HD 7790, R7 260X, R9 290/390 | `amdgpu` | ❌ Unsupported | Use `radeon` instead for interlace. |
| Volcanic Islands dGPU | GCN 3.x / DCE 10/11 | R9 285, R9 380/380X, Fury | `amdgpu` | ✅ Supported | Tonga/Fiji based cards are confirmed. |
| Polaris dGPU | GCN 4.x / Arctic Islands | RX 460–590, WX 3100–7100 | `amdgpu` | ⚠️ Needs verification | 31 kHz is generally OK; 15 kHz reports are mixed. |
| Vega dGPU | GCN 5.x | Vega 56/64, Radeon VII | `amdgpu` | ✅ Supported | Confirmed for Vega 10/20. |
| RDNA 1 dGPU | Navi 1x / DCN 2.0 | RX 5300–5700 XT | `amdgpu` | ✅ Supported | Confirmed. |
| RDNA 2 dGPU | Navi 2x / DCN 3.x | RX 6400–6900 XT | `amdgpu` | ✅ Supported | Confirmed. |
| RDNA 3 dGPU | Navi 3x / DCN 3.2+ | RX 7600–7900 XTX | `amdgpu` | ✅ Supported | Confirmed. |
| RDNA 4 dGPU | Navi 4x / DCN 4.x-era | RX 9060/9070 series | `amdgpu` | ✅ Supported | Expected in Batocera v44 and newer. |
| Early unsupported APUs | TeraScale / early GCN | Llano, Trinity, Kabini, Kaveri | mixed | ❌ Unsupported via `amdgpu` | Several require `radeon` or fail interlace. |
| Modern Vega APUs | GCN 5.x Vega / DCN 1.x–2.1 | Raven Ridge, Picasso, Renoir, Cezanne | `amdgpu` | ✅ Supported | Confirmed families listed below. |
| Modern RDNA APUs | RDNA 2 / RDNA 3 / RDNA 3.5 | Van Gogh, Rembrandt, Phoenix, Strix Point | `amdgpu` | ✅ / ⚠️ Mixed by device | Steam Deck confirmed; some new handhelds still need testing. |

---

## Important Notes Before Buying

### Supported CRT output paths — do not use HDMI

For supported AMD dGPU/APU Batocera or GroovyArcade Linux setups using the AMD interlaced kernel patches, **HDMI is not a supported CRT output path**.

Use one of these paths instead:

```text
Native VGA output -> CRT / CRT interface
DVI-I analog output -> passive DVI-I to VGA adapter -> CRT / CRT interface
AMD DisplayPort output -> supported DisplayPort-to-VGA DAC -> CRT / CRT interface
USB-C DP Alt Mode output -> supported DisplayPort-to-VGA DAC -> CRT / CRT interface
```

For modern AMD dGPUs and APUs without native analog output, the recommended path is:

```text
AMD DisplayPort output -> supported DisplayPort-to-VGA DAC -> VideoAmp / VGA-to-SCART / transcoder -> CRT
```

Do **not** use these paths for the supported AMD Linux CRT workflow:

```text
HDMI -> VGA adapter -> CRT
HDMI -> converter/scaler -> CRT
DisplayPort -> HDMI -> VGA -> CRT
```

HDMI may appear to work in some isolated cases, but it is not considered a supported success path for this project. HDMI is poorly suited to proper low-resolution analog CRT output on PC because of pixel-clock and timing limitations. In practice, HDMI often pushes the setup toward super resolutions, doubled modes, or non-interlaced workarounds instead of clean native 15 kHz / 31 kHz modelines.

The recommended DAC page for this project is:

- [Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-(DAC))

The recommended AMD Linux output path is also documented here:

- [VideoAmp — Batocera / GroovyArcade AMD Linux Output Path](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID#batocera--groovyarcade-amd-linux-output-path)

### Super resolutions are not a universal workaround

If a GPU/APU or adapter path cannot output low native resolutions and interlaced resolutions correctly, super resolutions are **not** a full replacement for proper CRT mode switching.

Super resolutions can work well in software that knows how to use them correctly, especially:

- MAME / GroovyMAME
- RetroArch

But they do **not** automatically solve the full Linux frontend and application stack. Everything in between can still be wrong or awkward, including:

- EmulationStation
- standalone emulators
- native Linux games
- ports
- Wine / Proton games
- Flatpak applications
- general desktop/frontend layouts

You can sometimes force a frontend such as EmulationStation to fit using XRandR scaling, but that normally introduces bilinear filtering. That is not a clean or recommended replacement for a proper AMD Linux interlaced / low-resolution capable output path.

Because many AMD dGPUs and APUs are now supported by the AMD Linux interlaced kernel patches, it is usually better to choose a known-good AMD GPU/APU and a supported DisplayPort-to-VGA DAC instead of trying to work around an HDMI-limited output path.

### AMD Linux interlaced patches and CRT Emudriver

The AMD Linux interlaced kernel patch workflow can be understood as the modern open-source Linux evolution of the old Windows CRT Emudriver idea.

CRT Emudriver is no longer the main maintained path by Calamity. The current direction is Linux and open-source driver/kernel support: the kernel/driver side makes low-resolution, 15 kHz, and interlaced timings usable, while SwitchRes, GroovyMAME, RetroArch, and the frontend choose and apply the correct modes.

### Older `radeon` cards are still useful

Older cards such as the **Radeon HD 5450** and **HD 6450** are not the focus of this page because they use the older **`radeon`** driver instead of the modern **`amdgpu`** driver.

They can still be useful for CRT output:

- Interlaced video modes can work.
- 15 kHz CRT output can work.
- OpenGL-based emulators can work.

The main limitation is that these older cards do **not** support Vulkan, so they are not ideal for newer Vulkan-based emulators, DXVK, Proton, or modern Wine gaming.

---

# Discrete GPUs

## Confirmed Supported dGPUs via `amdgpu`

These are discrete AMD GPUs where interlaced output is considered supported with the Linux `amdgpu` driver.

### Southern Islands — GCN 1.x / DCE 6.x

| Products | Notes |
|---|---|
| Radeon HD 7730 / 7750 / 7770 | GCN 1.x |
| Radeon HD 7850 / 7870 | GCN 1.x |
| Radeon HD 7950 / 7970 / 7990 | GCN 1.x |
| Radeon R7 240 / 250 / 250X | Common low-cost CRT choices. |
| Radeon R7 265 | GCN 1.x |
| Radeon R7 340 / 350 / 350X | OEM variants. |
| Radeon R7 370 | Listed as supported in the current compatibility notes. |
| Radeon R7 430 / 435 / 450 | OEM variants. |
| Radeon R9 270 / 270X | GCN 1.x |
| Radeon R9 280 / 280X | GCN 1.x |
| Radeon R9 370 / 370X | Listed as supported in the current compatibility notes. |
| Radeon R5 240 / 430 / 435 | OEM variants. |
| Radeon 520 | Oland variant. |
| FirePro D300 / D500 / D700 | Workstation variants. |
| FirePro W600 / W5000 / W7000 / W8000 / W9000 | Workstation variants. |
| FirePro S4000X / S7000 / S9000 / S10000 | Server/workstation variants. |
| Embedded Radeon E8860 | Embedded variant. |

**Practical note:** avoid models with **DisplayPort-only output** unless you already have a tested DAC/conversion chain.

---

### Volcanic Islands — GCN 3.x / DCE 10/11

| Products | Notes |
|---|---|
| Radeon R9 285 | Tonga-based. |
| Radeon R9 380 / 380X | Tonga-based; known useful CRT choice. |
| Radeon R9 Fury / Fury X / Nano | Fiji-based. |
| Radeon Pro Duo 2016 | Fiji-based. |
| FirePro W7100 | Tonga-based workstation card. |
| FirePro S7150 / S7150 X2 | Server/workstation variants. |
| FirePro S7100X | Embedded/workstation variant. |
| Embedded Radeon E8950 | Embedded variant. |

GCN 3.x cards are supported, while **GCN 2.x Sea Islands cards are excluded** from `amdgpu` interlace support.

---

### Vega — GCN 5.x

| Products | Notes |
|---|---|
| Radeon RX Vega 56 / 64 | Vega 10. |
| Radeon VII | Vega 20. |
| Radeon Vega Frontier Edition | Workstation/prosumer variant. |
| Radeon Pro WX 8200 / WX 9100 | Workstation variants. |
| Radeon Pro V340 | Professional/server variant. |
| Radeon Vega Mobile GL / XT | Mobile Vega variants. |

Vega 10 and Vega 20 are considered confirmed for interlaced output.

---

### RDNA 1 — Navi 1x / DCN 2.0

| Products | Notes |
|---|---|
| Radeon RX 5300 / 5300 XT | Navi 1x. |
| Radeon RX 5500 / 5500 XT | Navi 1x. |
| Radeon RX 5600 XT | Navi 1x. |
| Radeon RX 5700 / 5700 XT | Navi 1x. |
| Radeon Pro V3400 | Professional variant. |
| Radeon Pro W5500 / W5700 | Workstation variants. |
| Apple Radeon Pro W5700X | Apple workstation variant. |

RDNA 1 dGPUs are considered confirmed for interlaced output.

---

### RDNA 2 — Navi 2x / DCN 3.x

| Products | Notes |
|---|---|
| Radeon RX 6400 / 6500 XT | Entry-level Navi 2x. |
| Radeon RX 6600 / 6600 XT / 6650 XT | Navi 2x. |
| Radeon RX 6700 XT / 6750 XT | Navi 2x. |
| Radeon RX 6800 / 6800 XT / 6900 XT | Navi 2x. |
| Radeon Pro W6400 / W6600 / W6800 | Workstation variants. |
| Radeon Pro V620 | Professional/server variant. |
| Apple Radeon Pro W6900X Duo | Apple workstation variant. |

RDNA 2 dGPUs are considered confirmed for interlaced output.

---

### RDNA 3 — Navi 3x / DCN 3.2+

| Products | Notes |
|---|---|
| Radeon RX 7600 | Navi 3x. |
| Radeon RX 7700 XT / 7800 XT | Navi 3x. |
| Radeon RX 7900 XT / 7900 XTX | Navi 3x. |
| Radeon Pro W7500 / W7600 / W7800 / W7900 | Workstation variants. |

RDNA 3 dGPUs are considered confirmed for interlaced output.

---

### RDNA 4 — Navi 4x / DCN 4.x-era

| Products | Notes |
|---|---|
| Radeon RX 9060 | RDNA 4. |
| Radeon RX 9060 XT | RDNA 4. |
| Radeon RX 9070 GRE | RDNA 4. |
| Radeon RX 9070 | RDNA 4. |
| Radeon RX 9070 XT | RDNA 4. |

RDNA 4 dGPUs are expected to support interlaced output via DisplayPort. Batocera support is expected from **v44** and newer.

---

## Unsupported dGPUs via `amdgpu`

### Sea Islands — GCN 2.x / DCE 8.x

Sea Islands GPUs are based on GCN 2.x and can often be loaded with `amdgpu`, but they are **not suitable for interlaced output using `amdgpu`**.

Interlaced modes are either not exposed or fail to activate correctly.

| GPU / Product | Codename | Display Engine | `amdgpu` Status | Interlace via `amdgpu` | Recommended Action |
|---|---|---|---|---|---|
| Radeon HD 7790 | Bonaire | DCE 8.0 | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon R7 260 / 260X | Bonaire | DCE 8.0 | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon R7 360 | Tobago / Bonaire Pro | DCE 8.x | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon R9 360 OEM | Bonaire-derived | DCE 8.x | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon HD 8770 OEM | Bonaire-derived | DCE 8.x | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon R9 290 / 290X / 295X2 | Hawaii | DCE 8.1 | Override / partial | ❌ Unsupported | Use `radeon`. |
| Radeon R9 390 / 390X | Hawaii | DCE 8.1 | Loadable | ❌ Unsupported | Use `radeon`. |
| FirePro W5100 | Bonaire | DCE 8.x | Partial | ❌ Unsupported | Use `radeon`. |
| FirePro W8100 / W9100 | Hawaii | DCE 8.x | Partial | ❌ Unsupported | Use `radeon`. |
| FirePro S9100 / S9150 / S9170 | Hawaii | DCE 8.x | Partial | ❌ Unsupported | Use `radeon`. |

Related page: [Sea Islands (GCN 2.x DCE 8.x): Interlace Unsupported on amdgpu — Use radeon](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Sea-Islands-(GCN-2.x---DCE-8.x):-Interlace-Unsupported-on-%60amdgpu%60-%E2%80%94-Use-%60radeon%60)

### Forcing the legacy `radeon` driver in Batocera

Batocera can force some AMD GPUs onto `amdgpu` during boot. For Sea Islands GPUs that need `radeon` for interlaced output, disable this behavior in `boot/batocera-boot.conf`:

```ini
## Use the amdgpu Mesa driver over the radeon driver if supported.
## Set to false to disable this if needed.
amdgpu=false
```

This sacrifices newer `amdgpu` features such as Vulkan, but it can restore interlaced CRT output on affected Sea Islands cards.

---

## Needs Verification / Questionable dGPUs

### Polaris — GCN 4.x / Arctic Islands

Polaris is not listed as fully unsupported, but reports for reliable **15 kHz** output are mixed. Because of that, Polaris should currently be treated as **needs verification** rather than confirmed-good or confirmed-bad.

| Products | Status | Notes |
|---|---|---|
| Radeon RX 460 / 470 / 480 | ⚠️ Needs verification | 31 kHz generally reported OK; 15 kHz needs more testing. |
| Radeon RX 550 / 560 / 570 / 580 / 590 | ⚠️ Needs verification | Mixed 15 kHz reports. |
| Radeon RX 540 / 540X / 550X | ⚠️ Needs verification | Mobile/OEM variants. |
| Radeon 520 / 530 / 535 | ⚠️ Needs verification | Only Polaris variants apply here. |
| Radeon Pro WX 3100 / 3200 / 4100 / 5100 / 7100 | ⚠️ Needs verification | Workstation Polaris variants. |
| Embedded Radeon E9170 / E9174 / E9260 / E9550 / E9560 | ⚠️ Needs verification | Embedded Polaris variants. |

**Current summary:**

- 31 kHz / 480p is generally reported as OK.
- 15 kHz / 240p and 480i reports are mixed.
- More testing is needed before marking Polaris fully supported or unsupported.

### How to help verify Polaris

When testing a Polaris card, please report:

```text
GPU model:
Batocera version:
Kernel version:
Mesa version:
CRT output path: Native VGA / DVI-I analog / DisplayPort-to-VGA DAC / USB-C DP Alt Mode to DisplayPort-to-VGA DAC
DAC / adapter model:
If HDMI was used: mark the result as unsupported output path and retest with native analog or DisplayPort
Cable path: VGA / SCART / Component / other
switchres.ini monitor profile:
Mode tested: 240p / 480i / 480p
Result:
```

Useful logs:

```bash
dmesg | grep -i amdgpu
xrandr --verbose
cat /var/log/Xorg.0.log
```

---

# APUs

## APU Compatibility Summary

| APU Family | GPU Architecture | Driver | Interlace Status | Notes |
|---|---|---|---|---|
| Llano | TeraScale 2 | `radeon` | ❌ Unsupported via `amdgpu` | Legacy APU family. |
| Trinity / Richland | VLIW4 / TeraScale 3 | `radeon` | ❌ Unsupported via `amdgpu` | Legacy APU family. |
| Kabini / Temash | Jaguar + GCN 1.0 | Override / mixed | ❌ Unsupported via `amdgpu` | Exclude for `amdgpu` interlace. |
| Kaveri / Godavari | GCN 1.1 | Override / mixed | ❌ Unsupported via `amdgpu` | Exclude for `amdgpu` interlace. |
| Mullins / Beema | GCN 1.1 | Override / mixed | ❌ Unsupported via `amdgpu` | Exclude for `amdgpu` interlace. |
| Carrizo-L | Puma+ + GCN 1.2 | `radeon` only | ❌ Unsupported via `amdgpu` | Exclude for `amdgpu` interlace. |
| Bristol Ridge | Excavator + GCN 1.2 | `amdgpu` | ⚠️ Unconfirmed | Needs testing. |
| Mendocino | Zen 2 + RDNA 2 | `amdgpu` | ⚠️ Unconfirmed | Needs testing. |
| Carrizo / Stoney / Wani | GCN 3.x / DCE 10/11.x | `amdgpu` | ✅ Supported | Confirmed family. |
| Raven Ridge / Picasso | Vega / DCN 1.0 | `amdgpu` | ✅ Supported | Confirmed family. |
| Renoir / Lucienne / Cezanne | Vega / DCN 2.1 | `amdgpu` | ✅ Supported | Confirmed family. |
| Van Gogh | RDNA 2 / DCN 3.x | `amdgpu` | ✅ Supported on Steam Deck | Other devices need verification. |
| Rembrandt | RDNA 2 / DCN 3.x | `amdgpu` | ⚠️ Expected / needs verification | Example: Ryzen Z2 Go handhelds. |
| Phoenix / Hawk Point | RDNA 3 / DCN 3.1.4 | `amdgpu` | ✅ Supported | Includes Ryzen Z1/Z1 Extreme class APUs. |
| Strix Point | RDNA 3.5 / DCN 3.2.x | `amdgpu` | ✅ Supported | Ryzen AI 300 / Z2 Extreme class APUs. |

---

## Unsupported APUs via `amdgpu`

These APUs are not recommended for `amdgpu` interlaced CRT output.

| APU Family | Approx. Era | GPU Gen | Status |
|---|---:|---|---|
| Llano | 2011 | TeraScale 2 | ❌ Exclude for `amdgpu` interlace. |
| Trinity / Richland | 2012–2013 | VLIW4 / TeraScale 3 | ❌ Exclude for `amdgpu` interlace. |
| Kabini / Temash | 2013 | Jaguar + GCN 1.0 | ❌ Exclude for `amdgpu` interlace. |
| Kaveri / Godavari | 2014–2015 | GCN 1.1 | ❌ Exclude for `amdgpu` interlace. |
| Mullins / Beema | 2014 | GCN 1.1 | ❌ Exclude for `amdgpu` interlace. |
| Carrizo-L | 2015 | GCN 1.2 | ❌ Exclude for `amdgpu` interlace. |

---

## APUs Needing More Testing

| APU Family | GPU Gen | Status | Notes |
|---|---|---|---|
| Bristol Ridge | GCN 1.2 | ⚠️ Unconfirmed | `amdgpu` can load, but interlace status is not well verified. |
| Mendocino | RDNA 2 | ⚠️ Unconfirmed | Needs more arcade/CRT-focused testing. |
| Rembrandt | RDNA 2 / DCN 3.x | ⚠️ Expected / needs verification | Example: Ryzen Z2 Go handhelds. |

---

## Confirmed Supported APUs via `amdgpu`

### Carrizo / Stoney / Wani — GCN 3.x / DCE 10/11.x

Excavator-based 6th/7th-gen mobile and desktop APUs.

| Type | Products |
|---|---|
| Desktop AM4 | A12-9800 / 9800E, A10-9700 / 9700E, A8-9600, A6-9500 / 9500E / 9550 |
| OEM Desktop | A6-9400 |
| Mobile FP4 | FX-9800P / FX-9830P, A12-9730P / A12-9700P, A10-9630P / 9600P, A9-9410 / A9-9430, A6-9210, E2-9000, A4-9120 / 9125 |
| PRO / OEM | PRO A10-9700B, PRO A12-9800B |

---

### Raven Ridge — Vega / DCN 1.0

First Zen APUs with Vega graphics.

| Type | Products |
|---|---|
| Desktop | Ryzen 5 2400G / 2400GE, Ryzen 3 2200G / 2200GE, Athlon 200GE / 220GE / 240GE |
| Mobile | Ryzen 3 2200U / 2300U, Ryzen 5 2500U / 2600U, Ryzen 7 2700U / 2800H |
| PRO Mobile | Ryzen PRO 2300U / 2500U / 2700U |
| Embedded | Ryzen Embedded V1202B / V1605B |

---

### Picasso — Vega / DCN 1.0

12 nm Zen+ refresh of Raven Ridge.

| Type | Products |
|---|---|
| Desktop | Ryzen 3 3200G / 3200GE, Ryzen 5 3400G / 3400GE, Athlon 3000G, Athlon Gold 3150G / 3150GE, Athlon Silver 3050GE |
| Mobile | Ryzen 3 3200U / 3300U, Ryzen 5 3500U / 3550H, Ryzen 7 3700U / 3750H, Athlon 300U |
| PRO Mobile | Ryzen PRO 3300U / 3500U / 3700U |

---

### Renoir — Vega / DCN 2.1 / Zen 2

Ryzen 4000G/U/H APUs.

| Type | Products |
|---|---|
| Desktop | Ryzen 3 4300G / 4300GE / PRO 4350G / 4350GE, Ryzen 5 4600G / 4600GE / PRO 4650G / 4650GE, Ryzen 7 4700G / 4700GE / PRO 4750G / 4750GE |
| Mobile | Ryzen 3 4300U, Ryzen 5 4500U / 4600U / 4600H / 4400H, Ryzen 7 4700U / 4800U / 4800H / 4800HS, Ryzen 9 4900H / 4900HS |

---

### Lucienne — Vega / DCN 2.1 / Zen 2 Refresh

Ryzen 5000U OEM refresh of Renoir.

| Products |
|---|
| Ryzen 3 5300U |
| Ryzen 5 5500U |
| Ryzen 7 5700U |
| Ryzen PRO 5340U / 5540U / 5740U |

---

### Cezanne — Vega / DCN 2.1 / Zen 3

Ryzen 5000G/U/H APUs with Zen 3 CPU cores.

| Type | Products |
|---|---|
| Desktop | Ryzen 3 5300G / 5300GE / PRO 5350G / 5350GE, Ryzen 5 5600G / 5600GE / PRO 5650G / 5650GE, Ryzen 7 5700G / 5700GE / PRO 5750G / 5750GE |
| Mobile | Ryzen 3 5400U, Ryzen 5 5600U / 5600H / 5625U, Ryzen 7 5800U / 5800H / 5825U, Ryzen 9 5900HX / 5980HX / 5980HS / 5980U |
| PRO Mobile | Ryzen PRO 5650U / 5850U |

---

### Van Gogh — RDNA 2 / DCN 3.x / Zen 2

Steam Deck architecture APUs.

| Device / APU | Status | Notes |
|---|---|---|
| Steam Deck LCD | ✅ Confirmed | Confirmed working with AMD interlaced patches. |
| Steam Deck OLED | ✅ Confirmed | Confirmed working with AMD interlaced patches. |
| ASUS ROG Xbox Ally — Ryzen Z2 A | ⚠️ Awaiting verification | Believed to be related to Van Gogh, but not confirmed for this workflow yet. |

---

### Rembrandt — RDNA 2 / DCN 3.x / Zen 3+

Rembrandt-related APUs are expected to support interlace through the AMD interlaced patchset, but more direct CRT-focused testing is still needed.

| Device / APU | Status | Notes |
|---|---|---|
| Lenovo Legion Go S — Ryzen Z2 Go | ⚠️ Awaiting verification | Rembrandt-related; expected, but not confirmed for this workflow yet. |

---

### Phoenix / Hawk Point — RDNA 3 / DCN 3.1.4 / Zen 4

Ryzen 7040 / 8040 Series APUs with RDNA 3 graphics, including Radeon 780M / 760M class GPUs.

| Products |
|---|
| Ryzen 5 7540U / 7640U |
| Ryzen 7 7840U / 7840HS / 7840H |
| Ryzen 9 7940HS / 7940H |
| Ryzen Z1 / Z1 Extreme |
| Ryzen 5 8540U |
| Ryzen 7 8640U |
| Ryzen 7 8845HS |
| Ryzen 9 8945HS |
| Ryzen PRO 7540U / 7640U / 7840U |
| Ryzen PRO 8640U / 8845HS |

Phoenix and Hawk Point APUs are considered interlace-capable via the `amdgpu` driver.

---

### Strix Point — RDNA 3.5 / DCN 3.2.x / Zen 5 + Zen 5c

Ryzen AI 300 Series APUs.

| Products |
|---|
| Ryzen AI 7 360 |
| Ryzen AI 9 365 |
| Ryzen AI 9 HX 370 |

Strix Point APUs are considered interlace-capable via the `amdgpu` driver.

---

## Handheld Devices

| Device | APU | Architecture | Status | Notes |
|---|---|---|---|---|
| Steam Deck LCD | Van Gogh | Zen 2 + RDNA 2 | ✅ Confirmed | Confirmed working with AMD interlaced patches. |
| Steam Deck OLED | Van Gogh | Zen 2 + RDNA 2 | ✅ Confirmed | Confirmed working with AMD interlaced patches. |
| ASUS ROG Ally | Ryzen Z1 / Z1 Extreme | Zen 4 + RDNA 3 | ✅ Supported by APU family | Phoenix-class APU. |
| ASUS ROG Ally X | Ryzen Z1 Extreme | Zen 4 + RDNA 3 | ✅ Supported by APU family | Phoenix-class APU. |
| Lenovo Legion Go | Ryzen Z1 Extreme | Zen 4 + RDNA 3 | ✅ Supported by APU family | Phoenix-class APU. |
| Lenovo Legion Go S | Ryzen Z1 Extreme | Zen 4 + RDNA 3 | ✅ Supported by APU family | Phoenix-class APU. |
| ASUS ROG Xbox Ally | Ryzen Z2 A | Zen 2 + RDNA 2 | ⚠️ Awaiting verification | Believed to be Van Gogh-related, but not confirmed. |
| Lenovo Legion Go S | Ryzen Z2 Go | Zen 3+ + RDNA 2 | ⚠️ Awaiting verification | Rembrandt-related; expected but not confirmed. |
| ASUS ROG Xbox Ally X | Ryzen AI Z2 Extreme | Zen 5 + RDNA 3.5 | ✅ Supported by APU family | Strix Point-class APU. |
| MSI Claw A8 | Ryzen Z2 Extreme | Zen 5 + RDNA 3.5 | ✅ Supported by APU family | Strix Point-class APU. |

---

# Testing and Reporting Results

When reporting a new success or failure, please include as much detail as possible:

```text
GPU/APU model:
Desktop / laptop / handheld:
Batocera version:
Kernel version:
Mesa version:
Driver in use: amdgpu / radeon
CRT output path: Native VGA / DVI-I analog / DisplayPort-to-VGA DAC / USB-C DP Alt Mode to DisplayPort-to-VGA DAC
DAC / adapter / transcoder:
If HDMI was used: mark the result as unsupported output path and retest with native analog or DisplayPort
CRT type: 15 kHz TV / PVM / arcade monitor / PC CRT / tri-sync
switchres.ini monitor profile:
Mode tested: 240p / 480i / 480p
Result:
```

Useful logs:

```bash
dmesg | grep -iE 'amdgpu|radeon|drm'
xrandr --verbose
cat /var/log/Xorg.0.log
```

---

# Notes

- Interlace support depends on the GPU architecture, display engine, driver, kernel/Mesa behavior, and output chain.
- A GPU with driver-level interlace support may still fail if the DAC, adapter, or display path rejects the timing.
- For modern AMD dGPUs and APUs, use native analog output where available or a supported DisplayPort-to-VGA DAC.
- HDMI is not a supported CRT output path for the Batocera / GroovyArcade AMD Linux interlaced workflow.
- Super resolutions are useful for GroovyMAME and RetroArch, but they are not a universal fix for EmulationStation, standalone emulators, ports, native Linux games, Wine, Proton, Flatpak apps, or general frontend scaling.
- Embedded, OEM, PRO, and workstation variants usually inherit behavior from the same underlying silicon, but they should still be tested when possible.
- The status labels on this page are practical CRT-use labels, not general Linux compatibility labels.

---

# Sources and References

- [GroovyArcade GPU Support Wiki](https://gitlab.com/groovyarcade/support/-/wikis/2-Pre-Requisites-and-Installation/2.1-Hardware-Suggestions-General#interlace-support-with-amdgpu-driver)
- [Gentoo Wiki — AMDGPU Feature Support](https://wiki.gentoo.org/wiki/AMDGPU#Feature_support)
- [Wikipedia — List of AMD graphics processing units](https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units#Desktop_GPUs)
- [AMD Official GPU Specifications](https://www.amd.com/en/products/specifications/graphics.html)
- [Batocera CRT Script Wiki — Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-(DAC))
- [Batocera CRT Script Wiki — VideoAmp AMD Linux Output Path](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID#batocera--groovyarcade-amd-linux-output-path)
