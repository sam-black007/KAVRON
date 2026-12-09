# KAVRON

**Smart Helmet System** — A comprehensive ESP32-based smart helmet system that detects alcohol consumption, tracks GPS location, and sends SMS alerts to emergency contacts.

**At a glance:** ESP32 · MQ-3 alcohol sensor (GPIO 34, threshold 500) · NEO-6M GPS · SIM800L SMS · 2-channel relay (ignition + fuel) · buzzer + status LEDs

## Contents

- [Features](#features)
- [Hardware Components](#hardware-components)
- [Hardware Image](#hardware-image)
- [Complete Final Pin Reference](#complete-final-pin-reference)
- [Buzzer Behaviour](#buzzer-behaviour)
- [Complete System Behaviour](#complete-system-behaviour)
- [Installation](#installation)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [SMS Messages](#sms-messages)
- [Future Enhancements](#future-enhancements)
- [License](#license)

## Features

- **Alcohol Detection** - MQ-3 sensor detects driver alcohol levels
- **GPS Tracking** - NEO-6M GPS module for real-time location tracking
- **SMS Alerts** - SIM800L GSM module sends emergency SMS with location
- **Vehicle Control** - 2-channel relay controls vehicle ignition and fuel pump
- **Audio Alert** - Buzzer provides audible warnings
- **LED Indicators** - Visual feedback for system status

## Hardware Components

| Component | Model | Purpose |
|-----------|-------|---------|
| Microcontroller | ESP32 | Main processing unit |
| Alcohol Sensor | MQ-3 | Breath alcohol detection |
| GPS Module | NEO-6M | Location tracking |
| GSM Module | SIM800L | SMS communication |
| Relay Module | 2-Channel | Vehicle ignition & fuel pump control |
| Buzzer | Active/Passive | Audio alert warnings |

![System architecture](docs/assets/architecture.png)
*System architecture — generated from the verified pin map in `smart_helmet.ino` (MQ-3 on GPIO 34, NEO-6M on UART2 GPIO 16/17, SIM800L on Serial1 GPIO 12/13, relays on GPIO 32/33). Diagram, not a screenshot.*

![Spec chart](docs/assets/spec-chart.png)
*At-a-glance counts from the sketch and this README: 8 GPIO assignments, 6 hardware components, 2 relays, 2 LEDs, 1 firmware sketch.*

## Hardware Image

![Smart Helmet Hardware](hardware.jpg)

## Complete Final Pin Reference

| Component | Function | GPIO |
|-----------|----------|------|
| MQ-3 AO | Alcohol level | GPIO34 |
| GPS | RX / TX | GPIO16 / 17 |
| GSM | TX / RX | GPIO12 / 13 |
| Green LED + 1kΩ | Safe indicator | GPIO25 |
| Red LED + 1kΩ | Alert indicator | GPIO26 |
| Relay 1 | Ignition cut | GPIO32 |
| Relay 2 | Fuel pump cut | GPIO33 |
| Buzzer | Audio alert | GPIO27 |

## Buzzer Behaviour

| Event | Buzzer Pattern |
|-------|---------------|
| System startup | 2 short beeps — "ready" |
| Alcohol detected (warning) | 3 long beeps — "warning, cutting power" |
| While alcohol present | Continuous fast beeping |
| Alcohol cleared | 2 short beeps — "safe" |

## Complete System Behaviour

| Situation | Green | Red | Relay 1 & 2 | Buzzer | SMS |
|-----------|-------|-----|-------------|--------|-----|
| Startup | ON | OFF | OFF | 2 beeps | — |
| Normal driving | ON | OFF | OFF | Silent | — |
| Alcohol detected | OFF | ON | ON | 3 warn + continuous | Sent |
| Alcohol cleared | ON | OFF | OFF | 2 beeps | — |

## Installation

1. Open `smart_helmet.ino` in Arduino IDE
2. Install required libraries:
   - TinyGPSPlus (by Mikal Hart)
3. Select ESP32 Dev Module as board
4. Upload to your ESP32

## Configuration

Edit these variables in the code:
```cpp
String phoneNumber = "+91XXXXXXXXXX";  // Emergency contact — put your real number here locally, never commit it
#define ALCOHOL_THRESHOLD 500;         // Sensitivity adjustment
```

## How It Works

1. **Startup**: System beeps twice and initializes all components
2. **Monitoring**: Continuously reads MQ-3 alcohol sensor
3. **Detection**: If alcohol detected above threshold:
   - Turns ON red LED
   - 3-second warning beeps
   - Disables vehicle (relays ON - cuts ignition & fuel)
   - Continuous alert beeping
   - Sends SMS with GPS location to emergency contact
4. **Reset**: When alcohol clears, re-enables vehicle and plays safe beeps

## SMS Messages

### Alcohol Alert
```
ALCOHOL ALERT!
Driver has consumed alcohol.
Vehicle has been stopped.

Last Location:
Lat: xx.xxxxxx
Lng: xx.xxxxxx
[Google Maps Link]
```

## Future Enhancements

Planned features for upcoming versions:

**Safety & Detection**
- Crash/impact detection (MPU6050 accelerometer) with automatic SOS SMS
- Fall detection and emergency alerting
- Helmet-on detection (strap sensor) as a vehicle start interlock
- Drowsiness detection (eye-blink sensor)
- Overspeed alerts using GPS speed
- Geofencing (alert when leaving a safe zone)

**Connectivity & Monitoring**
- Companion mobile app (ESP32 Wi-Fi/BLE live dashboard)
- Cloud telemetry and ride history (Firebase/ThingSpeak)
- Periodic location sharing while riding
- Multi-contact alerts (family, police, hospital)
- Emergency auto-call via SIM800L (not just SMS)
- OTA firmware updates over Wi-Fi

**Hardware & UX**
- OLED/LCD status display on the helmet
- Physical SOS button for manual emergency trigger
- SD card ride-data logging
- Battery monitoring with low-battery alerts (solar charging support)
- Turn signal / brake light integration
- ESP32-CAM capture on crash for evidence
- Voice prompts instead of beeps
- RFID/NFC rider authorization

**Software & Reliability**
- Non-blocking timing (replace `delay()` so GPS keeps updating)
- Configurable thresholds stored in NVS, editable via app
- Watchdog timer for auto-reboot on hang
- Simulation/test mode for alerts without hardware

## License

MIT License
