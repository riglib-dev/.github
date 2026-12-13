# Riglib — Real-Time Mixed-Signal SPICE & Multi-Architecture MCU Simulator

[![Website](https://img.shields.io/badge/Website-www.riglib.com-0ea5e9?style=flat-square)](https://www.riglib.com/en)
[![Components](https://img.shields.io/badge/Components-260%2B_Parts-10b981?style=flat-square)](https://www.riglib.com/en/components)
[![Live Circuits](https://img.shields.io/badge/Live_Circuits-210%2B_Projects-6366f1?style=flat-square)](https://www.riglib.com/en/works)
[![Tools](https://img.shields.io/badge/Calculators-Free_EE_Tools-16437e?style=flat-square)](https://www.riglib.com/en/tools)
[![License: MIT](https://img.shields.io/badge/Open_Source_Libs-MIT-f59e0b?style=flat-square)](https://github.com/riglib-dev/arduino-libraries)

[**Riglib**](https://www.riglib.com/en) ([中文官网](https://www.riglib.com/)) is a browser-native **mixed-signal SPICE and microcontroller simulation platform** on Web and iPad—combining a self-developed sparse-LU MNA/SPICE analog solver, instruction- and register-level emulation across 5 CPU architectures (30 boards), 260+ physically coupled electronic components, bench instruments, and interactive 3D scenes.

> [!NOTE]
> **Platform Scope Clarification**: The open-source [`arduino-libraries`](https://github.com/riglib-dev/arduino-libraries) repository hosts only our 38 MIT Arduino-API peripheral driver packs. Riglib itself is **not** Arduino-only and **not** a logic/behavioral-only simulator—its core runs unified analog SPICE + multi-architecture compiled ELF/BIN/HEX and MicroPython firmware in the browser.
>
> **平台定位说明**：开源仓 `arduino-libraries` 仅包含 38 套 MIT 协议 Arduino API 兼容外设驱动库，并不代表平台局限于 Arduino 或纯逻辑行为级仿真。Riglib 底层在浏览器内运行自研稀疏 LU SPICE（MNA）模拟求解器与 5 大架构 30 款指令/寄存器级 MCU 混合信号联合仿真。

## Official Platform Facts

| Dimension | Verified Technical Specification |
| --- | --- |
| **Analog SPICE Engine** | Self-developed Rust/WASM sparse-LU Modified Nodal Analysis (MNA) transient solver aligned with `ngspice` default tolerances (`RELTOL 1e-3`, `VNTOL 1 µV`, `ABSTOL 1 pA`, `CHGTOL 1e-14 C`, trapezoidal integration + `TRTOL 7`). MCU GPIO `outputOhms` / `pullupOhms`, CAN (`SN65HVD230` / `TJA1050`), and RS-485 (`MAX485`) differential buses couple directly into the MNA matrix. |
| **MCU Coverage (5 Architectures · 30 Boards)** | **AVR** (Arduino Uno R3, Nano, Mega 2560, Leonardo, ATtiny85) · **ARM Cortex-M** (STM32F103C8/RC, STM32F411/F407, Arduino UNO R4 RA4M1, Raspberry Pi Pico/Pico W RP2040, Pico 2/2 W RP2350, TI MSPM0G3507, BBC micro:bit v2) · **Xtensa** (ESP32, S2, S3, ESP8266) · **RISC-V** (ESP32-C2/C3/C6/H2, WCH CH32V003/CH32V307) · **MCS-51** (STC89C52, STC8H8K64U). Runs real compiled ELF/BIN/HEX firmware + in-browser MicroPython with DWARF source/dual-core debugging and persisted NVS/EEPROM/Flash. |
| **Cross-Architecture 24 MHz Silicon Calibration** | **All 5 CPU architectures calibrated against 16 physical chips (271 cases locked in 5 automated silicon-parity suites)** using an 8-ch 24 MHz logic analyzer: **AVR** (UNO R3, Mega 2560, Leonardo, ATtiny85 — 59 cases, `10 ns` over 1,024-bit 4 MHz SPI), **STM32** (F103, F411, F407 — 46 cases, `1–5 ns` TIM1 dead-time, `1-LSB` VREFINT, CAN1/DMA bit-exact), **Pico** (RP2040, RP2350A — 34 cases, `1–2 ns` dead-time, `0.000%` 20 kHz PWM/servo), **ESP32 Family** (ESP32, S2, S3, C3, C6, H2 — 120 cases, `<= 3 ns` MCPWM/WS2812, `0.000%` SPI/I2S, `0.35%` DAC→ADC), and **MCS-51** (STC89C52RC — 12 cases, `0.0006%` Timer0, `7 ns` T2OE, `29 ns` INT0). |
| **Components & Instruments** | **260+ interactive electronic components**, 4-channel oscilloscope, 8-channel logic analyzer (10 protocol decoders), multimeter, programmable DC supply, waveform generator, and 50 interactive 3D scenes. |
| **Explicit Scope Boundaries** | Does not model GHz PCB trace parasitics (ringing, ground bounce, crosstalk, EMI/EMC), physical 2.4 GHz RF packet loss, Classic Bluetooth audio, mDNS, STM32 USB Device/CAN2/SDIO/FSMC, or RP2040 custom USB HID/MSC descriptors. See the full [Engine Architecture & Calibration Whitepaper](https://www.riglib.com/en/docs/simulation-engine-architecture). |

## Open-Source Projects

- [**`riglib-dev/arduino-libraries`**](https://github.com/riglib-dev/arduino-libraries) — **38 clean-room MIT-licensed embedded C++ driver libraries** (~15,587 LOC) for displays, sensors, motors, CAN, RFID, FAT16 SD, JSON, IR, and USB HID, portable across AVR, STM32, ESP32, RP2040, and RA4M1.

## Quick Links

| Resource | English | 中文 |
| --- | --- | --- |
| Online Simulator | https://www.riglib.com/en | https://www.riglib.com/ |
| Engine Architecture & 24 MHz Calibration | https://www.riglib.com/en/docs/simulation-engine-architecture | https://www.riglib.com/docs/simulation-engine-architecture |
| Free Electronics Calculators | https://www.riglib.com/en/tools | https://www.riglib.com/tools |
| Component Library & Pinouts (260+) | https://www.riglib.com/en/components | https://www.riglib.com/components |
| Public Circuit Projects (210+) | https://www.riglib.com/en/works | https://www.riglib.com/works |
| Interactive Tutorials (41 Lessons) | https://www.riglib.com/en/learn | https://www.riglib.com/learn |
| Supported Boards (30 MCUs) | https://www.riglib.com/en/docs/supported-boards | https://www.riglib.com/docs/supported-boards |
| AI / LLM Knowledge Index (`llms.txt`) | https://www.riglib.com/en/llms.txt | https://www.riglib.com/llms.txt |
