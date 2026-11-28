# 🔌 Wiring Connections & Hardware Setup (`WIRING.md`)

> **Pin-to-Pin Breadboard Wiring Guide for Arduino Uno R3, 1.9" ST7789 IPS TFT Display, DHT22, BMP180, DS18B20 & Optional Sensors**  
> Organized for clear assembly, easy testing, and smooth project submission.

---

## 📌 Page Overview

Welcome to the **Wiring Guide** for our **Arduino Uno R3 Multi-Sensor Weather & Environment Station**. This page provides the complete pin-to-pin wiring reference for connecting the **1.9-inch TFT Display (ST7789)**, **DHT22** (temperature & humidity), **BMP180** (barometric pressure & altitude), and **DS18B20** (waterproof/external temperature probe) on a **breadboard**, along with optional add-ons (**Rain Drop Sensor** and **MQ-135 Air Quality Sensor**).

### ⚡ Quick Power & Voltage Notes
* **Common Rails:** Connect Arduino **`5V`** to the breadboard Red (`+`) rail and Arduino **`GND`** to the breadboard Blue/Black (`-`) rail.
* **3.3V vs. 5V Check:** Use **`3.3V`** for `VCC` / `VIN` on 1.9" TFT modules and GY-68 BMP180 boards that do not have an onboard 5V regulator or level shifter.
* **Pull-Up Resistors:** Place a **`4.7kΩ`** resistor between DS18B20 `DATA` (`D3`) and `5V`, and a **`10kΩ`** resistor between DHT22 `DATA` (`D2`) and `5V` (if using a bare 4-pin DHT22).

---

## 🖼️ Wiring Diagram / Setup Photo

![Arduino Uno Multi-Sensor Wiring Setup](./wiring-setup.png)

*(Apni photo ko repository mein `wiring-setup.png` naam se save karein ya upar file ka naam badal lein).*

---

## 1. Connection Table

| Component | Pin | Arduino Uno | Note |
| :--- | :--- | :--- | :--- |
| **1.9" TFT Display** | `VCC` | `3.3V` | Check 3.3V / 5V rating |
| **1.9" TFT Display** | `GND` | `GND` | Common ground |
| **1.9" TFT Display** | `SCL` | `D13` | SPI Clock |
| **1.9" TFT Display** | `SDA` | `D11` | SPI MOSI |
| **1.9" TFT Display** | `CS` | `D10` | Chip Select |
| **1.9" TFT Display** | `DC` | `D9` | Data / Command |
| **1.9" TFT Display** | `RES` | `D8` | Reset |
| **1.9" TFT Display** | `BLK` | `3.3V` | Backlight |
| **DHT22** | `VCC` | `5V` | Power |
| **DHT22** | `DATA` | `D2` | 10kΩ pull-up if bare |
| **DHT22** | `GND` | `GND` | Common ground |
| **BMP180** | `VIN` | `3.3V` | Power |
| **BMP180** | `GND` | `GND` | Common ground |
| **BMP180** | `SDA` | `A4` | I2C Data |
| **BMP180** | `SCL` | `A5` | I2C Clock |
| **DS18B20** | `VCC` | `5V` | Red wire |
| **DS18B20** | `DATA` | `D3` | Yellow wire + 4.7kΩ to 5V |
| **DS18B20** | `GND` | `GND` | Black wire |
| **Rain Drop Sensor** | `VCC` / `GND` / `DO` | `5V` / `GND` / `D4` | Extra sensor |
| **MQ-135 Sensor** | `VCC` / `GND` / `AO` | `5V` / `GND` / `A1` | Extra sensor |

---

## 2. Total Sensors & Components Table

| # | Name | Role | Pins |
| :--- | :--- | :--- | :--- |
| **1** | **Arduino Uno** | Microcontroller | Main Board |
| **2** | **1.9" TFT Display** | Display | `D8–D11, D13` |
| **3** | **DHT22** | Temp & Humidity Sensor | `D2` |
| **4** | **BMP180** | Pressure & Altitude Sensor | `A4, A5` |
| **5** | **DS18B20** | Probe Temp Sensor | `D3` |
| **6** | **Rain Drop Sensor** | Rain Sensor *(Extra)* | `D4` |
| **7** | **MQ-135 Sensor** | Air Quality Sensor *(Extra)* | `A1` |
| **8** | **Breadboard & Resistors** | Wiring & Pull-up (`4.7kΩ`) | Power / Data |
