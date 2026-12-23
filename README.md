# SecureGate-Pro-Intelligent-Multi-Level-Biometric-Access-Control-and-Intrusion-Prevention-System
LPC2148-based biometric access control system with three-level authentication using User ID, password and fingerprint verification, EEPROM-based user management, intrusion detection and automatic door control.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Project Overview

    SecureGate Pro is an intelligent biometric access control system developed using the LPC2148 ARM7 microcontroller. The main objective of this project is to prevent unauthorized access by implementing three levels of authentication: User ID verification, password verification, and fingerprint authentication.

    The system allows access only when all three authentication stages are successfully completed. It provides secure user management, monitors unauthorized access attempts, and controls automatic door opening and closing.

## Hardware Components

- LPC2148 ARM7 Microcontroller
- R305 Fingerprint Sensor
- 16x2 LCD Display
- AT25C256 EEPROM
- 4x4 Matrix Keypad
- Administrator Switch
- MAX232 Serial Communication Interface
- L293D Motor Driver
- DC Motor
- USB-to-UART Converter

## Working Principle

1. **System Initialization:** The LPC2148 initializes the LCD, keypad, UART, EEPROM and fingerprint module.

2. **User ID Verification:** The user enters a registered User ID through the keypad. The system checks the stored user information.

3. **Password Verification:** The entered password is compared with the registered password stored in EEPROM.

4. **Fingerprint Authentication:** The R305 fingerprint module captures and verifies the user's fingerprint against registered fingerprint templates.

5. **Access Control:** If all three authentication levels are successful, access is granted and the DC motor operates through the L293D motor driver to control the door.

6. **Administrator Management:** The administrator can add or delete users, edit passwords, and enroll or delete fingerprints.

7. **UART Communication:** The system communicates status and access-related information through UART.

## Key Features

- Three-level authentication security.
- Fingerprint-based user verification.
- EEPROM-based user information storage.
- Administrator-controlled user management.
- Fingerprint enrollment and deletion.
- Monitoring of repeated unauthorized access attempts.
- Automatic door control using a DC motor.
- UART-based system status reporting.

## Software Requirements

- Embedded C Programming
- Keil µVision IDE
- Flash Magic

## Applications

- Residential security systems.
- Office access control.
- Laboratories and restricted areas.
- Industrial security systems.

## Project Outcome

The project demonstrates an embedded security solution that combines microcontroller programming, biometric authentication, memory interfacing, serial communication and motor control to provide controlled and secure access.

**Project Domain:** Embedded Systems | ARM7 | Embedded C | Biometric Security
