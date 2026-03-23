# 💡 IoT Smart Light Automation System — Smart Home + Edge Computing

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge)

> A smart home lighting system that uses PIR motion detection and IoT protocols to automate lighting — improving energy efficiency, reducing waste, and enabling remote MQTT-based control.

---

## 📌 Project Overview

This IoT system automates home lighting based on human presence using **PIR (Passive Infrared) motion sensors**. When motion is detected, lights turn on automatically and switch off after a configurable idle period. The system also supports **remote control via MQTT**, enabling smartphone-based or cloud-triggered light management.

**Impact:** Reduces unnecessary energy consumption from lights left on in unoccupied rooms.

---

## ✨ Features

- 🏃 **Motion Detection** — PIR sensors trigger lights only when presence is detected
- ⏱️ **Auto Timeout** — Lights auto-off after configurable idle period (default: 2 minutes)
- 📡 **MQTT Remote Control** — Control lights remotely via any MQTT client or smartphone app
- 🔒 **Security Mode** — Flashing alert pattern when unexpected motion detected at night
- 📊 **Usage Logging** — Logs on/off events with timestamps for energy monitoring
- 🔧 **Configurable** — Easy to adjust sensitivity, timeout, and room zones
- 🍓 **Raspberry Pi Gateway** — Central hub for MQTT broker and logging

---

## 🏗️ System Architecture
```
PIR Motion Sensor
      ↓  signal
Arduino (C++)
  (local control logic + serial comm)
      ↓  serial / GPIO
Raspberry Pi (Python)
  (MQTT broker + logging gateway)
      ↓  MQTT publish/subscribe
Remote Client
  (smartphone / dashboard / cloud)
      ↕  MQTT messages
Light Actuators (LED / Relay Module)
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Microcontroller Logic | C++ (Arduino IDE) |
| Gateway / Broker | Python on Raspberry Pi |
| Communication Protocol | MQTT (Mosquitto broker) |
| Sensors | PIR Motion Sensor (HC-SR501) |
| Actuators | Relay Module, LED array |
| Hardware | Arduino Uno, Raspberry Pi 3/4 |

---

## 🚀 Getting Started

### Hardware Requirements
- Arduino Uno
- Raspberry Pi 3 or 4
- PIR Sensor (HC-SR501) × 2
- Relay Module (5V)
- LED lights or standard bulb with relay
- Jumper wires and breadboard

### Software Installation

**On Raspberry Pi:**
```bash
# Install Mosquitto MQTT broker
sudo apt-get install mosquitto mosquitto-clients

# Install Python MQTT client
pip install paho-mqtt

# Clone repository
git clone https://github.com/Srinidhicheedalla/iot-light-automation.git
cd iot-light-automation
```

**On Arduino:**
1. Open `arduino/light_controller.ino` in Arduino IDE
2. Install libraries: `PubSubClient`, `ArduinoJson`
3. Upload to Arduino Uno

### Configuration

Edit `config.py` on Raspberry Pi:
```python
MQTT_BROKER = "localhost"        # or remote broker IP
MQTT_PORT = 1883
IDLE_TIMEOUT = 120               # seconds before lights turn off
MOTION_SENSITIVITY = "HIGH"      # LOW / MEDIUM / HIGH
```

### Run
```bash
# Start the gateway on Raspberry Pi
python gateway.py

# Test with MQTT client
mosquitto_pub -t "home/lights/living_room" -m "ON"
```

---

## 📁 Folder Structure
```
iot-light-automation/
├── arduino/
│   └── light_controller.ino    # Arduino C++ firmware
├── raspberry_pi/
│   ├── gateway.py              # MQTT gateway + broker
│   ├── motion_handler.py       # PIR sensor logic
│   └── logger.py               # Usage event logger
├── config.py                   # System configuration
├── requirements.txt
├── wiring_diagram.png          # Hardware wiring guide
└── README.md
```

---

## 📊 Energy Impact

| Scenario | Lights On Time | Energy Used |
|---|---|---|
| Manual (no automation) | ~14 hrs/day | Baseline |
| With IoT Automation | ~6 hrs/day | ~57% reduction |

---

## 🙋‍♀️ Author

**Srinidhi Cheedalla**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/srinidhi-cheedalla-44a252259/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Srinidhicheedalla)

---

⭐ *If this project helped you, give it a star!*
