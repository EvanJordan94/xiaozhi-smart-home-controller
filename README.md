# XiaoZhi Smart Home Controller

## Overview

This repository is my personalized ESP32-based smart home controller project based on the open-source XiaoZhi ESP32 ecosystem.

The project focuses on studying and customizing an ESP-IDF firmware platform for voice assistant interaction, IoT device control, wireless communication and embedded system development. It is used as a learning and portfolio project for embedded software engineering, especially in ESP32, FreeRTOS, Wi-Fi, audio, OTA and smart home control scenarios.

> Note: This project is customized from the XiaoZhi ESP32 Vietnam open-source project. The original README is preserved in `docs/original/README_xiaozhi_vietnam_original.md`.

## Key Features

- ESP32 / ESP32-S3 voice assistant firmware based on ESP-IDF
- Wi-Fi connectivity and network configuration
- WebSocket / MQTT-based communication support
- OTA firmware update support
- Audio input/output pipeline for voice interaction
- Display and UI support for OLED/LCD boards
- Multi-board support through modular board configuration
- MCP-based IoT control for GPIO, LED, motor and smart home devices
- Vietnamese localization support
- Foundation for smart home control scenarios such as LED, fan, door lock, sensors and actuators

## Technologies Used

- ESP32 / ESP32-S3
- ESP-IDF
- C / C++
- FreeRTOS
- Wi-Fi
- WebSocket / MQTT
- OTA update
- Audio codec / voice assistant pipeline
- GPIO / I2C / SPI / UART
- MCP protocol
- Embedded firmware development

## Repository Structure

```text
xiaozhi-smart-home-controller/
│
├── main/                 # Main ESP-IDF application source code
│   ├── application.cc
│   ├── audio/
│   ├── boards/
│   ├── display/
│   └── ...
│
├── docs/                 # Technical documentation
├── partitions/           # Partition table configuration
├── scripts/              # Build / helper scripts
├── .github/              # GitHub workflows and templates
├── CMakeLists.txt
├── sdkconfig.defaults
├── README.md
└── LICENSE
```

## Main Modules Studied / Customized

### Application Layer

The main application logic is organized around the ESP-IDF application structure, including device state handling, communication, audio processing and board abstraction.

Important files:

- `main/application.cc`
- `main/application.h`
- `main/device_state.h`
- `main/device_state_event.cc`

### Audio and Voice Assistant

The project includes audio codec handling, audio services, wake word modules and voice assistant related components.

Important folders:

- `main/audio/`
- `main/audio/codecs/`
- `main/audio/processors/`
- `main/audio/wake_words/`

### Board Support

The firmware supports multiple ESP32 / ESP32-S3 boards through modular board configuration.

Important folder:

- `main/boards/`

Examples of supported board-related modules include:

- Wi-Fi boards
- ESP32-S3 LCD boards
- ESP32 camera/audio boards
- XiaoZhi AI IoT Vietnam boards

### Display and UI

The project includes display modules for LCD/OLED screens and visual feedback.

Important folder:

- `main/display/`

### IoT Control Direction

This project is being adapted as a smart home controller. The intended control scenarios include:

- LED control
- Fan control
- Door lock control
- Temperature and humidity monitoring
- Gas sensor monitoring
- Fingerprint / access control integration
- Voice assistant command to embedded device response flow

## My Responsibilities

- Studied and customized an ESP-IDF based XiaoZhi ESP32 firmware project
- Organized the project as a personal embedded / IoT portfolio repository
- Analyzed firmware structure including application layer, audio modules, board support and display modules
- Focused the project direction toward smart home IoT control
- Prepared documentation for future integration with sensors, actuators and home automation devices
- Used Git/GitHub to manage source code and project documentation

## Build Environment

Recommended environment:

- ESP-IDF v5.4+
- VS Code with ESP-IDF extension
- Python
- Git
- Windows or Linux development environment

Basic build flow:

```bash
idf.py set-target esp32s3
idf.py menuconfig
idf.py build
idf.py -p COM_PORT flash monitor
```

## Future Improvements

- Add custom smart home control board configuration
- Add GPIO control examples for LED, relay and fan
- Add sensor modules such as DHT22, gas sensor and fingerprint sensor
- Add wiring diagram and system block diagram
- Add real hardware images and demo video
- Improve documentation for the custom smart home use case

## Attribution

This project is based on the XiaoZhi ESP32 Vietnam open-source project and the original XiaoZhi ESP32 ecosystem.

The original README has been preserved in:

```text
docs/original/README_xiaozhi_vietnam_original.md
```
