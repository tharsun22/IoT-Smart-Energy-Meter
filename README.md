# ⚡ IoT Smart Energy Meter

### Real-Time Energy Monitoring and Cost Calculation Using ESP32

## 📌 Project Overview

The **IoT Smart Energy Meter** is an ESP32-based energy monitoring system designed to measure and monitor AC voltage, current, power consumption, and electrical energy in real time.

The system integrates IoT technology with an LCD display, Blynk Cloud dashboard, and Telegram notifications to provide remote energy monitoring and consumption updates.

It also includes EEPROM data storage to retain energy readings and reduce unnecessary memory writes.

## ✨ Key Features

- Real-time AC voltage monitoring.
- Current measurement using ACS712 sensor.
- Voltage measurement using ZMPT101B sensor.
- Real-time power calculation.
- Cumulative energy consumption measurement (kWh).
- Automatic electricity cost calculation.
- 16×2 I2C LCD with three display pages.
- Blynk IoT cloud integration.
- Telegram energy consumption reports.
- EEPROM-based energy data storage.
- EEPROM flash wear protection.
- Hardware button for voltage calibration.
- Manual energy data reset.
- Digital voltage filtering for stable readings.

## 🛠️ Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| ACS712 | Current measurement |
| ZMPT101B | Voltage measurement |
| 16×2 I2C LCD | Display readings |
| Push Button | Calibration and reset |
| Power Supply | Circuit operation |
| Connecting Wires | Connections |

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- Telegram Bot API

### Required Libraries

- WiFi.h
- BlynkSimpleEsp32.h
- LiquidCrystal_I2C.h
- ACS712.h
- ZMPT101B.h
- EEPROM.h
- HTTPClient.h
- ArduinoJson.h

## ⚙️ Working Principle

1. The ZMPT101B sensor measures AC voltage.
2. The ACS712 sensor measures AC current.
3. ESP32 processes the sensor readings.
4. Electrical power is calculated using voltage and current.
5. Energy consumption is calculated in kWh.
6. Electricity cost is calculated using the configured tariff.
7. Readings are displayed on the LCD.
8. Blynk Cloud receives real-time monitoring data.
9. Telegram sends periodic energy reports.
10. EEPROM stores accumulated energy data.

## 📊 Blynk Virtual Pin Configuration

| Virtual Pin | Parameter |
|---|---|
| V0 | Voltage |
| V1 | Current |
| V2 | Power |
| V3 | Energy |
| V4 | Total Cost |

## 🔌 ESP32 Pin Configuration

| Component | ESP32 Pin |
|---|---|
| ACS712 | GPIO 34 |
| ZMPT101B | GPIO 35 |
| Reset Button | GPIO 4 |
| I2C LCD SDA | GPIO 21 |
| I2C LCD SCL | GPIO 22 |

## 🚀 Special Features

### EEPROM Flash Wear Protection
The system saves energy readings only after the accumulated energy increases by the configured threshold of 0.01 kWh, reducing unnecessary EEPROM writes.

### Multi-Function Hardware Button
- Hold for 1 second: Voltage calibration.
- Hold for 3 seconds: Energy data reset.

### Telegram Notifications
The system periodically sends voltage, current, power, energy, and electricity cost reports through Telegram.

## 📁 Project Structure

```text
IoT-Smart-Energy-Meter/
│
├── IoT_Smart_Energy_Meter.ino
├── README.md
└── LICENSE
```

## 🔧 Installation and Setup

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Install the required libraries.
4. Connect the sensors and LCD to ESP32.
5. Configure Wi-Fi credentials.
6. Configure Blynk template ID and authentication token.
7. Configure Telegram Bot credentials.
8. Upload the Arduino code.
9. Monitor readings through LCD and Blynk dashboard.

## 🎯 Applications

- Home electricity monitoring.
- Smart energy management.
- Electricity consumption analysis.
- IoT-based power monitoring.
- Educational embedded systems projects.

## 🔮 Future Enhancements

- Mobile application integration.
- Historical energy consumption graphs.
- Overload detection and alerts.
- Automatic load management.
- Advanced energy analytics.

## 👨‍💻 Developed By

**Tharsun S P**

Department: CSE (AI & ML)

Project: IoT Smart Energy Meter

## 📜 License

This project is intended for educational and development purposes.

