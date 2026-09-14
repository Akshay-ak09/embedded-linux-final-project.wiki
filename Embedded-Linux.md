# Project Overview

## 1. Goals & Motivation
This project builds a custom embedded Linux "Smart Home Hub" on a Raspberry Pi. 
The hub reads data from temperature, motion, and light sensors over GPIO/I2C, 
controls relays (lights/appliances) based on sensor input or manual commands, 
publishes/subscribes sensor and control data over MQTT, and exposes a local 
web dashboard for real-time monitoring and control — without depending on any 
cloud service.

**Diagram (add as image):**
Blocks showing:
Raspberry Pi (Yocto image)
 ├── I2C bus → Temperature/Humidity sensor (e.g., BME280)
 ├── GPIO → PIR motion sensor
 ├── GPIO → Light sensor (LDR/ADC) 
 ├── GPIO/Relay module → Lamp/Fan/Appliance control
 ├── MQTT broker (Mosquitto) running locally
 └── Lightweight web server (Flask/Node-RED) → Dashboard UI (browser)

## 2. Build System
**Yocto** — chosen for layered customization, ability to include a custom 
kernel config for I2C/GPIO, and integration of MQTT broker + web server as 
recipes/packages in a custom image.

## 3. Hardware Platform
**Raspberry Pi 4** (officially supported via `meta-raspberrypi` layer — 
no additional BSP work required).

Sensors/actuators:
- BME280 (I2C temperature/humidity)
- PIR motion sensor (GPIO digital input)
- LDR + ADC module (light level, via I2C ADC like ADS1115)
- 4-channel relay module (GPIO output, controlling lights/appliances)

## 4. Open Source Projects Used
- `meta-raspberrypi` — Yocto BSP layer for Raspberry Pi
- **Mosquitto** — lightweight MQTT broker
- **Node-RED** (or Flask + a small JS frontend) — local web dashboard 
  and flow-based automation logic
- `libgpiod` — GPIO access
- `i2c-tools` — I2C device interaction and debugging

## 5. Previous Assignment Content Reused
[State explicitly — e.g.] "Reusing the custom Yocto layer structure and 
image recipe workflow from Assignment 2, and the kernel configuration 
steps for enabling I2C from Assignment 3."

## 6. Course Content Applied
- Custom Yocto layer creation (`meta-smarthome`)
- Recipe (`.bb`) writing for adding Mosquitto/Node-RED to the image
- Kernel config changes to enable I2C and GPIO device trees
- systemd service integration for MQTT broker and dashboard on boot
- Cross-compilation toolchain usage for any custom C/Python daemons

## 7. New Content (Beyond Course Scope)
- MQTT publish/subscribe architecture design (topics for each sensor/actuator)
- Node-RED flow design for automation rules (e.g., "if motion detected AND 
  light level low → turn on lamp")
- Web dashboard UI/UX for live sensor charts and relay toggles

## 8. Repository Organization
- **Main repo** (this one, with Project Overview wiki): holds the Yocto 
  layer (`meta-smarthome`) and custom image recipe
- **App repo**: