# ESP32 Fire Fighting Robot Car

![Alat ](image.png)
![Controler App Dabble](image-1.png)

A Bluetooth-controlled 4WD robot car with a servo-scanned infrared flame sensor and a relay-switched
water pump. The operator drives the car from a smartphone; flame detection, nozzle aiming and pump
control run automatically on the ESP32.

Academic prototype developed for the Robotics (Robotika) course, Automation Engineering Technology
Study Program, Universitas Negeri Jakarta, 2026.



## Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Hardware and Software Requirements](#hardware-and-software-requirements)
- [Components and Specifications](#components-and-specifications)
- [Working Principle](#working-principle)
- [Implementation Details](#implementation-details)
- [Installation and Setup](#installation-and-setup)
- [How to Run](#how-to-run)
- [Testing and Results](#testing-and-results)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Repository Structure](#repository-structure)
- [Team and Credits](#team-and-credits)

## Overview

Fire fighting is dangerous in areas that are hard to reach or very hot. This project builds a
small-scale prototype that demonstrates how a remotely driven vehicle can search for a flame and
respond to it automatically.

The robot is driven manually from a smartphone. While it is powered, an infrared flame sensor
mounted on a servo sweeps from 0° to 180°. When the sensor detects a flame, the sweep stops, a
second servo points the water nozzle in the same direction, and a relay switches on a 5 V pump
until the flame is no longer detected. The sweep then resumes to look for further flames.

The work covers mechanical assembly of a 4WD chassis, electronics design (wiring diagram, schematic
and PCB layout), ESP32 firmware, and functional testing with a candle as the flame source.

## Key Features

- **Smartphone drive control** - forward, reverse and in-place rotation left/right from the Dabble
  gamepad over Bluetooth.
- **Wide-area flame search** - flame sensor on a servo sweeps 0°-180° without turning the chassis.
- **Automatic nozzle aiming** - the nozzle servo is set to the sweep angle at which flame was found.
- **Automatic suppression** - relay-switched pump runs while flame is detected and stops when it clears.
- **Automatic resume** - scanning restarts after the flame is no longer detected.
- **Non-blocking sweep** - the scan is timed with `millis()` instead of `delay()`.
- **Documented electronics** - wiring diagram, schematic and PCB layout are included.

## System Architecture

![BLOK DIAGRAM](image-2.png)


## Hardware and Software Requirements

| Category | Requirement |
|----------|-------------|
| Microcontroller | ESP32 DevKit, 38-pin |
| Power | 2x 18650 Li-ion cells in a 2-slot series holder (7.4 V nominal, 8.4 V full) |
| Smartphone | Bluetooth-capable phone with the Dabble app (Gamepad module) |
| IDE | Arduino IDE with Espressif ESP32 board package |
| Libraries | `ESP32Servo`, `DabbleESP32` |
| Core API note | Drive sketch uses `ledcSetup()` / `ledcAttachPin()` (ESP32 Arduino core 2.x API) |


## Components and Specifications

| Component | Role | Specification stated in project report |
|-----------|------|----------------------------------------|
| ESP32 DevKit | Central controller | Dual-core Xtensa LX6, up to 240 MHz, 520 KB SRAM, Wi-Fi + Bluetooth |
| L298N module | Motor driver | Dual H-bridge, up to 2 A per channel |
| DC gearbox motors (x4) | Propulsion | Geared motors, 4WD chassis; rating not stated |
| IR flame sensor module | Flame detection | IR radiation (typ. 760-1100 nm); sensitivity pot |
| Micro servos (x2) | Sensor scan, nozzle aim | 0°-180° positioning by PWM; SG90-type shown in report |
| 5 V relay module | Pump switching | 1 channel, NO/COM contacts |
| 5 V DC water pump | Water delivery | Small centrifugal pump; model and flow rate not stated |
| 18650 Li-ion cells (x2) | Power source | 3.7 V nominal, 4.2 V full per cell |
| Chassis | Structure | 4WD, acrylic/plastic, universal mounting holes |

Pin assignments, wiring and schematic details are in
[`docs/technical-documentation.md`](docs/technical-documentation.md#4-electrical-connections).

## Working Principle

1. **Initialise** - pins are configured, both servos go to 90°, relay/pump are off, motors stop.
2. **Connect** - the ESP32 starts Bluetooth and waits for the Dabble app.
3. **Drive** - the operator moves the car with the gamepad D-pad.
4. **Scan** - Servo 1 sweeps the flame sensor between 0° and 180°, one degree every 20 ms.
5. **Detect** - a sensor reading below the threshold (2000 on the 12-bit ADC scale) means flame.
6. **Lock and aim** - the sweep stops, the angle is stored, and Servo 2 moves to that angle.
7. **Suppress** - the relay closes and the pump sprays while the flame is still detected.
8. **Recover** - when the flame is gone the pump stops and scanning resumes.

The full flowchart is in the
[technical documentation](docs/technical-documentation.md#61-designed-operating-sequence).

## Implementation Details

- **Detection logic** - the flame sensor is read with `analogRead()` on GPIO34. A lower reading means
  stronger infrared radiation; below 2000 is treated as flame.
- **Scan timing** - `scanServo()` advances the angle by 1° every 20 ms using `millis()`, giving a
  3.6 s one-way sweep without blocking the main loop.
- **Angle hand-off** - the angle at which flame is first seen is stored once (`targetLocked`) and used
  directly as the nozzle servo command.
- **Differential drive** - left and right motor groups are driven independently through the L298N.
  Rotation in place is obtained by running the two sides in opposite directions.
- **Motor PWM** - 8-bit PWM at 1 kHz on the L298N enable pins; the sketch drives at full duty (255).
- **Load switching** - the pump is switched by a relay so that the ESP32 only handles a logic signal.
  The sketch drives the relay input LOW to switch the pump on.


## Installation and Setup

1. Install the Arduino IDE and the Espressif ESP32 board package.
2. In Library Manager, install `ESP32Servo` and `DabbleESP32`.
3. Assemble the hardware following the wiring in
   [`docs/technical-documentation.md`](docs/technical-documentation.md#4-electrical-connections).
4. Select an ESP32 Dev Module-compatible board and upload the sketches in `software/`:
   - `software/drive_controller/drive_controller.ino` - Dabble drive control
   - `software/fire_response/fire_response.ino` - flame scan, nozzle aiming, pump control
5. Install the Dabble app on the smartphone.

## How to Run

1. Switch on the battery pack.
2. Open Dabble, connect to the Bluetooth device `MyBluetoothCar`, and open the **Gamepad** module.
3. Drive with the D-pad: Up = forward, Down = reverse, Left/Right = rotate in place. Releasing all
   buttons stops the motors.
4. For the fire response, place a small flame inside the sweep field, within 20 cm of the sensor.
   The robot stops the sweep, aims the nozzle and sprays until the flame is no longer detected.
5. Open the serial monitor at 115200 baud to read the live `Flame Value` when tuning the threshold.

**Safety.** Use only small, supervised flames in a clear area. This is a demonstration prototype,
not a certified fire-protection device.

## Testing and Results

All tests used a candle as the flame source. Full procedures and raw data are in the
[technical documentation](docs/technical-documentation.md#8-testing-methodology) and `results/`.

| Test | Result |
|------|--------|
| Dabble drive commands (forward, reverse, left, right) | 4 of 4 executed correctly |
| Flame detection range (12-22 cm, 2 cm steps) | Detected at 12-20 cm; not detected at 22 cm |
| Servo scan (0°-180°, repeat, stop on flame, resume) | All four checks passed |
| Nozzle servo vs. flame angle (30°, 60°, 90°, 120°, 160°) | Servo angle equal to flame angle at all five |
| Suppression trials (n = 7) | Flame detected 7/7, pump active 7/7 |
| Mean detection time | 2.6 s (range 1.0-4.6 s) |
| Mean suppression time | 0.9 s (range 0.7-1.2 s) |

The sample is small (7 trials) and test conditions were not fully recorded, so the 100 % success
figure should be read as a prototype-level functional check, not a performance guarantee.

## Limitations

- Effective detection distance in testing was 20 cm; the robot must be driven close to the flame.
- Driving is manual only; there is no obstacle avoidance or autonomous navigation.
- Communication is Bluetooth only; there is no Wi-Fi link, internet connectivity or remote monitoring.
- One flame sensor gives direction only (sweep angle), not distance.
- Motors run at fixed full PWM duty; there is no speed control from the gamepad.
- Tests used a candle only; larger or different fires were not tested.
- Firmware is split into two sketches with inconsistent pin assignments (see Implementation Details).

## Future Improvements

From the project report:

- Obstacle-avoidance sensors and automatic navigation.
- Wi-Fi or other long-range communication with real-time monitoring.
- A pump with higher pressure and spray range.
- More precise nozzle-aiming mechanism.
- A more sensitive flame sensor, or combination with other sensors or a camera, to extend range.

Engineering suggestions:

- Merge the firmware into one sketch with a single, documented pin map.
- Add speed control and flame-signal filtering (hysteresis or debounce).
- Return the nozzle servo to 90° after suppression, as in the designed flowchart.
- Log sensor and timing data to support quantitative evaluation.


