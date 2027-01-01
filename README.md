# 🔐 Digispark ATtiny85 – USB Security & Embedded Systems Lab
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
## ☑️ Tips for attiny85. 
1 = when you upload hex bootloader into attiny then you can get direct output all gpio pin (no need any circuit).
2= if you upload boothloader by arduino IDE then you get direct output only gpio pin 1 (no need any circuit), if you use this into digispark circuit then you can GET all gpio pin output.

4= Attiny85 works on Digispark circuit as milliseconds time (almost perfect).

5 = Without Digispark circuit attiny85 direct can’t works as milliseconds time properly.

6=  Be careful with the terminology: An oscillator is a circuit which generates the clock signal required by the CPU. A crystal is just one part of one type of oscillator circuit.

There are two types of oscillator built into the ATtiny85:

•	One type uses an on-chip resistor and capacitor to generate an 8MHz clock[1]. It needs no external components, but it is not very accurate.

•	The second type requires an external crystal[2] plus two capacitors. The external components take up space and cost, but the resulting clock is very accurate. You can also choose any frequency, within certain limits[3].

It's also possible to use the clock signal from an external oscillator, but note that this is not the same as using an external crystal.
Normally the software runs faster or slower in proportion to the clock frequency. However the Arduino software is clever enough to take the CPU clock into account, so

delay(1000);
always produces a one-second delay. It also tries to ensure that

Serial.begin(9600)

always produces serial data at 9600 bits per second.
What the Arduino software can't do is account for an inaccurate clock. The simplest thing to do is to use an external crystal, as these are manufactured to a high accuracy. Alternatively you can tune the frequency of the internal oscillator, by adjusting the value stored in the OSCCAL register (check the datasheet for more details).
________________________________________
note [1]: There is also a 128kHz clock, but most people will find this too slow.

note [2]: Instead of a crystal a ceramic resonator may be used. It is slightly less accurate, but cheaper and doesn't need the extra capacitors.

note [3]: 0.4 - 20MHz for the ATtiny85, although crystals are only available with certain frequencies in this range. Below 5V the maximum clock frequency is less than 20MHz.


<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/86ea4116-0779-4f3d-a3e6-ad0fba1a6034" />
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/392d3622-5991-4573-b5a0-e9cf87d62a37" />
<img width="968" height="557" alt="image" src="https://github.com/user-attachments/assets/1e42cd28-d77b-40d8-a144-88a413862c34" />
<img width="690" height="424" alt="image" src="https://github.com/user-attachments/assets/5b14f666-5872-4d4e-938a-035621a35831" />
<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/d050ecfa-4af1-48c7-915d-ddf1a598536a" />
<img width="600" height="461" alt="image" src="https://github.com/user-attachments/assets/a7cff313-6109-4a85-a736-a3da0c18579c" />
<img width="450" height="444" alt="image" src="https://github.com/user-attachments/assets/e5ef695a-75d0-40e5-9c61-419c067af565" />


**Created by Yaswanth Maruthi**
