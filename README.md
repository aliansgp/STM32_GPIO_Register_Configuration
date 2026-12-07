# Bare-Metal GPIO Register Configuration (STM32F407VG)

[![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-03234B.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html)
[![Style](https://img.shields.io/badge/Bare--Metal-CMSIS%20Registers-green.svg)](#)
[![Language](https://img.shields.io/badge/Language-C%20%7C%20CMake-555555.svg)](#)

Direct **register-level GPIO configuration** on the **STM32F407VG** (manipulating `MODER`, `OTYPER`, `OSPEEDR`, `PUPDR`, and `ODR`/`BSRR` registers directly without HAL GPIO wrappers).

## Features

- Direct CMSIS register manipulation for low-overhead digital I/O
- Supports both **STM32CubeIDE** (`AZ1.ioc`) and **CMake** (`CMakeLists.txt`, `CMakePresets.json`) builds

## Repository Structure

```text
├── Core/             # main.c and peripheral initialization
├── Drivers/          # CMSIS & STM32F4xx headers
├── CMakeLists.txt    # CMake build configuration
└── AZ1.ioc           # STM32CubeMX project file
```

## Build & Flash

Build with **STM32CubeIDE** or `cmake --preset Debug` and flash via **ST-LINK**.

---

## Author

**Seyed Ali Abdollahian** — B.Sc. Electrical Engineering (Control), Amirkabir University of Technology (Tehran Polytechnic)  
GitHub: [@aliansgp](https://github.com/aliansgp) · Email: `aliansgp@gmail.com`
