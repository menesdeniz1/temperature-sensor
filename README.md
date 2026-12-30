# Temperature-controlled fan (Arduino)

An Arduino Uno sketch that reads an analog temperature sensor and drives a DC fan motor faster as it gets warmer, using PWM through an L293D motor driver. Built as a student team project (four members).

## How it works (`CODE.ino`)

- Reads the sensor on `A0` and converts it to °C with `(V − 0.5) × 100` (TMP36-style sensor, 10 mV/°C with a 500 mV offset, 5 V analog reference).
- Sets the motor speed with `analogWrite` on pin 6:

| Temperature | PWM duty (0–255) |
|---|---|
| below 25 °C | 0 (off) |
| 25 to below 30 °C | 128 |
| 30 to below 35 °C | 192 |
| 35 °C and above | 255 (full speed) |

- Pin 5, the reverse input, is never written and stays low, so the motor turns in one direction only.

## Hardware

Arduino Uno R3, small breadboard, TMP36-style temperature sensor, L293D motor driver, DC motor, 9 V battery and jumper wires.

Connections follow `CIRCUIT.PNG`, except for L293D pin 16:

| From | To |
|---|---|
| Sensor left, middle, right leg (as drawn) | 5 V, `A0`, GND |
| Arduino pin 5 | L293D pin 2 (1A) |
| Arduino pin 6 | L293D pin 7 (2A) |
| Arduino 5 V | L293D pins 1 (enable 1,2) and 16 (logic supply) |
| L293D pins 3 and 6 | Motor |
| 9 V battery + | L293D pin 8 |
| L293D pins 4, 5, 12, 13 | GND |
| 9 V battery − | Arduino GND (common ground) |

## Running

1. Wire the circuit as listed above.
2. Open `CODE.ino` in the Arduino IDE. The IDE expects a sketch to sit in a folder with the same name, so accept its offer to move the file into a `CODE` folder.
3. Select **Arduino Uno** and the serial port, then upload.

No external libraries are needed.

## Files

- `CODE.ino`: the sketch
- `CIRCUIT.PNG`: wiring diagram
- `TEMPERATURE CONTROLLED FAN.pptx`: project presentation. Its speed-control slide shows the code without `else if`; use `CODE.ino`.

## Limitations

- No hysteresis or sensor smoothing, so the fan can jump between speed steps when the temperature sits near a threshold.
- No display or serial output, and no detection of a disconnected or faulty sensor.
- `CIRCUIT.PNG` powers the L293D logic supply (pin 16) from 9 V, above the 4.5–7 V that Texas Instruments specifies; use 5 V as in the table.
