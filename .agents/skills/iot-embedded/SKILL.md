---
name: iot-embedded
description: >-
  Use this skill when working on Arduino or ESP8266 firmware in
  External/MultiSensor/ or reviewing ESP8266 build settings in
  External/GenericModule/.
---

# IoT Embedded Firmware (Arduino / MultiSensor & ESP8266)

Embedded source code in this repository lives under `External/MultiSensor/` (Arduino C/C++ sketch and headers), alongside compiled ESP8266 build artifacts and VS Code Arduino settings in `External/GenericModule/`.

## Firmware Files & Hardware Mapping

- **Primary sketch**: [External/MultiSensor/MultiSensor.ino](file:///home/hristo/dev/MyHome/External/MultiSensor/MultiSensor.ino)
- **Sensor & LED logic**: [External/MultiSensor/MultiSensor.h](file:///home/hristo/dev/MyHome/External/MultiSensor/MultiSensor.h)
  - Motion (PIR): digital pin `4` (`INPUT`)
  - Temperature & Humidity (DHT11): digital pin `5` via bundled [DHT.h](file:///home/hristo/dev/MyHome/External/MultiSensor/src/DHT.h) / [DHT.cpp](file:///home/hristo/dev/MyHome/External/MultiSensor/src/DHT.cpp)
  - Gas / Smoke: analog pin `A0`
  - Ambient Lighting: analog pin `A1` (inverted `1.0f - analogRead(A1) / 1024`)
  - RGB LED strip/indicator: PWM pins `9`, `10`, `11` with 3-second fade-in/fade-out driven by motion when lighting is below `ledLightingThreshold`.
- **Persistent Settings**: [External/MultiSensor/Settings.h](file:///home/hristo/dev/MyHome/External/MultiSensor/Settings.h)
  - Stores `ledLightingThreshold` (float, default `0.15f`), `ledONDuration` (int ms, default `30000`), and `ledColor` (3 bytes RGB, default `255,255,255`) in `EEPROM` starting at `0x00`.
- **ESP8266 VS Code Arduino Config**: [External/GenericModule/.vscode/arduino.json](file:///home/hristo/dev/MyHome/External/GenericModule/.vscode/arduino.json) targets `esp8266:esp8266:d1_mini` (`sketch: "GenericModule.ino"`, `output: "bin"`; note only `bin/` and `.vscode/` remain in `External/GenericModule/`).

## Serial Protocol (`MultiSensor.ino`)

- Runs at `9600` baud with a `100 ms` loop interval.
- **Commands read from `Serial`**:
  - `getdata`: emits a JSON-style array of `{name, value, aggrType, desc}` objects for `Motion`, `Temperature`, `Humidity`, `Smoke`, and `Lighting`.
  - `setsetting`: reads two subsequent strings (`name`, `value`) and updates `LedLightingThreshold`, `LedONDuration`, or `LedColor` (packed `ulong` RGB) in EEPROM.
- Motion state transitions (`motion && !prevMotion` / `!motion && prevMotion`) are pushed immediately over `Serial`.

## Conventions & Verification

- Keep `EEPROM` struct offsets in `Settings.h` non-overlapping if adding new persisted fields, and guard uninitialized EEPROM (`0xFF`) reads before `EEPROM.get`.
- Keep `millis()` rollover-safe delta arithmetic (`millis() - timer < interval`) as used in `MultiSensor.ino` and `updateLED()`.
- If modifying `External/MultiSensor/`, verify compilation with Arduino CLI / Arduino IDE targeting the configured board before flashing.
