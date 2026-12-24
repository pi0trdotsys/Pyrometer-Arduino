<div align="center">

# Pyrometer Arduino

**A contactless infrared thermometer you can build from an Arduino Uno, an MLX90614 sensor and an LCD.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Pyrometer-Arduino/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Pyrometer-Arduino/actions/workflows/ci.yml)
![Arduino Uno](https://img.shields.io/badge/Arduino-Uno-00878F?logo=arduino&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/Pyrometer-Arduino)](LICENSE)

[Project report (PDF, in Polish)](report/main.pdf) · [Report a problem](https://github.com/pi0trdotsys/Pyrometer-Arduino/issues)

</div>

Point the device at an object and read the temperature of its surface, without touching it. The MLX90614 sensor measures infrared radiation, the Arduino corrects the result for the material (its emissivity), and the LCD shows it. It started on a breadboard and ended as a finished device on its own printed circuit board, built in 2024 by a team of three for a university course in optical metrology.

## Photos

| Finished device | Etched board | Test against an industrial pyrometer |
|:---:|:---:|:---:|
| <img src="report/images/front_opis.jpg" width="260" alt="Finished pyrometer seen from above, with the display showing 22.95 °C and emissivity 1.00"> | <img src="img/pyr1.jpg" width="196" alt="Hand-etched circuit board with copper tracks, before the parts were mounted"> | <img src="report/images/test.jpg" width="300" alt="A hand holding a Sonel DIT-200 pyrometer next to the Arduino pyrometer during the test"> |
| 1: sensor, 2: Arduino Uno, 3: LCD, 4: keypad | Designed in KiCad 8.0 and etched by hand | Sonel DIT-200 on the left |

## Features

- **Contactless measurement:** the sensor reads the surface temperature from its infrared radiation, so you do not have to touch hot or moving objects.
- **Adjustable emissivity:** from 0.00 to 1.00 in steps of 0.01, because matte, shiny, dark and light surfaces radiate differently.
- **Three units:** one button switches between Celsius, Fahrenheit and Kelvin.
- **Result in two places:** on a 16x2 LCD and on the serial port, so a computer can record the measurements.
- **Clear error message:** when the sensor does not respond at startup, the LCD shows `MLX error!`.
- **Own circuit board:** all parts sit on one board of 208 x 146 mm between two sheets of polycarbonate.
- **Easy to change:** the whole program is one Arduino sketch.

## Getting started

### What you need

- Arduino Uno (or a compatible board, such as the Nano)
- MLX90614 infrared temperature sensor
- 16x2 LCD with an I2C module (optional, because the results also go to the serial port)
- 4-key membrane keypad or four separate buttons
- breadboard and jumper wires

### Connect the parts

| Arduino Uno | Connect to |
|---|---|
| 5V and GND | sensor and LCD power |
| SDA and SCL | SDA and SCL of the sensor and of the LCD |
| D2 | button "emissivity +" |
| D3 | button "emissivity −" |
| D4 | button "emissivity reset" |
| D5 | button "°C / °F / K" |

Each button connects its pin to GND. Resistors are not needed, because the sketch turns on the internal pull-ups. The wires in the keypad ribbon are not in the same order as the keys, so if a key does something else than it should, swap the wires on pins D2 to D5. Drawings: [Arduino Uno pinout](pinout%26howtoconnect/arduino_uno.png), [keypad pinout](pinout%26howtoconnect/pinout_keyboard.jpg), [keypad wiring](pinout%26howtoconnect/keyboard_how_to_connect.png).

### Upload the program

In the Arduino IDE, install the **Adafruit MLX90614 Library** and **LiquidCrystal I2C** libraries, open `final_version/final_version.ino` and upload it. Or do the same with `arduino-cli` (put in your own port):

```bash
git clone https://github.com/pi0trdotsys/Pyrometer-Arduino.git
cd Pyrometer-Arduino
arduino-cli core install arduino:avr
arduino-cli lib install "Adafruit MLX90614 Library" "LiquidCrystal I2C"
arduino-cli compile --fqbn arduino:avr:uno final_version
arduino-cli upload --fqbn arduino:avr:uno --port /dev/ttyACM0 final_version
```

The sketch expects the LCD at I2C address `0x27`. If the display stays empty, turn the contrast potentiometer on its I2C module, then check the address with `find_i2C_address.ino`, which lists every device on the bus.

## Usage

1. Power the device from USB. It starts measuring at once, about twice a second.
2. Point the sensor at the object. The object should fill the sensor's whole field of view, otherwise you also measure the background.
3. Set the emissivity of the surface with the "+" and "−" buttons. Hold a button to keep changing the value, because the buttons are checked once per measurement. "Reset" goes back to 1.00.
4. To record results on a computer, open the serial monitor at 9600 baud.

Examples of emissivity from the report: matte black paint 0.97, brick 0.85, aluminum 0.07.

## Accuracy

The report compares the device with a contact thermometer and an industrial Sonel DIT-200 pyrometer on a heating plate painted matte black, at 26 points from 35 to 160 °C. The readings differed from the contact thermometer by 2.8 °C at most. The Sonel showed higher values, by up to 11 °C.

<img src="report/images/wykres.png" width="520" alt="Chart of 26 measurements from 35 to 160 °C: the lines of the Arduino pyrometer and the contact thermometer almost overlap, the Sonel DIT-200 line runs slightly higher">

Black: this device, red: contact thermometer, blue: Sonel DIT-200. The sensor itself covers −70 to 380 °C, but the device was not tested outside the range on the chart.

## Schematic

<img src="report/images/cad.png" width="700" alt="Schematic from KiCad: the sensor and the LCD share the I2C bus and 5 V power, and the keypad goes to pins D2 to D5">

U1 is the sensor, U2 the LCD, U4 the Arduino pins, U5 the keypad and U6 the power supply. The [track layout](report/images/layout.png) and the full description of the board are in the [report](report/main.pdf).

## Tech stack

- Arduino Uno, C++ (`.ino` sketches)
- MLX90614 sensor with the Adafruit MLX90614 library
- 16x2 LCD over I2C with the LiquidCrystal_I2C library
- KiCad 8.0 for the board, LaTeX for the report

## Development

| Path | What is inside |
|---|---|
| `final_version/` | the final sketch |
| `test/` | earlier sketches for the sensor, the LCD and both together |
| `find_i2C_address.ino` | I2C address scanner |
| `pinout&howtoconnect/` | Arduino Uno pinout and keypad wiring |
| `datasheets/` | MLX90614 datasheets and the manual of a store-bought pyrometer |
| `report/` | LaTeX source of the report and the finished [PDF](report/main.pdf) |

On every pull request, GitHub Actions compiles `final_version` and `test/mlx_test` for the Arduino Uno. The sketch `test/pyrometer` is an unfinished version and does not compile.

## Project status

Finished student project, with low activity. Known limitations: on the serial port the ambient temperature is always given in °C, even when the label next to it says F or K. The KiCad files are not in the repository, only pictures of the schematic and the tracks.

## License

MIT, see [LICENSE](LICENSE). The documents in `datasheets/` belong to their publishers. The authors of the project are listed in the report.
