# Automated Paralysis Patient Health Care & Monitoring System

### An IoT-Based Wearable Healthcare and Patient Monitoring Solution

The Automated Paralysis Patient Health Care & Monitoring System is an academic hardware-based project designed to improve communication and healthcare monitoring for individuals with paralysis.

The system integrates wearable sensors, an Arduino microcontroller, and wireless communication technologies to monitor patient movements, heart activity, and body temperature while providing a mechanism for patients to communicate their needs to caregivers.

## Project Overview

The primary objective of this project is to develop an affordable healthcare assistance system that helps paralyzed patients communicate with caregivers and enables continuous monitoring of important health indicators.

The proposed system uses a smart glove equipped with multiple sensors to detect finger movements and hand gestures. It also incorporates health monitoring sensors and wireless communication modules to provide patient information and emergency notifications.

## Technologies & Components Used

| Category | Components / Technologies |
|---|---|
| Microcontroller | Arduino Mega 2560 |
| Programming Environment | Arduino IDE |
| Temperature Monitoring | LM35 Temperature Sensor |
| Heart Monitoring | AD8232 ECG Sensor |
| Motion Detection | ADXL345 Accelerometer |
| Gesture Recognition | Flex Sensors |
| Bluetooth Communication | HC-05 Bluetooth Module |
| GSM Communication | SIM800L GSM Module |
| Display | 16x2 LCD |
| Circuit Development | Breadboard, Jumper Wires |

## Key Features

### 1. Patient Gesture Communication
- Wearable glove with multiple flex sensors.
- Detects finger bending and movement.
- Helps patients communicate basic needs through gestures.
- Designed to support individuals with limited speech and motor control.

### 2. Body Temperature Monitoring
- Uses an LM35 temperature sensor.
- Measures patient body temperature.
- Provides temperature readings for monitoring purposes.

### 3. Heart Activity Monitoring
- Uses the AD8232 ECG sensor.
- Captures electrical activity of the heart.
- Displays ECG-related information for monitoring.

### 4. Movement & Fall Detection
- Uses an ADXL345 accelerometer.
- Detects movement and changes in orientation.
- Designed to identify potential falls and abnormal movements.

### 5. Wireless Communication
- HC-05 Bluetooth module for short-range communication.
- SIM800L GSM module for cellular communication.
- Designed to transmit patient information and emergency alerts to caregivers.

### 6. Patient Information Display
- LCD display for presenting patient-related information.
- Provides a local interface for viewing sensor readings and system status.

## System Architecture

The system consists of four major components:

**1. Input Layer**
- Flex sensors
- ECG sensor
- Temperature sensor
- Accelerometer
- Fall detection sensor

**2. Processing Layer**
- Arduino Mega 2560
- Sensor data collection
- Microcontroller-based processing

**3. Communication Layer**
- HC-05 Bluetooth
- SIM800L GSM

**4. Output Layer**
- LCD display
- Patient information
- Caregiver notifications and emergency alerts

## Hardware Testing & Development

The project involved assembling and testing different electronic components to develop a wearable patient monitoring prototype.

The hardware testing focused on:
- Reading temperature sensor values.
- Detecting finger movements through flex sensors.
- Monitoring ECG signals.
- Measuring acceleration and orientation changes.
- Testing wireless communication modules.
- Integrating different sensors with the Arduino Mega 2560.

The report identified a communication issue with the SIM800L module during testing, which prevented the intended message transmission functionality from being fully completed.

## Project Challenges

- Integrating multiple sensors with a single microcontroller.
- Establishing reliable communication between electronic modules.
- Configuring the GSM module for message transmission.
- Ensuring consistent sensor readings.
- Developing a compact and wearable hardware prototype.

## Future Improvements

- GPS-based patient location tracking.
- Improved smartphone-based caregiver interface.
- More reliable remote monitoring.
- Enhanced gesture recognition.
- Automated medication reminders.
- Additional healthcare sensors and emergency detection capabilities.

## Estimated Project Cost

The project report documented an estimated hardware development cost of approximately BDT 8,650.

## Application & Hardware Demonstr