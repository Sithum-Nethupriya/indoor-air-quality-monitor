# 🌿 Indoor Air Quality & Environmental Monitoring System

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![DHT22](https://img.shields.io/badge/Sensor-DHT22-orange?style=for-the-badge)
![MQ2](https://img.shields.io/badge/Sensor-MQ--2-red?style=for-the-badge)
![LCD](https://img.shields.io/badge/Display-LCD%2016x2%20I2C-blue?style=for-the-badge)

A real-time environmental monitoring system built with Arduino UNO that measures temperature, humidity, and gas concentrations. Data is displayed on a 16x2 I2C LCD and logged to the Serial Monitor.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Components](#hardware-components)
- [Pin Connections](#pin-connections)
- [Software Requirements](#software-requirements)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Serial Output Format](#serial-output-format)
- [Calibration Notes](#calibration-notes)
- [Future Enhancements](#future-enhancements)
- [License](#license)
- [Author](#author)

---

## 🎯 Overview

This project demonstrates a complete embedded systems solution for indoor air quality monitoring. It reads environmental data from three sensors (temperature, humidity, and gas concentration) and presents the information both locally on an LCD and remotely via serial communication.

The system is ideal for:
- Smart home environmental monitoring
- Laboratory air quality checks
- Educational embedded systems projects
- IoT sensor data acquisition foundations

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🌡️ **Temperature Monitoring** | Reads ambient temperature (°C) using DHT22 |
| 💧 **Humidity Monitoring** | Reads relative humidity (%) using DHT22 |
| 💨 **Gas Detection** | Measures combustible gas levels (LPG, smoke, methane) using MQ-2 |
| 🖥️ **LCD Display** | 16x2 I2C LCD shows real-time readings |
| 📊 **Serial Logging** | Data printed to Serial Monitor for recording/debugging |
| ⏱️ **Non-Blocking Code** | Uses `millis()` timing instead of `delay()` |
| 🔌 **I2C Communication** | Efficient LCD control with only 2 wires |

---

## 🧰 Hardware Components

| Component | Quantity | Purpose |
|-----------|----------|---------|
| Arduino UNO R3 | 1 | Main microcontroller |
| DHT22 Sensor | 1 | Temperature & humidity sensing |
| MQ-2 Gas Sensor | 1 | Combustible gas detection |
| 16x2 I2C LCD Module | 1 | Real-time data display |
| Jumper Wires | As needed | Connections |
| Breadboard | 1 | Circuit assembly |

---

## 🔌 Pin Connections

| Component | Pin | Arduino Pin |
|-----------|-----|-------------|
| **DHT22** | VCC | 5V |
| | GND | GND |
| | DATA | Digital Pin 2 |
| **MQ-2 Gas Sensor** | VCC | 5V |
| | GND | GND |
| | AOUT | Analog Pin A0 |
| **LCD 16x2 I2C** | VCC | 5V |
| | GND | GND |
| | SDA | A4 |
| | SCL | A5 |

> **Note:** The LCD uses I2C protocol. Address may be `0x27` or `0x3F`. Adjust in code if needed.

---

## 💻 Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) (version 1.8.19+)
- [Wokwi](https://wokwi.com/) (for simulation) or physical hardware

### Required Libraries

Install via Arduino Library Manager (`Sketch → Include Library → Manage Libraries`):

| Library | Author | Purpose |
|---------|--------|---------|
| `LiquidCrystal I2C` | Frank de Brabander | I2C LCD control |
| `DHT sensor library` | Adafruit | DHT22 communication |

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/indoor-air-quality-monitor.git
cd indoor-air-quality-monitor