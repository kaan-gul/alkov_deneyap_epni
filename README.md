# ALKOV: Drunk-Driving Prevention Module

<img src="Alkov%20Logo.jpeg" width="220" align="right" alt="ALKOV logo">

ALKOV is an in-car module that keeps a vehicle from starting until the driver passes a breath check and enters a PIN. It was built with a Deneyap Kart as the end-of-course project of the Deneyap Technology Workshops electronics and programming program, under the KGS Teknoloji name.

[TODO: add the year it was built and a photo of the prototype]

## How it works

1. The driver enters a PIN on a 4x3 keypad. The LCD shows whether it was accepted.
2. The module reads three sensors:
   - a **gas sensor** for alcohol in the driver's breath,
   - a **DHT11 humidity sensor**, to check that the driver is actually breathing into the module [TODO: confirm],
   - a **distance sensor**, to check that the driver is close to it [TODO: confirm].
3. Only when the PIN is correct, the gas reading is below the threshold, humidity is above the threshold and the driver is close enough does the module switch on a **relay**, which would enable the car's ignition circuit. The LCD then shows "Araba calisabilir" (the car can start).

Thresholds in [`ALKOV/ALKOV.ino`](ALKOV/ALKOV.ino) are raw analog readings and need calibration for your sensors.

## Hardware

| Part | Connection in the sketch |
|---|---|
| Deneyap Kart [TODO: confirm board] | |
| 4x3 matrix keypad | rows 9, 8, 7, 6; columns 5, 4, 3 |
| 16x2 I2C LCD (address 0x27) | SDA, SCL |
| Gas sensor [TODO: model, e.g. MQ-3] | A1 |
| DHT11 humidity sensor | A2 |
| Distance sensor [TODO: model] | A0 |
| Relay module | 2 |

## Software

Arduino IDE with these libraries:

- `Keypad`
- `DHT sensor library`
- `LiquidCrystal_I2C`

Open `ALKOV/ALKOV.ino`, set the PIN in the `password` constant, select your board and upload. Serial output is at 9600 baud.

## Possible improvements

- Lock the relay again when the driver leaves or after a timeout
- Calibrate the gas sensor against known alcohol levels
- Log attempts to an SD card or over Wi-Fi

## Links

- Company: [KGS Teknoloji](http://kgstech.net/)
