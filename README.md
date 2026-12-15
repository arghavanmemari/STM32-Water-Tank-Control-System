# STM32-Based Water Tank Control System

<p align="center">
  <img src="images/circuit-overview.png" alt="Circuit Overview" width="800">
</p>

## Overview

This project implements a microcontroller-based water tank control system using the **STM32F103C8** (`STM32` HAL in Embedded C) and validated in **Proteus 8 Professional** simulation.

The system monitors water level and water temperature, adjusts pump and heater power via PWM through an `L298` dual H-bridge driver, displays live telemetry and time on a `20x4` character LCD (`LM041L`), supports user configuration through an encoded `4x4` keypad (`MM74C922`), and logs configuration updates over `USART3`.

---

## System Objectives

- Measure water tank distance/level using an `HC-SR04` ultrasonic sensor
- Monitor water temperature using an `LM35` analog sensor via `ADC1`
- Regulate water pump speed using `TIM4` PWM through an `L298` driver (`ENA`)
- Regulate heater power using `TIM3` PWM through an `L298` driver (`ENB`)
- Display distance, setpoint, temperature, and `RTC` time on an `LM041L` LCD
- Provide an interactive keypad menu (`MM74C922`) to update the level setpoint and `RTC` time
- Transmit configuration confirmation messages via `USART3` (`115200` baud)

---

## System Architecture

<p align="center">
  <img src="images/proteus.png" alt="Proteus Simulation Overview" width="900">
</p>

```text
                Sensors
        +---------------------+
        |                     |
     HC-SR04                LM35
  (Water Level)         (Temperature)
        |                     |
        +----------+----------+
                   |
                   v
              STM32F103C8
          Embedded Controller
                   |
        +----------+----------+
        |                     |
        v                     v
   Pump Control         Heater Control
 (L298 ENA / TIM4)    (L298 ENB / TIM3)
                   |
                   v
    LM041L LCD + MM74C922 Keypad + USART3
```

---

## Hardware Components & Pin Mapping

| Component | Function | STM32 Connection / Peripheral |
|---|---|---|
| `STM32F103C8` | Main microcontroller | `HSE` + `PLL (x2)`, `LSE` for `RTC` |
| `HC-SR04` | Ultrasonic level sensor | `PA1` (Trigger), `PA0` (`TIM2_CH1` Echo Input Capture) |
| `LM35` | Analog temperature sensor | `PA2` (`ADC1` Channel 2) |
| `L298` + DC Motor | Water pump driver (`OUT1`/`OUT2`) | `PB6` (`ENA` / `TIM4_CH1` PWM) |
| `L298` + `10k` Load (`R1`) | Heater PWM stage (`OUT3`/`OUT4`) | `PA6` (`ENB` / `TIM3_CH1` PWM) |
| `LM041L` (20x4 LCD) | System telemetry & menu UI | `PA3`, `PA4`, `PA5`, `PA7`, `PA8`, `PA9`, `PA10` |
| `MM74C922` + 4x4 Keypad | User input & menu navigation | `PA11` (`EXTI15_10` Data Available), `PA12–PA15` (4-bit key code) |
| Virtual Terminal | Serial monitoring | `PB10` (`USART3_TX`, `115200` baud, 8N1) |

---

## Functional Description

### Water Level Measurement & Pump Control

- `HCSR04_Read()` triggers the ultrasonic sensor on `PA1`, and `HAL_TIM_IC_CaptureCallback()` measures the echo pulse width on `TIM2_CH1` (`PA0`) to compute `Distance` in cm (displayed up to `50 cm`).
- `TIM4_CH1` (`PB6`, PWM period `159`) drives `L298` `ENA` to regulate the pump motor based on `Distance` relative to `setpoint` (default `50`, configurable `< 50` via keypad).

### Temperature Monitoring & Heater Control

- `ADC1` (`PA2`) samples the `LM35` output (`adc = raw * 0.0806`).
- If temperature drops below `40`, the LCD displays a `"TOO COLD"` warning loop until temperature rises to `40` or above.
- `TIM3_CH1` (`PA6`, PWM period `159`) drives `L298` `ENB` to modulate heater PWM duty cycle according to the measured temperature.

### Keypad Menu, RTC & UART Logging

- Pressing `on` enters the configuration menu to adjust:
  1. **SetPoint** (`< 50`)
  2. **Time** (`Hour`, `Min`, `Sec` on the internal `RTC`)
- Use `+` / `-` to navigate options and `on` to confirm. Successful updates are sent over `USART3` at `115200` baud.

---

## Firmware & Simulation

### Firmware

The firmware in [firmware/main.c](firmware/main.c) is written in **Embedded C** using the **STM32 HAL** library (`GPIO`, `ADC1`, `TIM2`, `TIM3`, `TIM4`, `USART3`, `RTC`).

> **Note:** `firmware/main.c` contains the application source exported from STM32CubeMX/STM32CubeIDE and references `main.h`, `LiquidCrystal.h`, and the STM32F1xx HAL drivers. To run the simulation directly without rebuilding from a full CubeIDE project, use the precompiled binary at [firmware/proje.hex](firmware/proje.hex).

### Simulation

The complete circuit schematic and simulation setup are stored in [simulation/proje.pdsprj](simulation/proje.pdsprj) (Proteus 8 Professional). Open the `.pdsprj` file in Proteus and ensure the `STM32F103C8` component points to `firmware/proje.hex` to run the simulation.

---

## Repository Structure

```text
STM32-Water-Tank-Control-System/
├── .gitignore
├── README.md
├── documentation/
│   ├── README.md
│   └── project-report-fa.pdf
├── firmware/
│   ├── README.md
│   ├── main.c
│   └── proje.hex
├── images/
│   ├── README.md
│   ├── circuit-overview.png
│   └── proteus.png
├── simulation/
│   ├── README.md
│   └── proje.pdsprj
└── video/
    └── dig.wmv
```

---

## Documentation & Demonstration

- **Project Report (Persian):** [documentation/project-report-fa.pdf](documentation/project-report-fa.pdf)
- **Simulation Demo Video:** [video/dig.wmv](video/dig.wmv)

---

## Possible Extensions

- Implementation on physical STM32 hardware with real pump and heater stages
- Wireless monitoring and control via `ESP32` / Wi-Fi
- Closed-loop PID control for water level and temperature
- Data logging and web-based dashboard

---

## Author

**Arghavan Memari**  
Embedded Systems | Microcontrollers | IoT Applications
