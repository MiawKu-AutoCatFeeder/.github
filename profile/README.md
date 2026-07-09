# 🐾 MiawKu — IoT Automatic Cat Feeder

<p align="center">
  <img src="https://img.shields.io/badge/App-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Hardware-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Cloud-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase">
</p>

<p align="center">
  <b>MiawKu</b> is an IoT-based automatic cat feeding system designed to help pet owners manage feeding schedules, monitor feeding activity, and control the feeder remotely through a mobile application.
</p>

---

## Overview

MiawKu combines an **ESP32-based smart feeder**, a **Flutter mobile application**, and **Firebase cloud services** into a single connected ecosystem for cat feeding automation and monitoring.

The project was developed to address common challenges in pet care such as inconsistent feeding schedules, inaccurate portioning, and limited monitoring when owners are away. By integrating embedded hardware, real-time cloud communication, and a mobile interface, MiawKu provides a more convenient and data-driven feeding experience.

This GitHub organization serves as the central home for the MiawKu project repositories, source code, and supporting resources.

---

## Key Features

* **📱 Remote Feeding**
  Trigger food dispensing manually from the mobile application.

* **⏰ Scheduled Feeding**
  Configure automatic feeding schedules for daily use.

* **⚖️ Weight-Based Monitoring**
  Measure food portions and cat body weight using integrated load cell sensors.

* **📦 Food Stock Detection**
  Monitor food availability inside the dispenser in real time.

* **☁️ Real-Time Cloud Synchronization**
  Sync feeding data, schedules, and device status through Firebase.

* **🐈 Cat Identification Support**
  Support BLE-based identification to associate feeder activity with a registered cat.

* **🧠 Adaptive Feeding Concept**
  Designed to support adaptive feeding logic based on cat weight trends and feeding history.

---

## System Architecture

MiawKu is built around three main layers:

### 1. Embedded Hardware Layer

The feeder device is powered by **ESP32** and integrates multiple sensors and actuators to monitor food, measure weight, and dispense food automatically.

### 2. Mobile Application Layer

A **Flutter** mobile application provides the user interface for:

* monitoring cat-related data
* viewing feeding history
* setting feeding schedules
* triggering manual feeding
* managing feeder information remotely

### 3. Cloud & Data Layer

**Firebase Realtime Database** is used to store and synchronize feeding schedules, device data, feeding logs, and application-side updates in real time.

---

## Tech Stack

### Hardware

* **Microcontroller:** ESP32
* **Sensors:**

  * Load Cell 1 kg + HX711
  * Load Cell 5 kg + HX711
  * Ultrasonic Sensor HC-SR04
  * RTC DS3231
  * Bluetooth Tag / BLE
* **Actuator:**

  * Servo Motor

### Software & Cloud

* **Mobile App:** Flutter (Dart)
* **Embedded Programming:** Arduino / ESP32 Firmware
* **Cloud Database:** Firebase Realtime Database
* **Development Tools:** Arduino IDE, Visual Studio Code

---

## Repositories

This organization is currently centered around two main repositories:

### 📱 `miawku-app`

Flutter-based mobile application for monitoring, scheduling, and controlling the feeder.

**Main responsibilities:**

* feeding control interface
* feeding schedule management
* cat profile and monitoring views
* feeding history visualization
* real-time communication with Firebase

Repository: [miawku-app](https://github.com/MiawKu-AutoCatFeeder/miawku-app)

---

### ⚙️ `miawku-esp32`

ESP32 firmware repository for the MiawKu smart feeder hardware.

**Main responsibilities:**

* sensor reading and calibration
* food dispensing control
* schedule execution on device
* communication with Firebase
* device-side feeding logic and hardware integration

Repository: [miawku-esp32](https://github.com/MiawKu-AutoCatFeeder/miawku-esp32)

---

## Repository Structure

```text
MiawKu-AutoCatFeeder/
├─ miawku-app/      # Flutter mobile application
└─ miawku-esp32/    # ESP32 firmware and hardware control
```

---

## Documentation & Demo

For additional documentation and project demonstration materials, please refer to the resources below:

* **Project Documentation / Report**
  https://drive.google.com/drive/folders/17kntb-wy-H7TnpwKfuKFswaw1Cz2Y0tv?usp=sharing

* **Hardware Demo Video**
  https://youtube.com/shorts/r6RG69kHrRA?si=ObUBzpZtFQGGts1R

---

## Getting Started

This organization profile is intended as an overview of the MiawKu ecosystem.
For setup instructions, installation steps, hardware configuration, and development workflow, please refer to the README file inside each repository.

### Clone a repository

```bash
# Flutter mobile app
git clone https://github.com/MiawKu-AutoCatFeeder/miawku-app.git

# ESP32 firmware
git clone https://github.com/MiawKu-AutoCatFeeder/miawku-esp32.git
```

### Continue with repository-specific setup

Each repository contains its own documentation for:

* dependency installation
* Firebase configuration
* environment setup
* build / run instructions
* firmware upload steps

---

## Project Purpose

MiawKu was developed as an IoT-based smart cat feeder project that combines **embedded systems**, **mobile application development**, and **real-time cloud communication** into a single integrated platform.

The project emphasizes:

* feeding automation
* remote monitoring and control
* weight-based feeding management
* real-time synchronization
* practical application of IoT for pet care

---

## Future Development

Potential future improvements for MiawKu include:

* more advanced adaptive feeding recommendations
* richer cat health analytics and trend visualization
* multi-cat support with stronger identification logic
* push notifications and feeding reminders
* improved offline fail-safe synchronization
* further refinement of the hardware enclosure and feeder mechanism

---

## Contact

For questions, collaboration, or project-related inquiries:

* **Organization Email:** `miawkucp@gmail.com`

---

## Author

Developed by **Pai Axel**
GitHub: [@pai-axel](https://github.com/pai-axel)
