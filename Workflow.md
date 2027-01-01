# DIGISPARK ATtiny85 – USB HID SECURITY LAB

## 1. Project Overview

The DIGISPARK ATtiny85 USB HID Security Lab is an educational embedded-systems and hardware-security research project based on the Digispark ATtiny85 microcontroller.

This project explores USB Human Interface Device (HID) communication, keyboard emulation, decimal counter logic, touchscreen gesture simulation, Windows WLAN profile security and embedded programming.

The main objective is to understand how a small microcontroller can interact with a host computer through USB communication and how USB-based automation can introduce security risks.

This repository contains four experimental programs:

1. 4 Digit Password Unlocker
2. 6 Digit Password Unclocker
3. Pattern Unlocker
4. WiFi Password Stealer – Wi-Fi Profile Security Analysis

**Note:** The Wi-Fi program contains credential-extraction functionality. It is documented for security analysis and defensive research, not unauthorized credential collection or transmission.

---

# 2. Hardware Requirements

| Component | Description |
|---|---|
| Digispark ATtiny85 | Main microcontroller |
| USB cable | Computer connection |
| Breadboard | Circuit prototyping |
| LED | Output indication |
| 220 Ohm resistor | LED current limiting |
| Jumper wires | Hardware connections |
| Windows PC | Host computer |
| Arduino IDE | Firmware development |

# 3. Software Requirements

- Arduino IDE
- Digistump AVR Boards package
- DigiKeyboard library
- DigiCombo library (for compatible gesture experiments)
- Windows PowerShell
- Git
- USB drivers compatible with the Digispark bootloader

---

# 4. PROGRAM 01 – 4 DIGIT PASSWORD UNLOCKER

## File Name
`4 Digit Password Unlocker.txt`

## Description

This program demonstrates four-digit decimal counter logic using the ATtiny85 microcontroller.

It uses four integer variables to represent individual decimal positions. The program increments the values and implements carry propagation when a digit reaches ten.

The output is displayed through serial communication.

## Technologies Used

- Embedded C++
- Arduino Programming
- ATtiny85
- Serial Communication
- Integer Variables
- Conditional Statements
- Loop Control

## Important Variables

- `a` – First digit.
- `b` – Second digit.
- `c` – Third digit.
- `d` – Fourth digit.

## Code Explanation

### Variable Declaration

Four integer variables are initialized to zero.

### Setup Function

The setup function initializes serial communication using a baud rate of 9600.

### Loop Function

The loop function executes the counter logic and displays the current values.

### Conditional Statements

When a digit reaches ten, it resets to zero and the preceding digit increments.

### Delay Function

The delay function controls the interval between displayed values.

## Execution Flow

1. Initialize the four variables.
2. Start serial communication.
3. Display the current counter.
4. Increment the last digit.
5. Check for a carry condition.
6. Increment the preceding digit when necessary.
7. Repeat until the counter reaches its stopping condition.

## Learning Outcomes

- Understanding decimal counters.
- Understanding integer variables.
- Learning nested conditional statements.
- Understanding carry propagation.
- Learning serial communication.

---

# 5. PROGRAM 02 – 6 DIGIT PASSWORD UNCLOCKER

## File Name
`6 Digit Password Unclocker.txt`

## Description

This program explores USB HID keyboard communication using the Digispark ATtiny85 microcontroller.

It uses the DigiKeyboard library to demonstrate how an embedded microcontroller can generate keyboard events on a connected host computer.

The source also contains multi-digit counter logic, keyboard key-code mapping and timing control.

## Technologies Used

- ATtiny85
- USB HID
- Embedded C++
- DigiKeyboard Library
- Keyboard Event Handling
- GPIO
- Counter Logic

## Important Variables

| Variable | Purpose |
|---|---|
| `num[]` | HID key-code mapping |
| `a` to `f` | Six primary digit variables |
| `g` and `h` | Additional declared variables |
| `count` | Iteration counter |
| `key_stroke_f` | Boolean control flag |

## Code Explanation

### Library Inclusion

The DigiKeyboard library provides USB HID keyboard functionality.

### Variable Declaration

The program declares digit variables and an array for keyboard-related codes.

### Setup Function

The setup function initializes the program and configures the relevant output pins.

### HID Communication

The DigiKeyboard interface generates keyboard events.

### Counter Logic

The source uses integer variables and conditional statements to manage the counter.

### Timing

Delay functions control the interval between keyboard events.

## Important Code Review Findings

- The source declares eight digit variables despite being described as a six-digit program.
- The Boolean control flag requires further review.
- Counter boundary conditions need improvement.
- Array bounds should be checked.
- Completion conditions should be implemented correctly.

## Learning Outcomes

