# Technical Documentation

ESP32 Fire Fighting Robot Car - hardware, firmware, test methodology and results.

## Contents

1. [Scope and Evidence Conventions](#1-scope-and-evidence-conventions)
2. [System Architecture](#2-system-architecture)
3. [Hardware Configuration](#3-hardware-configuration)
4. [Electrical Connections](#4-electrical-connections)
5. [Software Architecture](#5-software-architecture)
6. [Algorithms and Control Logic](#6-algorithms-and-control-logic)
7. [Implementation Process](#7-implementation-process)
8. [Testing Methodology](#8-testing-methodology)
9. [Experimental Results](#9-experimental-results)
10. [Technical Analysis](#10-technical-analysis)
11. [Engineering Considerations and Troubleshooting](#11-engineering-considerations-and-troubleshooting)
12. [Known Issues and Open Items](#12-known-issues-and-open-items)
13. [Firmware Source Index and References](#13-firmware-source-index-and-references)

## 1. Scope and Evidence Conventions

This document describes a student prototype built for a university Robotics course. It is based on the
project report, the wiring diagram, schematic, PCB layout, flowchart, firmware listings and test tables
produced by the team.

| Tag | Meaning |
|-----|---------|
| (Report) | Stated in the original project report |
| (Derived) | Calculated by the documentation author from report data or firmware parameters |
| (Note) | Engineering observation added during documentation review; not tested on the prototype |
| [NEEDS INFORMATION] | Not available in the source material; to be confirmed by the team |

Terminology: *fire-response* refers to the flame sensor, two servos, relay and pump. *Drive* refers to
the Dabble-controlled L298N and four DC gearbox motors.

## 2. System Architecture

### 2.1 Functional blocks

```mermaid
flowchart LR
    subgraph Operator
        PHONE["Smartphone<br/>Dabble gamepad"]
    end
    subgraph Controller
        ESP["ESP32"]
    end
    subgraph Drive
        DRV["L298N"] --> MOT["4x DC gearbox motors"]
    end
    subgraph FireResponse["Fire response"]
        FLAME["IR flame sensor"]
        S1["Servo 1: scan"]
        S2["Servo 2: nozzle"]
        RLY["Relay"] --> PUMP["Water pump"]
    end
    PHONE -- Bluetooth --> ESP
    ESP -- "PWM + direction" --> DRV
    FLAME -- "analog" --> ESP
    ESP -- "PWM" --> S1
    ESP -- "PWM" --> S2
    ESP -- "digital" --> RLY
```

> [NEEDS INFORMATION] The report describes a single ESP32 (Report sections 1.2, 2.5, 3.1, 3.3). The
> appendix contains two independent sketches whose GPIO assignments overlap (section 4.4), and the
> schematic section shows two separate wiring diagrams. Either the final firmware merges both sketches
> (not included in the report) or two ESP32 boards were used. This diagram shows the logical view only.

### 2.2 Subsystems and interfaces

| Subsystem | Function | Main components |
|-----------|----------|-----------------|
| Operator interface | Manual drive commands | Smartphone, Dabble Gamepad module |
| Controller | Command handling, sensing, actuation logic | ESP32 |
| Drive | Differential drive of four wheels | L298N, 4 DC gearbox motors, 4WD chassis |
| Detection | Flame search over 0°-180° | IR flame sensor on Servo 1 |
| Suppression | Aim and spray | Servo 2 + nozzle, relay, 5 V pump |
| Power | Energy source | 2x 18650 Li-ion, 2-slot series holder |

| Interface | Direction | Signal type | Endpoint |
|-----------|-----------|-------------|----------|
| Smartphone link | Phone to ESP32 | Bluetooth (Dabble) | Gamepad buttons |
| Flame sensor | Sensor to ESP32 | Analog level, 12-bit ADC | GPIO34 |
| Motor control | ESP32 to L298N | 2 direction pins + 1 PWM enable per side | See 4.3 |
| Servo 1, Servo 2 | ESP32 to servos | PWM | See 4.1 |
| Relay | ESP32 to relay | Digital level | See 4.1 |

### 2.3 Design rationale (Report, sections 2.2-2.8)

- **Two servos.** Sweeping the sensor with Servo 1 searches an arc without rotating the chassis, which
  the report cites as saving battery energy. Servo 2 aims the spray at the detected bearing instead of
  spraying in one fixed direction.
- **Relay for the pump.** The pump is an inductive DC load. A relay separates the pump current path
  from the ESP32 GPIO, which only drives the relay input.
- **L298N driver.** ESP32 pins cannot supply motor current. The L298N supplies up to 2 A per channel
  and takes PWM and direction signals from the ESP32.
- **ESP32 controller.** ADC, PWM and Bluetooth are available on one SoC, so no separate Bluetooth module
  is required.
- **2S 18650 pack.** Two cells in series give 7.4 V nominal (8.4 V full) for the driver and motors.

## 3. Hardware Configuration

| Item | Qty | Details | Source |
|------|-----|---------|--------|
| ESP32 DevKit, 38-pin | 1 [^1] | Dual-core Xtensa LX6, up to 240 MHz, 520 KB SRAM | Report 2.5 |
| L298N motor driver | 1 | Dual H-bridge, up to 2 A per channel | Report 2.8 |
| DC gearbox motor | 4 | 2 per side; voltage/torque not stated | Report 2.8, Fig. 3.1 |
| 4WD acrylic chassis | 1 | Mounting holes for boards and servo brackets | Report 2.11 |
| IR flame sensor module | 1 | 760-1100 nm band (typical); DO/AO; sensitivity pot | Report 2.4 |
| Micro servo | 2 | 0°-180°; SG90-type shown | Report 2.3 |
| Relay module 5 V | 1 | 1 channel; COM / NO / NC | Report 2.6 |
| DC water pump 5 V | 1 | Centrifugal type; model and flow not stated | Report 2.2 |
| 18650 Li-ion cell | 2 | 3.7 V nominal, 4.2 V full | Report 2.7 |
| 18650 holder, 2-slot | 1 | Series connection, 7.4-8.4 V | Report 2.9 |
| Jumper wires, PCB layout | - | Prototype wiring; PCB layout designed | Report 2.10, 3.2 |

[^1]: One or two boards: see the note in section 2.1.

Mechanical guidance (Report, general): place the pump low or next to the tank to avoid air locks, and
keep the battery holder low and central for a stable centre of gravity. Actual placement, tank volume,
hose diameter and chassis dimensions of the prototype are [NEEDS INFORMATION].

## 4. Electrical Connections

Diagram files: `hardware/schematics/drive-wiring-diagram.png`,
`hardware/schematics/fire-response-schematic.png`, `hardware/pcb/pcb-layout.png`.

### 4.1 Fire-response module pin-out (Report, section 3.2)

| Device | Device pin | ESP32 / supply connection |
|--------|-----------|---------------------------|
| Flame sensor | VCC | 5 V |
| Flame sensor | GND | GND |
| Flame sensor | SIG | GPIO34 |
| Relay module | VCC | 5 V |
| Relay module | GND | GND |
| Relay module | IN | GPIO19 |
| Servo 1 (scan) | VCC / GND | 5 V / GND |
| Servo 1 (scan) | PWM | GPIO15 |
| Servo 2 (nozzle) | VCC / GND | 5 V / GND |
| Servo 2 (nozzle) | PWM | GPIO16 |

### 4.2 Pump power path (Report, section 3.2)

```text
Supply (+)  ->  Relay COM
Relay NO    ->  Pump (+)
Pump (-)    ->  GND / Supply (-)
```

The pump is off while the relay coil is not energised (normally-open contact).

### 4.3 Drive module pin map (from the drive sketch, Report appendix)

| Function | GPIO | Notes |
|----------|------|-------|
| Right motors enable (PWM) | 22 | LEDC channel 4, 1 kHz, 8-bit |
| Right motors IN1 / IN2 | 16 / 17 | Direction |
| Left motors enable (PWM) | 23 | LEDC channel 5, 1 kHz, 8-bit |
| Left motors IN1 / IN2 | 18 / 19 | Direction |

### 4.4 Pin assignment comparison

| Signal | Schematic (4.1) | Fire-response sketch | Drive sketch |
|--------|-----------------|----------------------|--------------|
| Flame sensor SIG | 34 | 34 | - |
| Relay IN | 19 | 23 | - |
| Servo 1 (scan) | 15 | 19 | - |
| Servo 2 (nozzle) | 16 | 18 | - |
| Right enable / IN1 / IN2 | - | - | 22 / 16 / 17 |
| Left enable / IN1 / IN2 | - | - | 23 / 18 / 19 |

(Derived) Only the flame-sensor pin agrees between the schematic and the fire-response sketch. If both
sketches ran on one ESP32, GPIO 18, 19 and 23 would be assigned twice. The schematic would also overlap
the drive sketch on GPIO 16 (Servo 2 vs. right IN1) and GPIO 19 (relay IN vs. left IN2).

[NEEDS INFORMATION] Pin map actually wired on the prototype.

### 4.5 Electrical review notes

- (Note) **Sensor output level.** The flame sensor is powered from 5 V (4.1) and its signal goes to
  GPIO34. ESP32 GPIOs are 3.3 V devices and are not 5 V tolerant. Verify the module output swing; if it
  can exceed 3.3 V, power the module from 3.3 V or add a divider.
- (Note) **Pump back-EMF.** The relay-module flyback diode protects the relay coil. A diode across the
  pump terminals is the usual protection for pump switching transients.
- (Note) **5 V rail.** The source of the 5 V rail (L298N regulator, buck converter or other), and
  whether servos, relay and pump share it, is not documented. Servo and pump current peaks can disturb
  a shared rail. [NEEDS INFORMATION]
- (Note) **Battery label.** The block diagram in the report labels the battery "2,4 volt", which does
  not match the 2x 18650 series pack (7.4-8.4 V). Treated here as a labelling error.

## 5. Software Architecture

### 5.1 Overview

| Sketch | Purpose | Libraries |
|--------|---------|-----------|
| `drive_controller` | Read Dabble gamepad, drive motors via L298N | `DabbleESP32` |
| `fire_response` | Scan, detect flame, aim nozzle, switch pump | `ESP32Servo` |

Both sketches are bare-metal Arduino programs (`setup()` / `loop()`) with no RTOS tasks. The scan uses
`millis()` timing, so the main loop is never blocked by a delay.

### 5.2 `fire_response` parameters

| Name | Value | Meaning |
|------|-------|---------|
| `FLAME_SENSOR` | GPIO34 | Analog input |
| `RELAY_PIN` | GPIO23 | Relay control output |
| Servo 1 / Servo 2 pins | GPIO19 / GPIO18 | `servoScan` / `servoFollow` |
| `FLAME_THRESHOLD` | 2000 | Reading below this means flame |
| `scanDelay` | 20 ms | Time between 1° scan steps |
| `scanAngle` | 0-180 | Current sweep angle |
| `targetLocked` | bool | True after the flame angle has been sent to Servo 2 |

Functions: `setup()` configures pins, relay and servos (both to 90°); `loop()` reads the sensor and
applies the detection logic; `scanServo()` advances the sweep and reverses at 0° and 180°.

### 5.3 `drive_controller` parameters

| Name | Value | Meaning |
|------|-------|---------|
| Bluetooth name | `MyBluetoothCar` | Passed to `Dabble.begin()` |
| `MAX_MOTOR_SPEED` | 255 | Full duty on 8-bit PWM |
| `PWMFreq` / `PWMResolution` | 1000 Hz / 8 bit | LEDC settings |

`rotateMotor(right, left)` sets direction pins from the sign of each speed and writes `abs(speed)` to
the PWM channel. `loop()` calls `Dabble.processInput()` and maps the D-pad as follows:

| Button | Right motors | Left motors | Resulting motion |
|--------|--------------|-------------|------------------|
| Up | +255 | +255 | Forward |
| Down | -255 | -255 | Reverse |
| Left | +255 | -255 | Rotate left in place |
| Right | -255 | +255 | Rotate right in place |
| None | 0 | 0 | Stop |

## 6. Algorithms and Control Logic

### 6.1 Designed operating sequence

Redrawn from the flowchart in the report (Fig. 3.1).

```mermaid
flowchart TD
    A([Start]) --> B["Initialise pins<br/>Servos to 90 deg<br/>Relay and pump off"]
    B --> C["Connect to Dabble"]
    C --> D["Operator drives robot<br/>from Dabble gamepad"]
    D --> E["Servo 1 sweeps flame sensor<br/>0 to 180 deg"]
    E --> F{"Flame detected?"}
    F -- No --> E
    F -- Yes --> G["Store sweep angle<br/>Stop Servo 1"]
    G --> H["Servo 2 moves to stored angle"]
    H --> I["Relay on, pump on"]
    I --> J{"Flame still detected?"}
    J -- Yes --> I
    J -- No --> K["Relay off, pump off"]
    K --> L["Servo 2 returns to 90 deg"]
    L --> E
```

### 6.2 Implemented fire-response logic

```mermaid
stateDiagram-v2
    [*] --> Scanning
    Scanning --> Suppressing : reading below threshold
    Suppressing --> Scanning : reading at or above threshold
```

```text
loop():
    value = analogRead(FLAME_SENSOR)
    if value < FLAME_THRESHOLD:                 # flame present
        relay_input = LOW                       # pump on (active-low relay module)
        if not targetLocked:
            targetAngle = scanAngle
            servoFollow.write(targetAngle)      # aim nozzle once
            targetLocked = true
        servoScan.write(scanAngle)              # hold sweep
    else:                                       # no flame
        relay_input = HIGH                      # pump off
        targetLocked = false
        scanServo()                             # continue sweep, non-blocking

scanServo():
    every scanDelay ms:
        scanAngle += 1 if moving_right else -1
        reverse direction at 0 and 180
        servoScan.write(scanAngle)
```

### 6.3 Quantitative relations (Derived)

Sweep timing from `scanDelay = 20 ms` and 1° per step:

```text
angular rate     = 1 deg / 20 ms          = 50 deg/s
one-way sweep    = 180 deg / 50 deg/s     = 3.6 s
round trip       = 2 x 3.6 s              = 7.2 s
```

Detection threshold on the 12-bit ADC scale (0-4095): 2000 is about 49 % of full scale. A reading
below it indicates stronger infrared radiation (Report 2.4).

### 6.4 Designed behaviour vs. implemented firmware

| Behaviour | Report / flowchart | Firmware listing |
|-----------|--------------------|------------------|
| Relay at start-up | Relay off, pump off | `setup()` writes LOW; the loop uses LOW as "relay on" |
| Nozzle servo after fire out | Returns to 90° | Not returned; stays at last angle |
| Manual drive and scan together | One system | Two separate sketches |
| Relay polarity | Not stated | Active-low (LOW = pump on) |

[NEEDS INFORMATION] Whether the sketches in the appendix are the exact versions used in the tests.

## 7. Implementation Process

The sequence below follows the structure of the project report. Dates and iteration history were not
recorded and are [NEEDS INFORMATION].

1. Requirements and literature review (ESP32, flame sensing, servo control, relay switching).
2. Component selection and mechanical assembly on a 4WD chassis.
3. System design: block diagram, flowchart, wiring diagram, schematic and PCB layout.
4. Firmware: Dabble drive controller; flame scan, aim and pump logic.
5. Integration of drive, sensing, aiming and suppression.
6. Functional testing (section 8) and discussion of results.

## 8. Testing Methodology

| ID | Objective | Variable | Observation |
|----|-----------|----------|-------------|
| T1 | ESP32 executes Dabble commands | Command: forward, reverse, right, left | Robot response |
| T2 | Flame detection range | Candle distance 12-22 cm, 2 cm steps | Detected yes/no |
| T3 | Servo scan behaviour | Flame absent / present | Sweep, repeat, stop, resume |
| T4 | Nozzle servo accuracy | Flame at 30°, 60°, 90°, 120°, 160° | Final servo angle |
| T5 | Automatic suppression | Robot driven to flame, 7 trials | Detection, pump, times |
| T6 | Overall performance | Aggregate of T5 | Success rates, mean times |

Common method (Report 4.2): start the system, apply the flame source, observe the response and record
the outcome. Flame source for T2: candle. Flame source for T5: [NEEDS INFORMATION] (procedure text is
incomplete in the report).

Not recorded in the report: ambient light, sensor sensitivity setting, trials per distance, how times
were measured, how servo angle was compared, water volume and spray distance, Bluetooth range.

## 9. Experimental Results

### 9.1 T1 - Dabble connection and drive commands

| Command | Result |
|---------|--------|
| Forward | Pass |
| Reverse | Pass |
| Right | Pass |
| Left | Pass |

The stop command is not listed in the test table.

### 9.2 T2 - Flame detection range

| Distance (cm) | 12 | 14 | 16 | 18 | 20 | 22 |
|---------------|----|----|----|----|----|----|
| Detected | Yes | Yes | Yes | Yes | Yes | No |

### 9.3 T3 - Servo scanning

| Parameter | Result |
|-----------|--------|
| Sweep 0°-180° | Pass |
| Repeated sweep | Pass |
| Stops when flame detected | Pass |
| Resumes scanning after flame out | Pass |

### 9.4 T4 - Nozzle servo angle

| Flame angle (°) | 30 | 60 | 90 | 120 | 160 |
|-----------------|----|----|----|-----|-----|
| Servo angle (°) | 30 | 60 | 90 | 120 | 160 |
| Match | Yes | Yes | Yes | Yes | Yes |

### 9.5 T5 - Suppression trials

| Trial | Flame detected | Pump active | Detection time (s) | Suppression time (s) |
|-------|----------------|-------------|--------------------|----------------------|
| 1 | Yes | Yes | 1.2 | 0.8 |
| 2 | Yes | Yes | 3.4 | 1.0 |
| 3 | Yes | Yes | 2.0 | 0.7 |
| 4 | Yes | Yes | 4.6 | 1.2 |
| 5 | Yes | Yes | 1.0 | 0.9 |
| 6 | Yes | Yes | 3.5 | 1.2 |
| 7 | Yes | Yes | 2.7 | 0.8 |

### 9.6 T6 - Overall (Report) with statistics (Derived)

| Parameter | Value |
|-----------|-------|
| Detection success | 7/7 (100 %) |
| Suppression success | 7/7 (100 %) |
| Detection time, mean / SD / range | 2.6 s / 1.3 s / 1.0-4.6 s |
| Suppression time, mean / SD / range | 0.9 s / 0.2 s / 0.7-1.2 s |

SD is the sample standard deviation (n = 7).

## 10. Technical Analysis

- **Detection range.** Detection held up to 20 cm and failed at 22 cm. The 20-22 cm interval was not
  resolved, and no distance below 12 cm was tested. The report attributes the limit to falling
  infrared intensity with distance (Report 4.3).
- **Detection time is dominated by the sweep (Derived).** With a 7.2 s round-trip sweep, the time to
  find a flame depends on where it lies relative to the sweep position at the start. The observed
  1.0-4.6 s spread is consistent with this; the report gives the same explanation.
- **Suppression time.** Suppression took 0.7-1.2 s per trial. The start and stop events for this
  measurement are not defined in the report.
- **Success rate has wide uncertainty (Derived).** Seven successes in seven trials is consistent with a
  true success rate as low as about 59 % (exact 95 % confidence interval, two-sided). More trials under
  varied conditions are needed for a performance claim.
- **Nozzle angle test (Derived).** In the firmware the nozzle servo is commanded with the stored sweep
  angle, so equal angles in T4 confirm command consistency. They do not measure physical alignment of
  the water jet with the flame, which also depends on sensor-to-nozzle offset and servo mounting.
- **Sample size and conditions.** All results come from one build, a candle flame, and unrecorded
  ambient conditions.

## 11. Engineering Considerations and Troubleshooting

Considerations stated in the report (Chapter 2):

- Hose diameter affects the pump: too narrow raises motor load, too wide lowers spray pressure.
- Mount the pump low or next to the tank to avoid air locks.
- Do not discharge 18650 cells below their lower voltage limit (deep discharge damages them).
- Secure jumper wires with ties or sleeves to avoid disconnection from vibration and impact.
- Adjust the flame-sensor potentiometer to reduce interference from ambient light.

Diagnostic guide (Derived from firmware review):

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Pump runs at power-up | Active-low relay and LOW written in `setup()` | Write HIGH at start-up |
| Flame never detected | Threshold, sensitivity, wiring | Read `Flame Value` on serial monitor |
| Constant false detection | Ambient IR, threshold too high | Lower threshold, shield sensor |
| Servos or ESP32 reset when pump starts | Shared supply sag | Separate or stiffen the 5 V rail |
| Nozzle misses flame | Sensor-nozzle offset, servo mounting | Calibrate angle offset |
| No Bluetooth device appears | Sketch not running, wrong name | Look for `MyBluetoothCar` |

[NEEDS INFORMATION] Problems actually encountered and solved during construction.

## 12. Known Issues and Open Items

| ID | Issue | Recommended action |
|----|-------|--------------------|
| K1 | Two sketches, overlapping pins, one controller described | Merge firmware, one pin map |
| K2 | Schematic pins differ from fire-response sketch | Update schematic or sketch to match |
| K3 | Relay level at start-up | Write HIGH in `setup()` for active-low relay |
| K4 | Nozzle servo not returned to 90° | Add reset when flame clears |
| K5 | Servo angle test does not measure jet alignment | Measure impact point vs. flame |
| K6 | Sensor output may exceed 3.3 V | Verify level; divider or 3.3 V supply |
| K7 | `ledcSetup()` API is core 2.x only | Pin core version or port to core 3.x |
| K8 | 5 V rail and pump supply undocumented | Document power tree |

## 13. Firmware Source Index and References

Firmware listings are in the original report appendix: flame scan and pump sketch (appendix pp. 33-35),
Dabble drive controller sketch (appendix pp. 35-38). Repository paths:

- `software/fire_response/fire_response.ino`
- `software/drive_controller/drive_controller.ino`

Selected references from the report bibliography:

- Espressif Systems, *ESP32 Series Datasheet*, 2023.
- Fraden, J., *Handbook of Modern Sensors: Physics, Designs, and Applications*, Springer, 2010.
- Safrianti, E., Amri, R., Budiman, S., "Prototype Robot Pemadam Api Beroda Menggunakan Teknik
  Navigasi Wall Follower", Jurnal Rekayasa Elektrika 10(2), 83-91, 2012.
- Sari, N. P., et al., "Design and Implementation of Fire Fighting Robot with Flame Sensor and
  Ultrasonic Sensor", Journal of Robotics and Control, 2021.
