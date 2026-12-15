# STM32 Water Tank Control System

![Circuit Overview](images/circuit-overview.png)

## Overview

A microprocessors coursework project for monitoring and controlling water tank level and temperature on an **STM32F103C8** microcontroller using **Embedded C (STM32 HAL)**, simulated in **Proteus 8**.

The firmware measures tank distance with an `HC-SR04` ultrasonic sensor and temperature with an `LM35` analog sensor, drives a pump motor and heater load via PWM through an `L298` dual H-bridge, shows live readings and `RTC` clock time on a `20x4` character LCD (`LM041L`), and reads user menu inputs from a 4x4 keypad encoded by an `MM74C922`.

## Components & STM32 Pinout

| Component | Role | STM32 Pin / Peripheral |
|---|---|---|
| `STM32F103C8` | Main MCU | `HSE` + `PLL`, `LSE` for `RTC` |
| `HC-SR04` | Ultrasonic level/distance sensor | `PA1` (Trigger), `PA0` (`TIM2_CH1` input capture Echo) |
| `LM35` | Analog temperature sensor | `PA2` (`ADC1` Channel 2) |
| `L298` + DC Motor | Water pump drive (`OUT1`/`OUT2`) | `PB6` (`ENA` / `TIM4_CH1` PWM) |
| `L298` + `10 kΩ` Load (`R1`) | Simulated heater load (`OUT3`/`OUT4`) | `PA6` (`ENB` / `TIM3_CH1` PWM) |
| `LM041L` (`20x4` LCD) | Live readings & settings menu | `PA3`, `PA4`, `PA5`, `PA7`, `PA8`, `PA9`, `PA10` |
| `MM74C922` + 4x4 Keypad | Menu navigation & numeric entry | `PA11` (`EXTI15_10` data-available IRQ), `PA12–PA15` |
| Virtual Terminal | UART status messages (`115200` baud) | `PB10` (`USART3_TX`) |

## Running the Proteus Simulation

1. Open [`simulation/proje.pdsprj`](simulation/proje.pdsprj) in **Proteus 8 Professional**.
2. Double-click `U1` (`STM32F103C8`) and confirm its **Program File** points to [`firmware/proje.hex`](firmware/proje.hex).
3. Press **Play**:
   - The LCD displays measured distance (`dist`), `set point` (default `50`), temperature (`temp`), and `RTC` time (`HH:MM:SS`), plus a `TOO COLD` warning below `40 °C`.
   - Press `on` on the keypad to open the settings menu, use `+` / `-` to select **1-SetPoint** (`< 50`) or **2-Time** (`Hour` / `Min` / `Sec`), and press `on` to confirm.
4. Recorded simulation video: [`video/dig.wmv`](video/dig.wmv) · Report (Persian): [`documentation/project-report-fa.pdf`](documentation/project-report-fa.pdf)

> [!NOTE]
> [`firmware/main.c`](firmware/main.c) contains the STM32CubeMX / HAL application code. The generated CubeMX driver tree and `LiquidCrystal.h` header are not bundled in this repository, so use [`firmware/proje.hex`](firmware/proje.hex) directly in Proteus.

![Proteus Simulation Running](images/proteus.png)

## Repository Structure

```text
STM32-Water-Tank-Control-System/
├── .gitignore
├── README.md
├── documentation/
│   └── project-report-fa.pdf    # Coursework report (Persian)
├── firmware/
│   ├── main.c                   # STM32 HAL application source
│   └── proje.hex                # Precompiled hex for Proteus
├── images/
│   ├── circuit-overview.png
│   └── proteus.png
├── simulation/
│   └── proje.pdsprj             # Proteus 8 simulation project
└── video/
    └── dig.wmv                  # Recorded simulation walkthrough
```

## Author

**Arghavan Memari**
