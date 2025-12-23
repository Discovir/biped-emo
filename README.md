# esp32-biped-core

A minimal ESP32-based biped robot control core focused on servo calibration,
posture control, and quasi-static walking gaits.

This repository documents the complete journey from hardware wiring to
servo calibration and the robot’s first stable steps.

---

## Hardware Overview

* Controller: ESP32 Dev Board
* Actuators: 4x hobby servos

  * Left Hip (rotate)
  * Left Knee (lift)
  * Right Hip (rotate)
  * Right Knee (lift)
* Sensors:

  * MPU6050 (IMU, optional for balance and state detection)
* Display:

  * 0.96" OLED (I2C)
* Power:

  * LiPo battery (drone battery)
  * Buck converter (5V for ESP32, 5–6V for servos)

---

## Power Architecture

Servos are powered from a dedicated high-current supply.
The ESP32, MPU6050, and OLED are powered from the ESP32 onboard 3.3V regulator.

All grounds are connected together (common ground).

---

## Wiring Diagram

### Power Wiring

```
LiPo Battery
   |
   +--> Buck (5–6V) --> Servo V+
   |
   +--> Buck (5V) --> ESP32 5V / VIN

GND (COMMON):
- ESP32 GND
- Servo GND
- MPU6050 GND
- OLED GND
```

---

### I2C Bus (Shared)

```
ESP32 GPIO 21  --> SDA --> OLED SDA + MPU6050 SDA
ESP32 GPIO 22  --> SCL --> OLED SCL + MPU6050 SCL
```

---

### Servo Signal Wiring

```
ESP32 GPIO 13 --> Left Hip Servo
ESP32 GPIO 14 --> Left Knee Servo
ESP32 GPIO 16 --> Right Hip Servo
ESP32 GPIO 17 --> Right Knee Servo
```

Servo power is not supplied by the ESP32.

---

## Software Setup

### Requirements

* Arduino IDE 2.x
* ESP32 Arduino Core v3.x
* Python 3.8 or newer
* pyserial (for calibration UI)

Install pyserial:

```
pip install pyserial
```

---

## Servo Test Firmware (ESP32)

Used to verify wiring, PWM output, and external power stability.

Purpose:

* Confirms LEDC hardware PWM operation
* Sets all servos to known angles
* Verifies that servos are not powered from ESP32

---

## Servo Calibration (Desktop UI)

Servo calibration is performed using a local Python UI over USB serial.
This allows real-time continuous control without WiFi latency.

### Calibration Workflow

1. Upload ESP32 calibration firmware
2. Close Arduino Serial Monitor
3. Connect ESP32 via USB
4. Run Python calibration UI
5. Adjust sliders to find true neutral angles
6. Record angles for gait design

---

## Calibration UI (Python)

* Real-time sliders
* Instant servo response
* USB-only (no WiFi)
* No Enter key or blocking input

Expected serial command format:

```
S<servo_id>:<angle>
Example:
S0:95
```

---

## Neutral Pose

Each robot is mechanically unique.
Do not assume 90 degrees is neutral.

Example calibrated values:

```
Left Hip   : 74
Left Knee  : 119
Right Hip  : 94
Right Knee : 134
```

These values form the reference posture for all motion and walking logic.

---

## Walking Strategy

The robot uses a quasi-static shuffle gait:

* One leg lifted at a time
* Small hip swing angles
* Slow, interpolated motion
* No dynamic balancing

Walking is implemented as a sequence of phases:

1. Lift knee
2. Swing hip
3. Place foot
4. Recenter body

This approach is stable for a 4-servo biped without ankle or tilt joints.

---



## Roadmap

* Smooth interpolation engine
* Forward and backward walking
* Turn-in-place gait
* MPU-based fall detection
* Calibration data stored in flash
* OLED status and debug display

---

## Disclaimer

This project prioritizes learning, documentation, and mechanical understanding.
It is not optimized for speed, payload, or commercial use.
