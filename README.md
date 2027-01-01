# 🔐 Digispark ATtiny85 – USB Security & Embedded Systems Lab

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-ATtiny85-blue](https://img.shields.io/badge/Platform-ATtiny85-blue)">   \<img src="[https://img.shields.io/badge/IDE-Arduino-00979D](https://img.shields.io/badge/IDE-Arduino-00979D)">   \<img src="[https://img.shields.io/badge/Language-C%2B%2B-orange](https://img.shields.io/badge/Language-C%2B%2B-orange)">   \<img src="[https://img.shields.io/badge/Category-Embedded%20Security-purple](https://img.shields.io/badge/Category-Embedded%20Security-purple)">   \<img src="[https://img.shields.io/badge/Status-Educational-green](https://img.shields.io/badge/Status-Educational-green)"> \</p>

## 📌 Project Overview

The Digispark ATtiny85 USB Security Lab is an educational embedded-systems project developed using the ATtiny85 microcontroller and Digispark USB development board.

The project explores microcontroller programming, USB Human Interface Device (HID) concepts, keyboard and mouse emulation, hardware interfacing, and embedded cybersecurity research.

It provides documentation covering the ATtiny85 architecture, Digispark hardware, Arduino IDE installation, USB driver configuration, programming procedures, and safe practical demonstrations.

**Created by: Yaswanth Maruthi**

## 🎯 Project Objectives

- Understand ATtiny85 microcontroller architecture.
- Learn Digispark USB development.
- Understand USB HID communication.
- Explore Arduino IDE programming.
- Learn USB device identification and configuration.
- Study embedded hardware security.
- Perform safe keyboard and mouse HID experiments.
- Understand microcontroller-based automation.
- Develop practical embedded-systems knowledge.

## ⚙️ Hardware Requirements

| Component           | Purpose                 |
| ------------------- | ----------------------- |
| Digispark ATtiny85  | Main development board  |
| USB extension cable | Computer connection     |
| Breadboard          | Circuit development     |
| LED                 | Output demonstration    |
| 220Ω resistor       | Current limiting        |
| Jumper wires        | Hardware connections    |
| Computer            | Programming environment |

## 💻 Software Requirements

1. Arduino IDE.
2. Digistump AVR board support or compatible maintained core.
3. Micronucleus bootloader support.
4. Appropriate USB drivers.
5. Compatible Arduino libraries.
6. Git.
7. GitHub account.

## 🔧 ATtiny85 Specifications

| Specification     | Value                           |
| ----------------- | ------------------------------- |
| Architecture      | 8-bit AVR                       |
| Flash             | 8 KB                            |
| SRAM              | 512 bytes                       |
| EEPROM            | 512 bytes                       |
| GPIO              | 6                               |
| ADC               | 10-bit                          |
| PWM               | Up to 6 channels                |
| Operating voltage | 1.8–5.5 V, variant dependent    |
| Maximum clock     | Up to 20 MHz, voltage dependent |

## 📥 Arduino IDE Installation

1. Visit [https://www.arduino.cc/en/software/](https://www.arduino.cc/en/software/)
2. Download Arduino IDE for Windows.
3. Install the software.
4. Launch Arduino IDE.
5. Open File → Preferences.
6. Add the compatible Digistump board package URL.
7. Open Boards Manager.
8. Search for Digistump AVR Boards.
9. Install the compatible package.
10. Select the appropriate Digispark board.

Traditional Digispark board package:

[https://raw.githubusercontent.com/ArminJo/DigistumpArduino/master/package_digistump_index.json](https://raw.githubusercontent.com/ArminJo/DigistumpArduino/master/package_digistump_index.json)

Note: The traditional Digistump core is deprecated. Check core and bootloader compatibility before installation.

## 🔌 USB Driver Installation

1. Install the compatible Digispark board package.
2. Obtain the appropriate Windows driver from a trusted maintainer repository.
3. Extract the driver package.
4. Run the appropriate installer for your system if required.
5. Reconnect the Digispark board.
6. Check device recognition in Windows Device Manager.

Never install unknown or unsigned drivers without verifying their origin.

## 🚀 Uploading a Program

1. Open Arduino IDE.
2. Select the compatible Digispark board.
3. Open your Arduino sketch.
4. Verify the program.
5. Disconnect the Digispark.
6. Click Upload.
7. Wait for the connection prompt.
8. Connect the Digispark.
9. Wait for the programming process to finish.
10. Check the successful upload message.

## 📂 Project Structure

```text
DIGISPARK-ATtiny85-USB-SECURITY-LAB/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
├── hardware/
├── examples/
├── screenshots/
└── CHANGELOG.md
```

## 🧪 Educational Experiments

| No. | Experiment         | Learning Area             |
| --- | ------------------ | ------------------------- |
| 01  | LED Blink          | GPIO programming          |
| 02  | USB HID Demo       | USB communication         |
| 03  | PIN Generator      | Number generation         |
| 04  | Gesture Simulation | HID interaction           |
| 05  | Device Recognition | USB device identification |

All experiments should use locally controlled test environments and synthetic data.

## 🛡️ Responsible Use

This repository is intended for educational embedded-systems and cybersecurity research.

- Use devices you own or have explicit permission to test.
- Do not attempt to bypass another person's device lock.
- Do not extract or transmit another person's credentials.
- Do not deploy HID automation without informed authorization.
- Use synthetic credentials in demonstrations.
- Keep all experiments within controlled environments.

This project is not intended to provide unauthorized access to protected devices or networks.

## 📚 References

- Microchip ATtiny85: [https://www.microchip.com/en-us/product/ATtiny85](https://www.microchip.com/en-us/product/ATtiny85)
- Arduino IDE: [https://www.arduino.cc/en/software/](https://www.arduino.cc/en/software/)
- Digistump AVR: [https://github.com/ArminJo/DigistumpArduino](https://github.com/ArminJo/DigistumpArduino)
- ATTinyCore: [https://github.com/SpenceKonde/ATTinyCore](https://github.com/SpenceKonde/ATTinyCore)
- Micronucleus: [https://github.com/micronucleus/micronucleus](https://github.com/micronucleus/micronucleus)

## 👨‍💻 Author

**Yaswanth Maruthi**

Embedded Systems | Cybersecurity | VAPT | USB HID | Arduino | Hardware Security

## ⭐ Support

If you find this educational project useful, consider starring the repository and sharing it with other embedded-systems enthusiasts.

---

**Created by Yaswanth Maruthi**
