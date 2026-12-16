# ASM330LHB 6-Axis IMU Orientation Logger (STM32F103 & MQTT)

Embedded C firmware for the **STM32F103 (Blue Pill)** using the **STM32Cube HAL** framework to interface with the **ASM330LHB** 6-axis IMU over I2C, compute real-time **Pitch** and **Roll** angles in degrees, and stream JSON telemetry to an MQTT broker (**MQTTX**) every 500 ms via an ESP8266/ESP32 AT Wi-Fi module.

---

## Key Features
* **IMU Configuration:** Initializes the ASM330LHB over I2C (`0x6A`), verifies `WHO_AM_I` (`0x6B`), enables Block Data Update (`BDU`) and register auto-increment (`IF_INC`), and configures both the accelerometer ($\pm 2g$) and gyroscope ($\pm 250\text{ dps}$) at a **104 Hz** Output Data Rate (ODR).
* **Orientation Math:** Reads raw 16-bit accelerometer axes ($A_x, A_y, A_z$) and computes Pitch and Roll in degrees using `<math.h>`.
* **IoT Telemetry:** Formats sensor readings as JSON and publishes directly to an MQTT broker every **500 ms** over UART (`USART2`) using ESP AT commands, with local debug output echoed on `USART1`.
* **Modular Driver Architecture:** Hardware-agnostic sensor (`asm330lhb.h/.c`) and MQTT AT (`mqtt_at.h/.c`) drivers designed to compile seamlessly in both **VS Code (PlatformIO)** and **STM32CubeIDE**.

---

## Hardware Wiring

### 1. ASM330LHB IMU $\leftrightarrow$ STM32F103 (I2C1)
| ASM330LHB Pin | STM32F103 Pin | Notes |
| :--- | :--- | :--- |
| `VCC` | `3.3V` | 3.3V logic power |
| `GND` | `GND` | Common ground |
| `SCL` | `PB6` | I2C1 Clock (100 kHz) |
| `SDA` | `PB7` | I2C1 Data |
| `CS` | `3.3V` | Tied HIGH to select I2C mode |
| `SA0` (`SDO`) | `GND` | Tied LOW for 7-bit I2C address `0x6A` |

### 2. ESP8266 / ESP32 (AT Firmware) $\leftrightarrow$ STM32F103 (USART2)
| ESP Pin | STM32F103 Pin | Notes |
| :--- | :--- | :--- |
| `RX` | `PA2` (`USART2_TX`) | 115200 baud |
| `TX` | `PA3` (`USART2_RX`) | 115200 baud |
| `GND` | `GND` | Common ground |
| `3.3V` | External `3.3V` | Dedicated $\ge 500\text{ mA}$ supply recommended |

### 3. USB-to-TTL Adapter $\leftrightarrow$ STM32F103 (USART1 Debug)
| USB-TTL Pin | STM32F103 Pin | Notes |
| :--- | :--- | :--- |
| `RX` | `PA9` (`USART1_TX`) | Local serial monitor logs (115200 baud) |
| `TX` | `PA10` (`USART1_RX`) | 115200 baud |
| `GND` | `GND` | Common ground |

---

## Project Structure

```text
ASM330LHB_Logger/
├── platformio.ini          # PlatformIO build, ST-Link upload, and float linker config
├── include/
│   ├── asm330lhb.h         # ASM330LHB register map, sensitivity constants, and API
│   └── mqtt_at.h           # Wi-Fi / MQTT credentials and AT command driver API
└── src/
    ├── asm330lhb.c         # I2C driver and Pitch/Roll calculation implementation
    ├── mqtt_at.c           # UART AT-command state machine for Wi-Fi & MQTT publish
    └── main.c              # Clock setup, peripheral init, and 500 ms telemetry loop