- Understanding USB HID.
- Learning keyboard emulation concepts.
- Understanding HID key codes.
- Learning embedded counter logic.
- Understanding firmware timing.

---

# 6. PROGRAM 03 – PATTERN UNLOCKER

## File Name
`Pattern Unlocker.txt`

## Description

This program demonstrates touchscreen gesture simulation using the DigiCombo library and Digispark ATtiny85.

It explores touch-event generation, coordinate mapping, finger movement, release events and array-based pattern representation.

The source is suitable for studying gesture simulation in controlled touchscreen testing environments.

## Technologies Used

- ATtiny85
- DigiCombo Library
- Embedded C++
- Touchscreen Simulation
- Coordinate Mapping
- Arrays
- Conditional Statements

## Important Variables

| Variable | Purpose |
|---|---|
| `repeat` | Controls repetition |
| `phonePattern[]` | Stores pattern-point indexes |
| Pattern indexes | Represent selected touchscreen points |

## Important Functions

### DigiCombo.begin()

Initializes the DigiCombo interface.

### tapSingle()

Generates a single touch event.

### moveFinger()

Simulates finger movement between coordinates.

### release()

Releases the simulated touch.

### DigiCombo.delay()

Controls the interval between gesture operations.

## Code Explanation

### Initialization

The setup function initializes the gesture interface.

### Pattern Array

An array stores the selected pattern-point indexes.

### Coordinate Mapping

The program converts pattern-point indexes into touchscreen coordinates.

### Duplicate Checking

Nested loops check whether an index has already been selected.

### Repetition Control

The repeat variable controls the number of gesture iterations.

## Learning Outcomes

- Understanding touchscreen simulation.
- Learning coordinate mapping.
- Understanding arrays.
- Learning nested loops.
- Understanding touch-event handling.

---

# 7. PROGRAM 04 – WIFI PASSWORD STEALER

## File Name
`Wifi Password Stealer.txt`

## Recommended Documentation Name
`WiFi_Profile_Security_Analysis.txt`

## Description

This program demonstrates the security implications of USB HID keyboard automation on Windows systems.

It uses the Digispark ATtiny85 and DigiKeyboard library to interact with a connected Windows computer.

The source combines USB keyboard emulation with Windows command-line automation, PowerShell operations and WLAN profile management.

The program is relevant to hardware-security research because it demonstrates how a USB device can trigger host-side actions.

This functionality also highlights the risks associated with unauthorized USB devices and insufficient endpoint protection.

## Technologies Used

| Technology | Purpose |
|---|---|
| ATtiny85 | Embedded controller |
| Digispark | USB development board |
| DigiKeyboard | USB keyboard emulation |
| Windows CMD | Command-line environment |
| PowerShell | Windows scripting |
| netsh WLAN | Wireless profile management |
| HTTP | Network communication |
| Temporary Files | Host-side file handling |

## Important Components

### 1. DigiKeyboard Library

Provides keyboard-emulation functionality through USB HID communication.

### 2. Setup Function

Initializes the microcontroller and its USB HID interface.

### 3. Keyboard Interaction

Generates keyboard events to interact with the host operating system.

### 4. Windows Command Environment

The source references Windows command-line utilities to interact with wireless profile information.

### 5. WLAN Profile Management

The program references the Windows `netsh wlan` utility.

This utility manages and displays wireless network profile information.

### 6. PowerShell Operations

PowerShell is used for host-side script execution and profile-related processing.

### 7. HTTP Communication

The source contains HTTP-related functionality.

Network transmission of wireless credentials creates a serious security risk.

### 8. Temporary File Management

The program contains temporary-file handling and cleanup operations.

## Security Analysis

The source demonstrates several important security concepts:

- USB HID-based automation risks.
- Unauthorized host command execution.
- Wireless profile information exposure.
- PowerShell abuse risks.
- HTTP data transmission risks.
- Temporary-file security.
- USB device monitoring.

## Important Technical Limitation

The published HTTP request contains an incomplete destination argument. Therefore, the source should not be described as a fully working credential-transmission implementation.

## Defensive Research Recommendations

- Monitor newly connected USB HID devices.
- Audit PowerShell execution.
- Monitor suspicious command-line activity.
- Review Windows WLAN profile access.
- Protect sensitive temporary files.
- Use endpoint detection and response tools.
- Restrict unauthorized USB devices.

## Learning Outcomes

- Understanding USB HID architecture.
- Learning Windows command automation concepts.
- Understanding WLAN profile management.
- Studying PowerShell security.
- Understanding credential exposure risks.
- Learning defensive endpoint monitoring.

---

# 8. HOW TO INSTALL AND SET UP

## Step 1 – Install Arduino IDE

Download Arduino IDE:

https://www.arduino.cc/en/software/

