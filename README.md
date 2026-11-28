# Automated-Weather-System-Main
# 🌦️ Multi-Sensor Environmental Monitoring & Weather Station (Arduino Uno + 1.9" TFT)

## 📖 Project Introduction & Overview

Welcome to the **Multi-Sensor Environmental Monitoring & Weather Station** repository! This project is an all-in-one, compact, and real-time environmental telemetry system built around the **Arduino Uno R3** microcontroller, a solderless **breadboard**, and a vibrant **1.9-inch IPS TFT Display (ST7789)**. 

Designed for makers, students, electronics hobbyists, and IoT enthusiasts, this system continuously tracks micro-climate parameters—including **ambient temperature, relative humidity, barometric atmospheric pressure, altitude, external probe/liquid/soil temperature, rainfall detection, and air quality**—without relying on heavy external third-party libraries.

---

### 🎯 Why This Project Stands Out

1. **Zero `#include` Overhead (`const int` Architecture):**  
   Unlike conventional Arduino sketches that depend on multiple external `.h` libraries (which often cause version conflicts, high flash memory usage, or compilation errors), this firmware is engineered from scratch using standard Arduino C++ primitives and clean `const int` pin mappings. Every protocol—**SPI** for the 1.9" TFT display, **I2C** for the BMP180 pressure sensor, **1-Wire** for the DS18B20 probe, and **Single-Bus timing** for the DHT22—is implemented directly at the register/pin level.

2. **Multi-Point Thermal & Atmospheric Sensing:**  
   * **DHT22 (AM2302):** Captures high-accuracy ambient room/outdoor temperature and relative humidity.
   * **BMP180 (GY-68):** Measures real-time barometric pressure (in hPa/Pa) to help forecast local weather shifts and calculate approximate altitude.
   * **DS18B20 Waterproof Probe:** Provides isolated, contact-based temperature readings for soil, water tanks, or outdoor surfaces alongside ambient air readings.
   * **Expandable Weather Add-ons:** Includes ready-to-use pin allocations for a **Rain Drop Sensor** (instant precipitation alerts) and an **MQ-135 Air Quality Sensor** (smoke, CO₂, and harmful gas monitoring).

3. **Crisp Visual Feedback + Serial Telemetry:**  
   The **1.9" 170×320 ST7789 TFT Display** offers wide viewing angles and sharp visual status indicators, while simultaneous **Serial Monitor** output allows easy data logging on a PC or Raspberry Pi.

---

### 🛠️ Key Features

* **Clean Breadboard Prototyping:** Structured power rail distribution (`5V` and `3.3V`) with proper pull-up resistors (`4.7kΩ` for DS18B20 and `10kΩ` for bare DHT22) for noise-free signal integrity.
* **Conflict-Free Pin Allocation:** Carefully mapped digital (`D2–D4`, `D8–D11`, `D13`) and analog (`A1`, `A4–A5`) pins so every sensor and the SPI display run simultaneously without bus collisions.
* **Lightweight & Educational:** Ideal for anyone looking to understand how SPI, I2C, and 1-Wire communication protocols actually work under the hood on an ATmega328P microcontroller.

---

### 🚀 How to Use This Repository

1. **Wire the Hardware:** Follow **Section 1 (Connection Table)** below to connect the Arduino Uno, breadboard, 1.9" TFT display, and sensors.
2. **Verify Components:** Cross-check all required modules and pull-up resistors using **Section 2 (Total Sensors & Components Table)**.
3. **Upload the Firmware:** Copy the `#include`-free sketch from **Section 3** into the Arduino IDE, select **Board: Arduino Uno**, choose your COM port, and click **Upload**.
4. **Monitor Readings:** Open the **Serial Monitor** at `9600 baud` to view live sensor telemetry while observing the display output.
