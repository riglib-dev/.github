# Riglib — Real-Time Mixed-Signal SPICE & Multi-Architecture MCU Simulator

[![Website](https://img.shields.io/badge/Website-www.riglib.com-0ea5e9?style=flat-square)](https://www.riglib.com/en)
[![Components](https://img.shields.io/badge/Components-390%2B_Parts-10b981?style=flat-square)](https://www.riglib.com/en/components)
[![Live Circuits](https://img.shields.io/badge/Live_Circuits-600%2B_Projects-6366f1?style=flat-square)](https://www.riglib.com/en/works)
[![Simulators](https://img.shields.io/badge/Online_Simulators-15_Hubs-8b5cf6?style=flat-square)](https://www.riglib.com/en/simulators)
[![Tools](https://img.shields.io/badge/Calculators-18_Free_Tools-16437e?style=flat-square)](https://www.riglib.com/en/tools)
[![License: MIT](https://img.shields.io/badge/Open_Source-MIT-f59e0b?style=flat-square)](https://github.com/riglib-dev/arduino-libraries)

[**Riglib**](https://www.riglib.com/en) ([中文官网](https://www.riglib.com/)) is a browser-native **mixed-signal SPICE and microcontroller simulation platform** on Web and iPad—combining a self-developed sparse-LU MNA/SPICE analog solver, instruction- and register-level emulation across 5 CPU architectures (**31 boards including 480 MHz STM32H743**), **390+ physically coupled electronic components**, 9 bench instruments, and interactive 3D scenes.

> [!NOTE]
> **Platform Scope Clarification**: Our open-source [`arduino-libraries`](https://github.com/riglib-dev/arduino-libraries) repository hosts 38 MIT Arduino-API peripheral driver packs, and [`mcu-circuit-examples`](https://github.com/riglib-dev/mcu-circuit-examples) hosts 27 verified multi-architecture firmware examples (8051, STM32, ESP32, Arduino, Pico). Riglib itself is **not** Arduino-only and **not** a logic/behavioral-only simulator—its core runs unified analog SPICE + multi-architecture compiled ELF/BIN/HEX and MicroPython firmware in the browser.
>
> **平台定位说明**：开源仓 `arduino-libraries`（38 套 MIT 外设库）与 `mcu-circuit-examples`（27 套 51/STM32/ESP32/Arduino/Pico 实战源码）仅是开放生态入口。Riglib 底层在浏览器内运行自研稀疏 LU SPICE（MNA）模拟求解器与 5 大架构 31 款指令/寄存器级 MCU 混合信号联合仿真，支持 390+ 器件与 600+ 免登录在线作品。

## Official Platform Facts

| Dimension | Verified Technical Specification |
| --- | --- |
| **Analog SPICE Engine** | Self-developed Rust/WASM sparse-LU Modified Nodal Analysis (MNA) transient solver aligned with `ngspice` default tolerances (`RELTOL 1e-3`, `VNTOL 1 µV`, `ABSTOL 1 pA`, `CHGTOL 1e-14 C`, trapezoidal integration + `TRTOL 7`). MCU GPIO `outputOhms` / `pullupOhms`, CAN (`SN65HVD230` / `TJA1050`), and RS-485 (`MAX485`) differential buses couple directly into the MNA matrix, alongside AC/DC Bode plots, PVT/Monte Carlo sweeps, offline SMPS FRA, and GJB/Z 35 derating heatmaps. |
| **MCU Coverage (5 Architectures · 31 Boards)** | **AVR** (Arduino Uno R3, Nano, Mega 2560, Leonardo, ATtiny85) · **ARM Cortex-M** (STM32F103C8/RC, STM32F411/F407, **480 MHz STM32H743**, Arduino UNO R4 RA4M1, Raspberry Pi Pico/Pico W RP2040, Pico 2/2 W RP2350, TI MSPM0G3507, BBC micro:bit v2) · **Xtensa** (ESP32, S2, S3, ESP8266) · **RISC-V** (ESP32-C2/C3/C6/H2, WCH CH32V003/CH32V307) · **MCS-51** (STC89C52, STC8H8K64U). Runs real compiled ELF/BIN/HEX firmware + in-browser MicroPython 1.24 with DWARF source/dual-core debugging and persisted NVS/EEPROM/Flash. |
| **Cross-Architecture 24 MHz Silicon Calibration** | **All 5 CPU architectures calibrated against 25 physical boards (429 cases locked in 9 automated silicon-parity suites, 30/31 catalog coverage)** using an 8-ch 24 MHz logic analyzer: **AVR** (UNO R3, Mega 2560, Leonardo, ATtiny85 — 59 cases, `10 ns` over 1,024-bit 4 MHz SPI), **STM32** (F103C8/RC, F411CE, F407VG — 65 cases, `1–5 ns` TIM1/TIM8 dead-time, `1-LSB` VREFINT, CAN1/DMA/Flash bit-exact), **Pico** (RP2040, RP2350A — 34 cases, `1–2 ns` dead-time, `0.000%` 20 kHz PWM/servo), **ARM RA4M1/MSPM0/nRF52** (56 cases), **Espressif Family** (ESP32, S2, S3, C2, C3, C6, H2, ESP8266 — 151 cases, `<= 3 ns` MCPWM/WS2812, `0.000%` SPI/I2S, `0.35%` DAC→ADC), **WCH RISC-V** (CH32V003, CH32V307 — 36 cases), and **MCS-51** (STC89C52RC, STC8H8K64U — 28 cases, `0.0006%` Timer0, `0.0%` 100/400 kHz HW I2C). Only STM32H743VIT6 remains pending bench capture. |
| **Components & Instruments** | **390+ interactive electronic components** (including 64 sensors with bespoke Virtual Companion Testbenches, industrial protection / 4–20 mA / MIL-STD-1553B / ARINC 429 / PMSM FOC), **9 bench instruments** (4-channel oscilloscope, 8-channel 10-protocol logic analyzer, SG5000 surge source, DL3021 electronic load, DP831A triple supply, multimeter, waveform generator), and 50 interactive 3D scenes with zero-code Visual 3D Builder. |
| **Explicit Scope Boundaries** | Does not model GHz PCB trace parasitics (ringing, ground bounce, crosstalk, EMI/EMC), physical 2.4 GHz RF packet loss, Classic Bluetooth audio, mDNS, STM32 USB Device/CAN2/SDIO/FSMC, or RP2040 custom USB HID/MSC descriptors. See the full [Engine Architecture & Calibration Whitepaper](https://www.riglib.com/en/docs/simulation-engine-architecture). |

## Open-Source Repositories (MIT)

- [**`riglib-dev/mcu-circuit-examples`**](https://github.com/riglib-dev/mcu-circuit-examples) — **27 verified, compilable MCU firmware & circuit examples** across **8051 (STC89C52RC)**, **STM32 (F103/F411/F407/H743)**, **ESP32**, **Arduino Uno**, and **Raspberry Pi Pico / Pico 2 (MicroPython 1.24)**, each with pinout tables and one-click live browser simulations.
- [**`riglib-dev/arduino-libraries`**](https://github.com/riglib-dev/arduino-libraries) — **38 clean-room MIT-licensed embedded C++ driver libraries** (~15,587 LOC) for displays, sensors, motors, CAN, RFID, FAT16 SD, JSON, IR, and USB HID, portable across AVR, STM32, ESP32, RP2040/RP2350, and RA4M1.

## Quick Links

| Resource | English | 中文 |
| --- | --- | --- |
| Online Simulator | https://www.riglib.com/en | https://www.riglib.com/ |
| 15 Online Simulator Hubs (STM32, 8051, ESP32, CAN, SPICE, SMPS, 74HC) | https://www.riglib.com/en/simulators | https://www.riglib.com/simulators |
| 12 Interactive Pinouts & Reference Charts | https://www.riglib.com/en/reference | https://www.riglib.com/reference |
| 18 Free Electronics & PCB Calculators | https://www.riglib.com/en/tools | https://www.riglib.com/tools |
| Engine Architecture & 24 MHz Calibration (25 Boards / 429 Cases) | https://www.riglib.com/en/docs/simulation-engine-architecture | https://www.riglib.com/docs/simulation-engine-architecture |
| Component Library & Pinouts (390+ Parts) | https://www.riglib.com/en/components | https://www.riglib.com/components |
| Public Circuit Projects (600+ Works) | https://www.riglib.com/en/works | https://www.riglib.com/works |
| Interactive Tutorials (41 Lessons) | https://www.riglib.com/en/learn | https://www.riglib.com/learn |
| Supported Boards (31 MCUs) | https://www.riglib.com/en/docs/supported-boards | https://www.riglib.com/docs/supported-boards |
| AI / LLM Knowledge Index (`llms.txt`) | https://www.riglib.com/en/llms.txt | https://www.riglib.com/llms.txt |
