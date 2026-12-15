# STM32 Water Tank Control System

![Circuit Overview](images/circuit-overview.png)

## Overview

A university coursework project for controlling water level and temperature in a tank using an **STM32F103C8** microcontroller in **Embedded C (STM32 HAL)** and simulated in **Proteus 8**.

The microcontroller reads distance from an `HC-SR04` ultrasonic sensor and temperature from an `LM35` sensor, drives a pump and heater through an `L298` driver using PWM, displays readings and `RTC` time on an `LM041L` (20x4) LCD, and lets the user change the setpoint or clock via a 4x4 keypad (`MM74C922` encoder).

## Main Components & Pins

| Component | Purpose | STM32 Pin / Peripheral |
|---|---|---|
| `STM32F103C8` | Main microcontroller | `HSE` + `PLL`, `LSE` for `RTC` |
| `HC-SR04` | Water level measurement | `PA1` (Trigger), `PA0` (`TIM2_CH1` Echo) |
| `LM35` | Temperature sensing | `PA2` (`ADC1` Channel 2) |
| `L298` + DC Motor | Water pump (`OUT1`/`OUT2`) | `PB6` (`ENA` / `TIM4_CH1` PWM) |
| `L298` + `10k` Resistor (`R1`) | Heater load (`OUT3`/`OUT4`) | `PA6` (`ENB` / `TIM3_CH1` PWM) |
| `LM041L` (20x4 LCD) | Display values & menu | `PA3`, `PA4`, `PA5`, `PA7`, `PA8`, `PA9`, `PA10` |
| `MM74C922` + 4x4 Keypad | Menu & settings input | `PA11` (`EXTI15_10`), `PA12–PA15` |
| Virtual Terminal | Serial log (`115200` baud) | `PB10` (`USART3_TX`) |

## How to Run the Proteus Simulation

1. Open [simulation/proje.pdsprj](simulation/proje.pdsprj) in **Proteus 8 Professional**.
2. Double-click the `STM32F103C8` (`U1`) component and make sure its Program File points to [firmware/proje.hex](firmware/proje.hex).
3. Start the simulation.
   - The LCD shows current distance (`dist`), `set point` (default `50`), temperature (`temp`), and `RTC` time. If temperature drops below `40`, the LCD shows `TOO COLD`.
   - Press `on` on the keypad to open the menu, use `+` / `-` to choose **SetPoint** (`< 50`) or **Time**, and press `on` to confirm.

> **Note:** [firmware/main.c](firmware/main.c) contains the STM32 HAL application code (`main.h`, `LiquidCrystal.h`, and HAL library files are not included in this repo, so use `firmware/proje.hex` to run the simulation directly).

## Repository Structure

```text
STM32-Water-Tank-Control-System/
├── .gitignore
├── README.md
├── documentation/
│   ├── README.md
│   └── project-report-fa.pdf    # Persian project report
├── firmware/
│   ├── README.md
│   ├── main.c                   # STM32 HAL source code
│   └── proje.hex                # Compiled firmware for Proteus
├── images/
│   ├── README.md
│   ├── circuit-overview.png
│   └── proteus.png
├── simulation/
│   ├── README.md
│   └── proje.pdsprj             # Proteus 8 schematic & simulation
└── video/
    └── dig.wmv                  # Simulation demo video
```

## Author

**Arghavan Memari**
