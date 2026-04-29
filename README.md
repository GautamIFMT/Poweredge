# ADC → PWM Vary — STM32C011F4Px Firmware

> **Analog-controlled PWM output with smooth ramping, over-speed safety, and watchdog protection — built for STM32C011 using STM32CubeIDE & HAL.**

---

## Table of Contents

- [Overview](#overview)
- [Hardware](#hardware)
- [Features](#features)
- [Pin Mapping](#pin-mapping)
- [Project Structure](#project-structure)
- [Peripheral Configuration](#peripheral-configuration)
  - [ADC1 — Analog Input](#adc1--analog-input)
  - [TIM1 — PWM Output](#tim1--pwm-output)
  - [IWDG — Independent Watchdog](#iwdg--independent-watchdog)
  - [System Clock](#system-clock)
- [Firmware Logic](#firmware-logic)
  - [Control Loop (main while)](#control-loop-main-while)
  - [Over-Speed Safety Lockout](#over-speed-safety-lockout)
  - [Soft-Ramp (Slew Rate Limiter)](#soft-ramp-slew-rate-limiter)
- [Memory Map](#memory-map)
- [Build & Flash](#build--flash)
- [License](#license)

---

## Overview

This firmware reads an **analog voltage** on `PA1` (ADC Channel 1), converts the 12-bit ADC result into a **PWM duty cycle** on `PA2` (TIM1 CH3), and applies it smoothly using a **slew-rate limiter**.

Two safety mechanisms protect the driven hardware:

| Mechanism | Description |
|---|---|
| **Over-Speed Lockout** | Cuts PWM to 0% if duty > 95% for more than **60 seconds** continuously |
| **IWDG Watchdog** | Resets the MCU if the main loop stalls for more than ~500 ms |

---

## Hardware

| Item | Detail |
|---|---|
| **MCU** | STM32C011F4Px (Cortex-M0+, 48 MHz) |
| **Package** | TSSOP-20 / SOIC-20 |
| **Flash** | 16 KB |
| **RAM** | 6 KB |
| **IDE** | STM32CubeIDE |
| **HAL Version** | STM32C0xx HAL |
| **Toolchain** | GCC ARM Embedded |

---

## Features

- ✅ **12-bit ADC** reading on `PA1` → 0–4095 range
- ✅ **PWM output** on `PA2` via TIM1 Channel 3
- ✅ **Smooth ramping** — duty cycle steps by ±2 per 1 ms tick (configurable `ramp_step`)
- ✅ **Over-speed safety** — auto-lockout if duty > 95% for > 60 seconds
- ✅ **Auto-reset on safe zone** — lockout clears when ADC drops below 2%
- ✅ **IWDG watchdog** — MCU resets if firmware hangs
- ✅ **ADC self-calibration** on startup for accuracy

---

## Pin Mapping

| GPIO Pin | Peripheral | Direction | Function |
|---|---|---|---|
| `PA1` | ADC1 IN1 | Input (Analog) | Potentiometer / Voltage reference |
| `PA2` | TIM1 CH3 | Output (AF5) | PWM signal to motor driver / load |

> **Note:** PA1 must be driven by a source in the range **0 V – 3.3 V**. Do NOT exceed VDD.

---

## Project Structure

```
ADC - PWM VARY/
├── Core/
│   ├── Inc/
│   │   ├── main.h                  # Application-level defines & prototypes
│   │   ├── stm32c0xx_hal_conf.h    # HAL module enable/disable switches
│   │   └── stm32c0xx_it.h          # IRQ handler declarations
│   ├── Src/
│   │   ├── main.c                  # ★ Application entry — control loop lives here
│   │   ├── stm32c0xx_hal_msp.c     # Low-level peripheral GPIO/clock init (MSP)
│   │   ├── stm32c0xx_it.c          # Interrupt service routines
│   │   ├── system_stm32c0xx.c      # SystemInit, SystemCoreClock
│   │   ├── syscalls.c              # Newlib syscall stubs
│   │   └── sysmem.c                # Heap management (_sbrk)
│   └── Startup/
│       └── startup_stm32c011f4px.s # Vector table & Reset_Handler (ASM)
├── Drivers/
│   ├── CMSIS/                      # ARM CMSIS core headers + STM32C0xx device headers
│   └── STM32C0xx_HAL_Driver/       # ST HAL source & headers
├── STM32C011F4PX_FLASH.ld          # Linker script — Flash/RAM memory regions
├── test_1.ioc                      # STM32CubeMX project file
├── .cproject / .project            # STM32CubeIDE Eclipse project files
└── README.md                       # This file
```

---

## Peripheral Configuration

### ADC1 — Analog Input

| Parameter | Value |
|---|---|
| Channel | `ADC_CHANNEL_1` (PA1) |
| Resolution | 12-bit |
| Clock | PCLK / 2 (sync) |
| Trigger | Software start |
| Conversion mode | Single (polling) |
| Data alignment | Right |
| Oversampling | Disabled |
| Self-calibration | Yes — called at startup via `HAL_ADCEx_Calibration_Start()` |

### TIM1 — PWM Output

| Parameter | Value |
|---|---|
| Channel | CH3 (PA2, AF5) |
| Prescaler | 0 (no division) |
| Auto-Reload (Period) | **3691** → ~13 kHz PWM @ 48 MHz |
| Counter mode | Up |
| PWM Mode | PWM Mode 1 |
| Initial Pulse | 0 (0% duty at boot) |
| Break / Dead-Time | Disabled |

> **PWM Frequency Calculation:**  
> `f_PWM = SYSCLK / (PSC + 1) / (ARR + 1) = 48,000,000 / 1 / 3692 ≈ 13.0 kHz`

### IWDG — Independent Watchdog

| Parameter | Value |
|---|---|
| Clock source | LSI (~32 kHz) |
| Prescaler | 4 |
| Reload value | 4095 |
| Timeout | `(4096 / (32000 / 4)) ≈ 512 ms` |

The watchdog is refreshed at the **top of every main loop iteration** with `HAL_IWDG_Refresh()`. If the loop stalls (e.g., due to a peripheral hang), the MCU will reset automatically within ~512 ms.

### System Clock

| Parameter | Value |
|---|---|
| Source | HSI (High-Speed Internal RC) |
| HSI Frequency | 48 MHz (no division) |
| SYSCLK | 48 MHz |
| AHB / APB1 | 48 MHz (no division) |
| Flash Latency | 1 wait state |
| LSI | Enabled (for IWDG) |

---

## Firmware Logic

### Control Loop (main while)

The infinite loop runs every **~1 ms** (`HAL_Delay(1)`) and executes the following steps in order:

```
1. Refresh IWDG watchdog
2. Start ADC conversion → poll → read 12-bit result (0–4095)
3. Convert ADC result to duty percentage:
       duty_percent = (AD_RES * 100) / 4095
4. Check Over-Speed Safety Timer
5. Calculate target CCR:
       target_ccr = (TIM1.Period * duty_percent) / 100
6. Apply Slew-Rate Limiter (ramp up/down by ramp_step = 2 per tick)
7. Write current_ccr → TIM1->CCR3
```

### Over-Speed Safety Lockout

```c
if (duty_percent > 95) {
    if (speed_limit_timer == 0)
        speed_limit_timer = HAL_GetTick();          // Start timer
    else if (HAL_GetTick() - speed_limit_timer > 60000)
        safety_lockout = 1;                          // Lock out after 60 s
} else {
    speed_limit_timer = 0;                           // Reset timer below threshold
}

// While locked out → force target to 0
if (safety_lockout) {
    target_ccr = 0;
    if (duty_percent < 2) {                          // Clear lockout when user dials back
        safety_lockout = 0;
        speed_limit_timer = 0;
    }
}
```

**Purpose:** Prevents sustained full-speed operation that could overheat a motor or damage a load.  
**Reset condition:** The user must reduce the analog input below ~2% duty before the lockout clears.

### Soft-Ramp (Slew Rate Limiter)

```c
// ramp_step = 2 (configurable)
if (current_ccr < target_ccr)
    current_ccr = MIN(current_ccr + ramp_step, target_ccr);
else if (current_ccr > target_ccr)
    current_ccr = MAX(current_ccr - ramp_step, target_ccr);
```

With `ramp_step = 2` and a 1 ms loop period, the CCR changes by at most **2 counts per ms**.  
For a full 0→100% ramp (0→3691 CCR), the transition takes approximately **~1.85 seconds**.

| `ramp_step` | 0→100% Ramp Time |
|---|---|
| 1 | ~3.7 s |
| **2 (default)** | **~1.85 s** |
| 5 | ~0.74 s |
| 10 | ~0.37 s |

---

## Memory Map

| Region | Start Address | Size |
|---|---|---|
| Flash | `0x0800 0000` | 16 KB |
| RAM | `0x2000 0000` | 6 KB |
| Heap (min) | auto | 512 B |
| Stack (min) | auto | 1024 B |

---

## Build & Flash

### Prerequisites

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) v1.14 or later
- ST-LINK/V2 debugger or compatible probe

### Steps

1. **Open project** — File → Open Projects from File System → select the `ADC - PWM VARY` folder.
2. **Build** — `Ctrl+B` or **Project → Build All** (Debug configuration).
3. **Flash & Debug** — `F11` or **Run → Debug** using the provided `test_1.launch` configuration.
4. **Release build** — Switch to *Release* configuration for an optimized binary with no debug symbols.

### Output binary

```
Debug/ADC - PWM VARY.elf   ← ELF with debug symbols
Debug/ADC - PWM VARY.bin   ← Raw binary for direct flash programming
Debug/ADC - PWM VARY.hex   ← Intel HEX format
```

---

## Customization

| Parameter | Location | Description |
|---|---|---|
| `ramp_step` | `main.c` line 52 | Slew-rate speed (counts/ms) |
| Over-speed threshold | `main.c` line 128 | Currently `> 95%` duty |
| Over-speed timeout | `main.c` line 133 | Currently `60000 ms` (60 s) |
| Lockout clear threshold | `main.c` line 147 | Currently `< 2%` duty |
| IWDG timeout | `MX_IWDG_Init()` | Prescaler × Reload / LSI |
| PWM frequency | `MX_TIM1_Init()` | Adjust `Period` (ARR) |

---

## License

This project uses the **STM32 HAL** library, which is licensed under the **BSD 3-Clause License** by STMicroelectronics.  
User application code is provided **AS-IS** with no warranty.

See the license header in each source file or refer to the [ST License Agreement](https://www.st.com/content/st_com/en/about/st_approach_to_sustainability/sustainability-priorities/sustainable-technology/sustainability-priorities-ecodesign/software-license-agreement.html) for details.

---

*Generated for project `test_1` — STM32C011F4Px @ 48 MHz | STM32CubeIDE | HAL*
