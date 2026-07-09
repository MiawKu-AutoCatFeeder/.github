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

MiawKu combines an **ESP32-based smart feeder** with a **Flutter mobile application** and **Firebase cloud services** to provide a connected feeding experience.
The system is designed to support:

* **Automatic scheduled feeding**
* **Remote manual feeding**
* **Food stock monitoring**
* **Cat weight monitoring**
* **Real-time data synchronization**
* **Adaptive feeding logic based on the cat’s condition**

This organization contains the source code and supporting resources for the MiawKu ecosystem.

---

## Key Features

* **📱 Remote Feeding**
  Dispense food remotely from the mobile application.

* **⏰ Scheduled Feeding**
  Set feeding schedules and let the device serve food automatically at predefined times.

* **⚖️ Weight-Based Monitoring**
  Measure food portions and cat weight using integrated load cell sensors.

* **📦 Food Stock Detection**
  Monitor food availability inside the dispenser in real time.

* **🔄 Real-Time Cloud Synchronization**
  Synchronize feeding data, schedules, and device activity with Firebase.

* **🐈 Pet Identification Support**
  Support BLE-based identification to associate feeder activity with a registered cat.

* **🧠 Adaptive Feeding Concept**
  Designed to support adaptive feeding logic based on cat weight trends and feeding history.

---

## System Architecture

MiawKu is built around three main layers:

### 1. Embedded Hardware Layer

The physical feeder device is powered by **ESP32** and integrates multiple sensors and actuators to measure, monitor, and dispense food.

### 2. Mobile Application Layer

A **Flutter** mobile application provides the user interface for:

* monitoring cat data
* viewing feeding history
* setting feeding schedules
* triggering manual feeding
* managing device-connected information

### 3. Cloud & Data Layer

**Firebase** is used to store and synchronize device data, feeding schedules, history logs, and application-side updates in real time.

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

### Software

* **Mobile App:** Flutter (Dart)
* **Embedded Programming:** Arduino / ESP32 firmware
* **Cloud Backend:** Firebase Realtime Database
* **Authentication / Cloud Services:** Firebase ecosystem
* **Development Tools:** Arduino IDE, VS Code

---

## Repositories

This organization is split into two main repositories:

### 📱 Mobile Application

**Repository:** `miawku-app`
Flutter-based mobile application for monitoring, scheduling, and controlling the feeder.

Main responsibilities:

* User interface for feeding control
* Feeding schedule management
* Cat profile and monitoring views
* Feeding history display
* Real-time communication with Firebase

### ⚙️ Embedded System / Firmware

**Repository:** `miawku-esp32`
ESP32 firmware for the MiawKu smart feeder hardware.

Main responsibilities:

* Sensor reading and calibration
* Food dispensing control
* Feeding schedule execution
* Data transmission to Firebase
* Device-side feeding logic and hardware integration

---

## Repository Structure

```text
MiawKu-AutoCatFeeder/
├─ miawku-app/      # Flutter mobile application
└─ miawku-esp32/    # ESP32 firmware and hardware logic
```

---

## Documentation & Demo

For project documentation and demonstration materials, see the resources below:

* **Project Documentation / Report**
  [Open Google Drive Folder](https://drive.google.com/drive/folders/17kntb-wy-H7TnpwKfuKFswaw1Cz2Y0tv?usp=sharing)

* **Hardware Demo Video**
  [Watch on YouTube](https://youtube.com/shorts/r6RG69kHrRA?si=ObUBzpZtFQGGts1R)

---

## Getting Started

This organization profile is intended as an overview of the MiawKu ecosystem.
For installation, setup, and development instructions, please refer to the README of each repository:

* **Mobile App Setup:** see `miawku-app`
* **ESP32 Firmware Setup:** see `miawku-esp32`

Recommended setup flow:

### 1) Clone the required repository

Clone the application or firmware repository depending on the part of the system you want to work on.

```bash
# Mobile application
git clone https://github.com/MiawKu-AutoCatFeeder/miawku-app.git

# ESP32 firmware
git clone https://github.com/MiawKu-AutoCatFeeder/miawku-esp32.git
```

### 2) Follow repository-specific setup instructions

Each repository should provide its own instructions for:

* dependency installation
* Firebase configuration
* environment setup
* flashing or running the project

---

## Intended Use

MiawKu was developed as an academic and engineering project focused on building an integrated **IoT-based cat feeding management system**.
The project emphasizes:

* embedded system integration
* mobile application development
* cloud-connected device communication
* real-time monitoring
* feeding automation and data-driven pet care

---

## Future Improvements

Potential future development directions include:

* improved adaptive feeding recommendations
* richer cat health analytics and trend visualization
* multi-cat support with stronger identification logic
* push notifications and feeding reminders
* improved offline fail-safe synchronization
* production-ready enclosure and hardware refinement

---

## Contributing

If you would like to contribute, improve the documentation, or extend the system, feel free to open an issue or submit a pull request in the relevant repository.

---

## License

Please refer to the license file in each repository for licensing information.

---

## Authors

Developed as part of the **MiawKu Automatic Cat Feeder** project.