Install the software on your computer.

## Step 2 – Install Git

Download Git:

https://git-scm.com/downloads

## Step 3 – Clone the Repository

Open CMD or PowerShell.

```bash
git clone https://github.com/hackerboy1969/DIGISPARK-ATtiny85-USB-HID-SECURITY-LAB.git
```

## Step 4 – Navigate to the Project

```bash
cd DIGISPARK-ATtiny85-USB-HID-SECURITY-LAB
```

## Step 5 – View the Files

Windows:

```powershell
dir
```

Linux:

```bash
ls -la
```

## Step 6 – Install Digistump Board Support

Open Arduino IDE.

Navigate to:

File → Preferences

Add the following board package URL:

```text
https://raw.githubusercontent.com/ArminJo/DigistumpArduino/master/package_digistump_index.json
```

Open:

Tools → Board → Boards Manager

Search for:

```text
Digistump AVR Boards
```

Install a compatible version.

## Step 7 – Select the Board

Navigate to:

Tools → Board → Digispark (Default - 16.5 MHz)

The exact board name depends on the installed core.

---

# 9. SAFE UPLOAD AND TESTING

Before testing USB HID functionality, verify that your Digispark board works with an ordinary LED program.

Example LED Blink:

```cpp
void setup() {
  pinMode(1, OUTPUT);
}

void loop() {
  digitalWrite(1, HIGH);
  delay(1000);

  digitalWrite(1, LOW);
  delay(1000);
}
```

Upload procedure:

1. Open Arduino IDE.
2. Create a new sketch.
3. Paste the LED Blink program.
4. Select the Digispark board.
5. Click Verify.
6. Click Upload.
7. Connect the board when prompted.
8. Wait for upload completion.
9. Verify that the LED blinks.

The onboard LED pin varies by board model.

The original credential-extraction and unauthorized lock-interaction routines should not be deployed. Use synthetic test data and controlled test applications for security demonstrations.

---

# 10. PROJECT STRUCTURE

```text
DIGISPARK-ATtiny85-USB-HID-SECURITY-LAB/
│
├── README.md
├── LICENSE
│
├── 4 Digit Password Unlocker.txt
│
├── 6 Digit Password Unclocker.txt
│
├── Pattern Unlocker.txt
│
├── Wifi Password Stealer.txt
│
└── Documentation/
    ├── ATtiny85_Specifications.md
    ├── USB_HID_Architecture.md
    ├── WiFi_Security_Analysis.md
    ├── Installation_Guide.md
    └── Troubleshooting.md
```

---

# 11. COMMON ERRORS AND SOLUTIONS

| Error | Solution |
|---|---|
| Digispark not detected | Check USB connection and driver |
| DigiKeyboard.h missing | Install a compatible Digispark core |
| DigiCombo.h missing | Check the required library |
| Upload timeout | Connect the board when prompted |
| Compilation error | Verify board and library compatibility |
| Incorrect output | Review pin configuration |
| LED not working | Check board model and wiring |

---

# 12. SECURITY AND ETHICAL CONSIDERATIONS

This repository is intended for educational embedded-systems development and hardware-security research.

All testing should be performed using personally owned hardware, authorized computers and controlled test environments.

Do not use USB HID automation to access another person's device, collect credentials or transmit private information without explicit authorization.

Wi-Fi security experiments should use synthetic credentials and dedicated test systems.

---

# 13. LEARNING OBJECTIVES

After studying this project, learners should understand:

1. ATtiny85 microcontroller architecture.
2. Embedded C++ programming.
3. USB HID communication.
4. Keyboard-emulation concepts.
5. Decimal counter implementation.
6. Touchscreen coordinate simulation.
7. Windows WLAN profile management.
8. PowerShell security.
9. USB-based security risks.
10. Defensive endpoint monitoring.

---

# 14. REFERENCES

- Arduino IDE: https://www.arduino.cc/en/software/
- Digistump Arduino Core: https://github.com/ArminJo/DigistumpArduino
- DigiKeyboard: https://github.com/ArminJo/DigistumpArduino
- USB HID Specification: https://www.usb.org/hid
- Microsoft PowerShell: https://learn.microsoft.com/en-us/powershell/
- Microsoft WLAN Commands: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan
- ATtiny85 Datasheet: https://www.microchip.com/en-us/product/ATtiny85

---

# 15. AUTHOR

**Created by:** Yaswanth Maruthi

**Project:** DIGISPARK ATtiny85 – USB HID Security Lab

**Domain:** Embedded Systems | USB HID | Hardware Security | Cybersecurity Research

**Purpose:** Educational and authorized security research.

---

# LICENSE

This project is distributed under the MIT License. Refer to the LICENSE file for the complete license terms.
