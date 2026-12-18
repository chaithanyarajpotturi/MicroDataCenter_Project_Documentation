# Cyber-Physical Micro-Data-Center Rack Security System

## Project Overview

The **Design and Implementation of a Cyber-Physical Micro-Data-Center Rack Security System with Role-Based Access Control and Temperature Anomaly Monitoring** is an embedded security project designed to improve the physical security and environmental monitoring of micro-data-center racks.

The system uses an ESP32 microcontroller, RFID authentication, temperature monitoring, distance sensing, and cloud-based monitoring.

## Objectives

- Provide RFID-based access control.
- Monitor rack temperature continuously.
- Detect unauthorized physical access.
- Generate alerts during abnormal conditions.
- Display real-time sensor information.
- Synchronize monitoring data with a cloud dashboard.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main controller |
| MFRC522 RFID | User authentication |
| DHT11 | Temperature monitoring |
| HC-SR04 | Distance detection |
| SG90 Servo Motor | Electronic door locking |
| 16x2 I2C LCD | Status display |
| RGB LEDs | System status indication |
| Buzzer | Security alerts |

## System Working

1. The RFID reader scans the user's card.
2. The ESP32 checks the card UID.
3. Authorized users receive access, and the servo unlocks the rack.
4. Unauthorized users are denied access.
5. DHT11 continuously monitors temperature.
6. HC-SR04 detects abnormal proximity conditions.
7. RGB LEDs and buzzer indicate system warnings.
8. Sensor and security information is synchronized with the cloud dashboard.

## Monitoring Parameters

- Temperature Limit: 35°C
- Distance Warning: 4 cm or below
- Distance Warning Clears: Above 8 cm
- RFID Access: Granted / Denied
- Door Status: Locked / Unlocked

## Cloud Dashboard

The cloud dashboard displays:

- Temperature
- Distance
- Door Status
- Door Tamper Warning
- Total RFID Scans
- Granted Access
- Denied Access
- Total Warnings
- RFID History
- Warning History

## Technologies Used

- Embedded C / Arduino IDE
- ESP32
- RFID Communication
- I2C Communication
- Wi-Fi
- Python Flask
- PostgreSQL Database
- HTML, CSS and JavaScript
- Render Cloud Hosting

## Project Outcome

The proposed system integrates physical access control, environmental monitoring, and cloud-based security information into a single embedded platform. It provides a practical prototype for improving the monitoring and security of micro-data-center racks.

## Project Type

M.Tech – VLSI and Embedded Systems

**Note:** This repository contains project documentation. The source code is maintained separately in a private repository.
