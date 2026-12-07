# Purrgasus

A fixed-wing UAV built from scratch: flight-controller firmware, radio protocol,
ground station, PCB and airframe.

It's a personal project for learning embedded C++, real-time systems, control and
aircraft design by building the whole thing myself, from the peripheral drivers
up to the foam wings.

The flight software and the ground station work on the bench, and the airframe
is being built. It hasn't flown yet.

<p align="center"><img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/hero.png" alt="Purrgasus render, lit from below by a hot-wire" width="100%"></p>

## The plane

| | |
|---|---|
| Layout | Pusher, high wing, V-tail |
| Span / wing area | 1500 mm / 33 dm² (aspect ratio 6.8) |
| Fuselage | 1310 mm, foam body with 3D-printed electronics bay, canopy and wing mounts |
| Wing | Hot-wire-cut foam, tapered, SD7062 airfoil, 266 mm root chord |
| All-up weight | ~1.3 to 1.45 kg (wing loading ~43 g/dm², stall ~7.7 m/s) |
| Power | 4S 5000 mAh LiPo, T-Motor MN4010, 15" prop |
| Control surfaces | 2 ailerons + 2 ruddervators (MG90S servos) |

I worked out the sizing, CG and tail volume by hand and checked them against a
small aero model of the whole aircraft.

<p align="center">
  <img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/rear.jpg" alt="Rear three-quarter view: pusher prop, V-tail and printed tail section" width="49%">
  <img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/side.jpg" alt="Side profile: foam fuselage with printed canopy, e-bay, wing saddle and tail" width="49%">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/top.jpg" alt="Plan view: tapered wing, ailerons and V-tail" width="60%">
</p>

## System overview

```mermaid
flowchart LR
    subgraph GS["Ground"]
        APP["Ground station<br/>Qt 6 · macOS"]
        PAD["DualSense"]
        BR["Bridge<br/>STM32F411 + NRF24"]
        PAD --> APP
        APP <-->|USB CDC · COBS| BR
    end

    BR <-.->|NRF24L01 · 32-byte packets| RF

    subgraph AC["Aircraft"]
        RF["NRF24L01+"]
        FC["Flight controller<br/>STM32F411 · FreeRTOS"]
        IMU["MPU6500"]
        FL["W25Q64 flash"]
        OUT["Servos + ESC"]
        RF <-->|SPI| FC
        IMU -->|I²C| FC
        FL <-->|SPI| FC
        FC -->|PWM| OUT
    end
```

The aircraft stabilises itself without the ground link; the radio carries
telemetry, commands and pilot sticks.

## Repositories

| Repo | What it is | Stack |
|---|---|---|
| [flight-controller](https://github.com/Purrgasus/flight-controller) | Aircraft firmware, ground-bridge firmware and bench tests, all from one CMake build | C++20 · FreeRTOS · libopencm3 · STM32F411 |
| [uav-protocol](https://github.com/Purrgasus/uav-protocol) | The shared radio protocol, header-only | C++20 · GoogleTest |
| [ground-station](https://github.com/Purrgasus/ground-station) | Desktop app for telemetry, tuning, logs and pilot input | C++23 · Qt 6 |

### flight-controller

- FreeRTOS tasks for the sensor, control, outputs, radio, blackbox logger,
  battery, heartbeat and debug.
- Manual and Stabilize modes: PID loops plus a surface mixer.
- Outputs are safety-gated. Arming requires the aircraft to be level, the
  throttle down and the battery OK.
- Config stored in flash: PID gains, servo reversing, IMU mounting rotation and
  level trim.
- Blackbox flight logs on SPI flash, downloadable over the radio.
- Three build images: `uav` (aircraft), `bridge` (ground radio ↔ USB) and
  `bench` (single hardware tests such as the servo sweep and ESC calibration).

### uav-protocol

- Fixed 32-byte packets that match the NRF24 payload: seq, type, length, up to
  27 bytes of payload and a CRC16-CCITT.
- Packet types: heartbeat, ACK/NACK, commands, 50 Hz stick input, telemetry,
  status and log data.
- Uplink rides on NRF24 ACK payloads. Over USB the packets are COBS-framed.
- Commands return explicit reason codes, such as `NOT_LEVEL`, `THROTTLE_UP` and
  `LOW_BATTERY`.

### ground-station

- Artificial horizon, readouts, live plots, an outputs panel, an event log and
  alerts.
- Tuning page for PIDs, servo directions and saving to flash.
- DualSense input through the macOS GameController framework.
- Pre-flight checklist, IMU setup, log download and a link-quality chart.
- A simulated aircraft for working without hardware.

## Where it's going

Next I'm planning a camera module that tracks up to three objects at once,
estimates a moving target's speed and zooms in on whichever one I pick. None of
it is built yet. It's the groundwork for autonomous flight, where the plane
decides on its own which target to follow.

## Progress

- [x] Telemetry over radio and ground bridge
- [x] Two-way link: commands, heartbeat, uplink quality
- [x] Servo/ESC outputs with safety gating, verified on hardware
- [x] DualSense sticks, Manual and Stabilize modes
- [x] Per-servo reversing
- [x] Blackbox logs, IMU mounting, level trim, pre-flight checklist
- [ ] V-tail mixing
- [ ] Custom flight-controller PCB (KiCad design in progress)
- [ ] ESC calibration and battery voltage divider
- [ ] Airframe build and CG check
- [ ] First flight
- [ ] Camera module: track up to three objects, estimate target speed, zoom on a chosen object
- [ ] Later: autopilot modes, autonomous target selection, JSBSim simulation

## Safety

This is an experimental aircraft, not a certified flight-control system. Testing
goes from bench tests with the prop removed to simulation and then supervised
flights.
