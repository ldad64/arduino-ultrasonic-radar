# Arduino Ultrasonic Radar

> **Embedded systems project** — 2D radar system using an HC-SR04 ultrasonic sensor mounted on a servo motor, with real-time visualization in Processing (Java).

![Arduino](https://img.shields.io/badge/Arduino-UNO_R3-00979D?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-Arduino_IDE-00599C?logo=cplusplus&logoColor=white)
![Processing](https://img.shields.io/badge/Visualization-Processing_IDE-006699)
![Serial](https://img.shields.io/badge/Communication-Serial_9600_baud-lightgrey)

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [Software](#software)
- [Screenshots](#screenshots)
- [Results](#results)
- [Author](#author)

---

## Overview

This project implements a simple **2D ultrasonic radar** using an Arduino UNO microcontroller. The HC-SR04 ultrasonic sensor is mounted on a SG90 servo motor, which sweeps continuously from 0° to 165° and back. At each angle, the sensor measures the distance to the nearest obstacle and transmits the data over a serial connection to a PC.

A **Processing sketch** reads the incoming serial data in real time and renders it as a radar display — green for clear zones, red where an object is detected — showing both the angle and the distance in centimeters.

---

## How It Works

```
Arduino UNO
  │
  ├── Servo SG90 (Pin 11, PWM)       → sweeps 0° → 165° → 0°
  │     └── HC-SR04 mounted on top
  │
  ├── HC-SR04 TRIG (Pin 8)           → sends 10µs ultrasonic pulse
  ├── HC-SR04 ECHO (Pin 9)           → measures pulse return time
  │
  └── Serial (USB, 9600 baud)        → sends "angle,distance." to PC
        │
        ▼
  Processing (Java)
        └── Reads serial stream → parses angle + distance
              └── Renders real-time radar display
```

**Distance formula:**

```
Distance (cm) = pulse_duration_µs × 0.034 / 2
```

The factor of 2 accounts for the round trip (signal out + echo back). Speed of sound ≈ 340 m/s in air.

**Serial data format:**

```
angle,distance.
```

Example: `110,15.` → object detected at 110°, 15 cm away.

---

## Hardware

| Component | Model | Role |
|---|---|---|
| Microcontroller | Arduino UNO R3 | Central controller |
| Ultrasonic sensor | HC-SR04 | Distance measurement (2–400 cm) |
| Servo motor | SG90 Micro Servo | Rotates sensor 0°–165° |
| Breadboard | Standard | Component mounting |
| Jumper wires | M-M / M-F | Wiring |
| Power supply | USB via Arduino (5V) | Powers all components |

---

## Wiring

### HC-SR04

| HC-SR04 Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | Pin 8 |
| ECHO | Pin 9 |

### SG90 Servo

| Servo Wire | Arduino Pin |
|---|---|
| Red (VCC) | 5V |
| Brown/Black (GND) | GND |
| Orange/Yellow (Signal) | Pin 11 (PWM) |

---

## Software

### Arduino Sketch (`779.ino`)

- Initializes servo on Pin 11, HC-SR04 on Pins 8/9
- Sweeps servo from 0° to 165°, then back to 0°
- At each degree: measures distance, sends `angle,distance.` over serial at 9600 baud
- 15 ms delay between steps for stable servo movement

### Processing Sketch (`sketch_241125a.pde`)

- Opens serial port at 9600 baud, buffers until `.` delimiter
- Parses angle and distance from incoming string
- Renders a 1200×700 radar display:
  - Green lines = no obstacle (or distance > 40 cm)
  - Red zone = object detected (distance ≤ 40 cm)
  - Polar grid with distance rings at 10, 20, 30, 40 cm
  - Live display of current angle and distance

> **Note:** Update the COM port in the Processing sketch to match your system (e.g. `"COM5"` on Windows, `"/dev/ttyUSB0"` on Linux).

---

## Screenshots

### Hardware Setup
![Hardware](docs/screenshots/b1.jpeg)

### Live Demo — Object Detection
![Demo](docs/screenshots/ergebnis.jpg)

### Radar Display — Full Screen
![Radar Full](docs/screenshots/ultrasonic_bild-0.png)

### Radar Display — Object Detected (Red Zone)
![Radar](docs/screenshots/vlcsnap-2025-01-02-19h02m14s775.png)

### Arduino Serial Monitor Output
![Serial](docs/screenshots/serial-communication.png)

---

## Results

- Objects within **40 cm** were reliably detected and marked in red on the radar display
- Measurement accuracy: **±1–2 cm** depending on object surface and angle
- Servo sweep (0°–165°) took a few seconds per cycle — sufficient for real-time visualization
- Stable operation with 15 ms delay between servo steps; shorter delays caused vibrations and inaccurate readings
- Serial communication at 9600 baud with `.` as delimiter worked reliably between Arduino IDE and Processing

---

## Author

**Lionel Amelonou Djoumessi**  
B.Eng. Technische Informatik — THM Technische Hochschule Mittelhessen, Campus Friedberg (FB IEM)

---

*Academic project — Projektseminar 1, THM Friedberg*
