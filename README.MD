# Smart House Project

**EME 2401 – Experimental Methods Project**

A LabVIEW-based smart house system built using Arduino and several sensing and control components. The project combines automated lighting, temperature monitoring, fan control, and alert functionality into one interactive smart-home prototype.

## Demo

### Preview 1
![Preview 1](preview1.jpeg)

### Preview 2
![Preview 2](preview2.jpeg)

## Table of Contents

- [Introduction](#introduction)
- [Hardware](#hardware)
- [Software](#software)
- [Project Files](#project-files)
- [Team Members](#team-members)

## Introduction

This project explores the concept of a smart house and the technologies used to design and build it. The system brings together automated lighting, climate control, security-related sensing, and energy management into a single environment.  

The goal of the project is to show how different hardware and software components can work together to create a cohesive smart-home experience. It also highlights the development process, the challenges encountered, and the solutions used to complete a fully functional smart house prototype.

## Hardware

### 1. Arduino Uno
- Microcontroller: ATmega328P
- Operating voltage: 5V
- Input voltage range: 7V to 12V via external supply
- Digital I/O pins: 14
- PWM pins: 6
- Analog input pins: 6
- Flash memory: 32KB
- Clock speed: 16 MHz
- USB interface for programming and communication
- Reset button
- Power LED
- TX/RX LEDs

### 2. LM35 Temperature Sensor
- Temperature range: -55°C to +150°C
- Output voltage increases linearly with temperature at 10 mV/°C
- Supply voltage: 4V to 30V
- Low output impedance
- Typical accuracy: ±0.5°C at room temperature
- Calibrated directly in Celsius
- Low self-heating
- Common package types: TO-92, SOIC, TO-220
- Three pins: VCC, Output, GND

### 3. Servo Motor
- Operating voltage: 4.8V to 6V
- Torque: 1.8 kg-cm to 2.5 kg-cm
- Speed: about 0.1 sec/60°
- Dead band width: around 5 µs
- Operating temperature range: -30°C to +60°C
- Supports position control mode
- Uses potentiometer feedback
- Compact size
- Standard three-pin connector
- Controlled using PWM at 50 Hz

### 4. LDR
- Resistance changes according to light intensity
- High resistance in darkness
- Low resistance in bright light
- Response time depends on lighting changes
- Spectral sensitivity to different wavelengths
- Temperature coefficient affects resistance variation
- Power rating defines safe dissipation
- Different physical package options
- Used in automatic lighting and light-sensing applications

### 5. 2N2222A Transistor
- Type: NPN transistor
- Maximum collector-base voltage: about 60V
- Maximum collector-emitter voltage: about 30V
- Maximum collector current: about 600mA to 800mA
- DC current gain (hfe): typically 50 to 300
- Power dissipation: about 500mW
- Transition frequency: about 250MHz
- Available in packages such as TO-92 and SOT-23

### 6. DC Fan
Used as an output device for cooling and temperature control.

### 7. PCB
Used to organize and connect the project circuitry.

### 8. Buzzer
Used for alert and notification output.

### 9. 9V Battery
Used as a power source for the project.

## Software

The software part of the project is built in **LabVIEW** and includes:
- Front panel design
- Block diagram logic

The LabVIEW interface is used to monitor inputs and control outputs based on the system behavior.

## Project Files

This repository includes the following LabVIEW VI files:
- `FINAL PROJECT.vi`
- `ldr Task 2 .vi`
- `Smoke Sensor.vi`
- `fan& leds &temp(task 1).vi`

## Team Members

- Menna Elmenshawy
- Roaa Ali
- Raneen Mohammed
- Lojanie Tarek
- Veronica Abdelnour

## Project Report

The included report contains the full introduction, hardware descriptions, and software overview for the smart house project.
