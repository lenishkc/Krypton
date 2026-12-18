# KRYPTON
### Intelligent Medicine Storage Monitoring & Security System

## 1. Project Overview

KRYPTON is an intelligent medicine storage monitoring and security system that monitors storage temperature, manages access through RFID authentication, and alerts users when storage conditions become abnormal.

The system combines an Arduino-based hardware prototype with a real-time web application.

## 2. Problem Statement

Temperature-sensitive medicines require appropriate storage conditions. Temperature fluctuations, unauthorized access, and inadequate monitoring can compromise medicine storage.

Traditional storage systems often lack continuous monitoring, automated alerts, and proper access records.

## 3. Proposed Solution

KRYPTON provides an integrated hardware and software solution.

The system will:
- Monitor storage temperature using DS18B20.
- Authenticate users using RFID.
- Control a simulated electronic lock using a servo motor.
- Display temperature and access status on an LCD.
- Generate alerts when temperature exceeds configured limits.
- Maintain temperature and access history.
- Provide a centralized web dashboard.

## 4. Hardware Requirements

| Component | Purpose |
|---|---|
| Arduino UNO | Main controller |
| DS18B20 | Temperature monitoring |
| RFID RC522 | User authentication |
| RFID card/keychain | Access identification |
| SG90 Servo | Electronic lock simulation |
| I2C LCD 1602 | Information display |
| Buzzer | Warning notifications |
| LEDs | Visual status indicators |
| RTC module | Timestamping |
| Breadboard | Circuit assembly |
| Jumper wires | Connections |

## 5. Technology Stack

### Hardware
- Arduino C++
- Arduino IDE

### Backend
- Node.js
- Express.js
- SerialPort
- Socket.IO

