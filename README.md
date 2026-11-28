# STM32F446 Bare-Metal Development Environment

<p align="center">
  A small, transparent starting point for building firmware on the STM32F446
  with C, GNU Arm tools, and direct peripheral-register access.
</p>

<p align="center">
  <img alt="Language: C" src="https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c">
  <img alt="Core: ARM Cortex-M4" src="https://img.shields.io/badge/core-ARM%20Cortex--M4-0091BD?style=for-the-badge&logo=arm">
  <img alt="Firmware: bare metal" src="https://img.shields.io/badge/firmware-bare--metal-1F6FEB?style=for-the-badge">
  <img alt="Build: Make" src="https://img.shields.io/badge/build-GNU%20Make-427819?style=for-the-badge">
</p>

## What this project is

This repository is a minimal, bare-metal firmware environment for the
**STM32F446** family. It brings together the Cortex-M startup sequence,
STM32F446 device definitions, system-clock setup, a linker script, and a
Makefile so you can build and flash firmware without an RTOS or the STM32 HAL.

The included demo configures **PA5** as an output and toggles it, which blinks
the user LED on a **NUCLEO-F446RE**. It is also a useful foundation for learning
how embedded startup, memory layout, clocks, and peripheral registers fit
together.

> **Board and clock assumption:** the example targets an STM32F446 and its
> `SystemInit()` configuration expects an **8 MHz HSE**. The PA5 LED mapping is
> specific to boards such as the NUCLEO-F446RE. Check your board schematic and
> clock source before using it on other hardware.

## At a glance

| Area | Included in this project |
| --- | --- |
| MCU | STM32F446, ARM Cortex-M4F |
| Firmware style | Bare-metal C; direct register access, no HAL or RTOS |
| System clock | 180 MHz configured from an 8 MHz HSE |
| Memory layout | 512 KiB Flash and 128 KiB SRAM regions in the linker script |
| Build outputs | `build/app.elf`, `build/app.hex`, `build/output.map` |
| Programming | OpenOCD with an ST-Link interface configuration |

## Project overview

The diagram below is a locally stored SVG, so it renders as a graphic in
Markdown viewers without relying on Mermaid support or external image hosts.

<p align="center">
  <img src="assets/project-overview.svg" alt="STM32F446 firmware architecture, clock tree, build and flash pipeline, and memory capacities" width="100%">
</p>

At reset, the vector table selects the initial stack and reset handler. The
startup code copies initialized data into SRAM, clears `.bss`, calls
`SystemInit()`, and then enters `main()`. The clock and memory values shown
above are configured in [`src/rcc.c`](src/rcc.c) and
[`linker_script.ld`](linker_script.ld).

## Repository layout

```text
.
├── inc/                      # Cortex-M4 and STM32F446 device headers
├── src/
│   ├── main.c                # PA5 LED blink example
│   └── rcc.c                 # System clock and FPU initialization
├── startup/
│   └── startup_stm32f446.s   # Vector table, reset handler, default handlers
├── linker_script.ld          # Flash/SRAM regions and section placement
├── Makefile                  # Build, inspect, flash, and clean targets
├── build/                    # Generated ELF, HEX, and map outputs
└── obj/                      # Generated object files
```

## Requirements

Install the following tools and make sure they are available on your `PATH`:

- GNU Arm Embedded Toolchain (`arm-none-eabi-gcc`, `arm-none-eabi-objcopy`,
  `arm-none-eabi-size`, and `arm-none-eabi-readelf`)
- GNU Make
- OpenOCD, if you want to program the board
- An ST-Link-compatible debug probe and a connected STM32F446 target

The flash rule uses OpenOCD's `interface/stlink.cfg` and
`target/stm32f4x.cfg` configurations, and invokes OpenOCD with `sudo`.

## Build and flash

Clone the repository and build the firmware:

```sh
git clone https://github.com/Lachaal99/Custom-development-environment-for-STM32F446.git
cd Custom-development-environment-for-STM32F446
make
```

The default `make` target builds `build/app.elf` and prints its size. To create
the Intel HEX image and program the connected board:

```sh
make build/app.hex
make flash
```

Useful Make targets:

| Command | Result |
| --- | --- |
| `make` | Compile and link `build/app.elf`; print image size |
| `make build/app.hex` | Convert the ELF image to Intel HEX |
| `make readelf` | Print ELF symbols and sections |
| `make flash` | Build the HEX image if needed, then program, verify, and reset the target with OpenOCD |
| `make clean` | Remove generated files from `build/` and `obj/` |

## Making it your own

1. Change the application in [`src/main.c`](src/main.c).
2. Add C source files under `src/`; the Makefile picks up `src/*.c`.
3. Update [`src/rcc.c`](src/rcc.c) if your board uses a different clock source
   or frequency. Keep clock-dependent timing values in sync with the actual
   clock configuration.
4. Adjust [`linker_script.ld`](linker_script.ld) if your MCU variant has a
   different memory size or layout.
5. Build with `make`, then flash with `make flash`.

The demo enables the SysTick counter but does not enable its interrupt; the LED
blink itself uses a simple software delay loop. Add an interrupt handler and
enable the interrupt explicitly if you want to use SysTick for periodic work.
