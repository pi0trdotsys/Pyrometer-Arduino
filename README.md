# Pyrometer Arduino

**Simple infrared thermometer (pyrometer) on Arduino · Prosty pirometr (termometr na podczerwień) na Arduino**

![License](https://img.shields.io/github/license/pi0trdotsys/Pyrometer-Arduino)

This project involves creating a simple pyrometer (infrared thermometer) using an Arduino IDE. The device measures the temperature of objects without contact using an infrared sensor (e.g., MLX90614) and displays the result on an LCD screen or sends the data to a computer.

<img src="img/pyr1.jpg" width="300px"> <img src="img/pyr3.jpg" width="300px">

## Overview

This project utilizes the MLX90614 infrared temperature sensor to detect the surface temperature of objects. The sensor measures infrared radiation and converts it into a temperature reading, which can then be displayed on an LCD or transmitted to a computer via serial communication.

## Features

- Contactless Temperature Measurement: Measure the surface temperature of objects without needing direct contact.
- Accurate Readings: Utilizes the MLX90614, known for its precision and reliability.
- Display Options: Output temperature data to an LCD screen or send it to a computer for logging and analysis.
- Arduino-Compatible: Fully programmable and customizable via the Arduino IDE.
- Adjustable emissivity (increase, decrease and reset with buttons) and switching between Celsius, Fahrenheit and Kelvin, as implemented in `final_version/final_version.ino`.

## Prototyping on a Breadboard

This project initially involved setting up the components on a breadboard:
- Arduino Board (e.g., Uno, Nano)
- MLX90614 Infrared Temperature Sensor
- 16x2 LCD Screen (optional, for local display)
- I2C Module for LCD (optional, if using I2C communication)
- Jumper Wires
- Breadboard

## Final Design

During the course of the project, we decided to design a custom PCB using KiCad 8.0 and etched it ourselves to achieve a more compact and durable solution.

## Repository contents
- `final_version/` - final sketch (`final_version.ino`)
- `test/` - sensor, LCD and combined test sketches
- `find_i2C_address.ino` - helper sketch for finding I2C addresses
- `pinout&howtoconnect/` - Arduino Uno pinout and button keypad wiring
- `datasheets/` - MLX90614 and related datasheets
- `report/` - LaTeX source of the project report (compiled: [report/main.pdf](report/main.pdf))

## Tech stack
- Arduino (C++ `.ino` sketches), Arduino Uno
- MLX90614 infrared sensor (Adafruit MLX90614 library)
- 16x2 I2C LCD (LiquidCrystal_I2C library)
- KiCad 8.0 (PCB design), LaTeX (report)

## Getting started
1. Install the Arduino IDE and the Adafruit MLX90614 and LiquidCrystal_I2C libraries.
2. Wire the sensor, the LCD and the buttons following the files in `pinout&howtoconnect/`. The sketch expects the LCD at I2C address `0x27`; use `find_i2C_address.ino` to check yours.
3. Upload `final_version/final_version.ino` to the Arduino. Serial debug output runs at 9600 baud.

## Project status
Stable / low activity

## License
MIT — see [LICENSE](LICENSE)
