# RFID-Based Automated Toll Collection System

## Project Overview
This project implements an RFID-based automated toll collection system using an Arduino Mega 2560. The system identifies vehicles through RFID tags, verifies their unique identification numbers (UIDs), and automatically controls a toll gate using a servo motor. A points-based deduction mechanism simulates toll payments.

The project aims to reduce manual intervention, minimize traffic congestion, and improve toll collection efficiency through embedded system automation.

## Hardware Components
- Arduino Mega 2560
- MFRC522 RFID reader module
- RFID tags
- Servo motor
- Red and green LEDs
- Connecting wires

## Key Features
- Contactless vehicle identification using RFID technology.
- UID verification against pre-stored authorized IDs.
- Automatic toll gate opening and closing.
- LED-based access status indication.
- Automatic deduction of five points for authorized vehicles.

## Working Principle
The RFID reader scans the vehicle's tag and transmits its UID to the Arduino for verification. If the UID is authorized, the green LED illuminates, the toll gate opens, and five points are deducted. For unauthorized vehicles, the red LED illuminates, and the gate remains closed.

## Results
The hardware prototype was successfully implemented and tested for both authorized and unauthorized vehicles, demonstrating correct RFID detection, UID verification, LED indication, and automated gate operation.

## Skills Demonstrated
Embedded Systems | Arduino Programming | RFID Interfacing | Hardware Integration | Servo Motor Control | Digital Electronics
