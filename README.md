# EV Vehicle Control Unit (VCU) and Instrument Cluster over CAN Bus

A scaled-down electric vehicle simulation with two ECUs connected by a CAN Bus.

- **STM32 ECU node** reads driver inputs, drives the motor and measures the battery.
- **Raspberry Pi 4 VCU** runs the vehicle state machine, fault handling and OBD-II-style diagnostics.
- **Qt/QML instrument cluster (IPC)** shows the vehicle status in real time on a 7-inch touch display.

> Capstone project at Ho Chi Minh City University of Technology and Engineering (HCMUTE), 2026. Team of 2.

![Instrument cluster in DRIVING state](docs/images/ipc-driving.jpg)

## Contents

- [Overview](#overview)
- [System architecture](#system-architecture)
- [Hardware](#hardware)
- [CAN protocol](#can-protocol)
- [STM32 firmware (FreeRTOS)](#stm32-firmware-freertos)
- [VCU software (Raspberry Pi)](#vcu-software-raspberry-pi)
- [Vehicle state machine](#vehicle-state-machine)
- [Fault handling and diagnostics](#fault-handling-and-diagnostics)
- [Test results](#test-results)
- [Limitations](#limitations)
- [Future work](#future-work)
- [Repository structure](#repository-structure)
- [Build and run](#build-and-run)
- [Documentation](#documentation)
- [Author](#author)

## Overview

Modern vehicles rely on many ECUs exchanging data over CAN. The VCU and the instrument cluster are two of the most important ones, yet few learning models implement both. This project builds a small but complete version of the pair:

- **ECU node (STM32F103C8T6):** reads throttle, gear, drive mode, brake and key inputs; controls a DC motor with PWM; measures speed (encoder) and battery voltage; sends and receives CAN frames.
- **VCU (Raspberry Pi 4):** runs the state machine, safety logic and diagnostics, and sends commands back to the ECU.
- **IPC (Qt/QML):** displays speed, battery level, gear, drive mode, vehicle state and active fault codes.

**Design principle:** all control decisions are made by the VCU. The STM32 only executes commands.

## System architecture

```
 +-----------------------+
 |    IPC (Qt/QML)       |
 +-----------+-----------+
             |
 +-----------v-----------+
 |  Raspberry Pi 4 (VCU) |   state machine, safety logic, diagnostics
 +-----------+-----------+
             |  can0 (SocketCAN, MCP2515)
 ============+============  CAN Bus, 500 kbit/s
             |  TJA1050
 +-----------v-----------+
 | STM32F103C8T6 (ECU)   |   inputs, motor control, battery measurement
 +-----------------------+
```

## Hardware

| Block | Components |
|---|---|
| ECU node | STM32F103C8T6 |
| CAN | TJA1050 transceiver (STM32 side), MCP2515 CAN controller over SPI (Raspberry Pi side) |
| Drive | GA12-N20 DC motor with encoder, TB6612FNG motor driver |
| Battery | 2S pack of two 18650 cells, 2S BMS (HX-2S-D20), Type-C charging module, voltage divider to the STM32 ADC |
| User inputs | Push buttons (brake, gear P/R/N/D, drive mode), toggle switch (key), potentiometer (throttle) |
| VCU / IPC | Raspberry Pi 4B, Waveshare 7-inch HDMI touch display, DS3231 RTC |

## CAN protocol

- Bus speed: **500 kbit/s**
- Identifier: **11-bit standard (CAN 2.0A)**
- Data length: **4 bytes** per frame

| CAN ID | Message | Direction | Period | Content |
|---|---|---|---|---|
| `0x100` | Speed & Accel | STM32 → VCU | 20 ms | Vehicle speed, throttle change, current motor PWM level |
| `0x101` | Battery | STM32 → VCU | 100 ms | Pack voltage, SoC, battery warning and charger-sensor flags |
| `0x102` | Hardware Inputs | STM32 → VCU | 40 ms | Gear, drive mode, digital input flags |
| `0x103` | Odometer | STM32 → VCU | 40 ms | Accumulated distance |
| `0x200` | VCU Command | VCU → STM32 | 20 ms | Control flags, target PWM, vehicle state, vehicle fault flags |

CAN arbitration gives priority to the lower ID, so the telemetry frames `0x100`-`0x103` win over the command frame `0x200` when they collide.

## STM32 firmware (FreeRTOS)

The firmware is layered:

- **STM32 HAL / CubeMX:** generated peripheral layer.
- **`app_config.h`:** hardware definitions.
- **Application modules:** Input Manager, Motor Control, Battery Manager and CAN Handler. Each module has an init function and one RTOS task.
- **`ecu_data`:** shared data store between the modules.
  - `xEcuMutex` protects `g_ecu_data`.
  - `xVcuCmdMutex` protects `g_vcu_cmd` and the last-command timestamp `g_vcu_last_tick`.
  - Rule: a task holds a mutex only long enough to copy data into a local variable, then releases it immediately.

| Task | Period / trigger | Priority | Stack | Role |
|---|---|---|---|---|
| `Task_MotorControl` | 5 ms | AboveNormal (4) | 1 kB | Applies the PWM command, VCU watchdog, reads the encoder for speed and distance |
| `Task_InputScan` | 10 ms | Normal (3) | 1 kB | Reads analog (throttle, battery) and digital inputs, filters noise, decodes gear and mode |
| `Task_CANTransmit` | 20 ms | BelowNormal (2) | 1.5 kB | Packs and sends frames `0x100`-`0x103` on a divided schedule |
| `Task_CANReceive` | RTOS queue (frame) | Normal (3) | 1 kB | Decodes `0x200`, stores the command and its timestamp |
| `Task_BatteryManager` | 100 ms | BelowNormal (2) | 1 kB | Measures voltage, EMA filter, SoC estimate, battery fault flags |
| `defaultTask` | once | Normal (3) | 2 kB | Runs `App_Init`, creates the tasks, then exits |

## VCU software (Raspberry Pi)

A C++ application with one process and several threads (VCU and IPC together):

| Thread | Responsibility |
|---|---|
| `CanReceiver` | Receives and decodes telemetry frames `0x100`-`0x103`, writes them to `VehicleData`, notifies the GUI |
| `StateMachine` | Takes a data snapshot, evaluates faults, performs prioritized state transitions, computes the command |
| `DtcManager` | Manages the DTC lifecycle (OBD-II style), persists it to file, publishes a summary (MIL, `fault_active`, `limp_active`) |
| `CanSender` | Packs frame `0x200` and writes it to `can0` |
| GUI (Qt main thread) | Runs QML and `VcuBridge`; receives data through `Qt::QueuedConnection`, refreshes every 50 ms and repaints only when values change |

`VehicleData` is shared between threads and protected by four mutexes, one each for `ecu`, `vcu`, `odo` and `diag` data.

## Vehicle state machine

States: `OFF`, `STANDBY`, `READY`, `DRIVING`, `FAULT`, `CHARGING`.

| From | Condition | To |
|---|---|---|
| OFF | Key on | STANDBY |
| STANDBY | Brake pressed and gear D or R | READY |
| READY | Gear back to P or N | STANDBY |
| READY | Throttle ≥ 5% | DRIVING |
| DRIVING | Gear = N | STANDBY |
| DRIVING | Gear = P and speed ≈ 0 | STANDBY |
| DRIVING | Throttle < 2% for 200 ms | READY |
| Any state except OFF and FAULT | Any fault flag set | FAULT |
| FAULT | Key cycle (off, then on) | STANDBY |
| OFF or STANDBY (stationary) | Charging cable detected | CHARGING |
| CHARGING | Cable removed and key on | STANDBY |
| Any state | Key off | OFF |

While charging, the motor is hard-disabled, so the vehicle cannot drive while plugged in.

## Fault handling and diagnostics

Faults are handled in **two layers**.

### Layer A: protection faults (every 20 ms)

Scans protection conditions and applies a debounce so a condition must hold for a minimum time. Confirmed faults are latched, the motor is cut and the vehicle moves to `FAULT`. A latched fault clears only after a key cycle.

| Fault | Detection condition | Debounce | Action |
|---|---|---|---|
| `UNDERVOLTAGE` | Sensor trusted and voltage ≤ 6.50 V | 2 s | FAULT, motor cut |
| `OVERVOLTAGE` | Sensor trusted and voltage > 8.70 V | 2 s | FAULT, motor cut |
| `MOTOR_STALL` | DRIVING, PWM ≥ 30% but speed ≈ 0 | 1.5 s | FAULT, motor cut |
| `CAN_TIMEOUT` | No CAN frame from the STM32 for more than 2 s | none | FAULT, motor cut |
| `INJECTED` | From a CRITICAL DTC (`fault_active`) | none | FAULT, motor cut |

### Layer B: DTC management (200 ms cycle, OBD-II style)

- Loads the saved fault list from file at startup, so faults survive a power loss.
- Tracks sensor state with confirm and self-heal counters.
- Uses a **two-trip rule**: a fault is `PENDING` first and becomes `CONFIRMED` only after a second driving cycle (key off, then on). The yellow MIL turns on only when a fault is confirmed.
- Self-clears a sensor fault once the sensor has been healthy long enough.
- Aggregates the diagnostic state (MIL, severity, cut or derate request) and publishes it to `VehicleData`.
- Writes the fault list to file whenever it changes.

| Code | Name | Severity | Detection | Behavior when confirmed |
|---|---|---|---|---|
| P0463 | Battery Voltage Sensor | MEDIUM | Automatic | Yellow MIL, vehicle runs normally |
| P0AA6 | HV Isolation Fault | CRITICAL | Injected | Red FAULT, motor cut (permanent) |
| U0111 | Lost Comm with BMS | CRITICAL | Injected | Red FAULT, motor cut (permanent) |
| P0A3F | Inverter Over-Temperature | HIGH | Injected | Limp-home (PWM limited to 30%) |
| P0A80 | Replace HV Battery | HIGH | Injected | Limp-home |
| P0D0A | Onboard Charger Fault | MEDIUM | Injected | Yellow MIL, vehicle runs normally |
| P0560 | Auxiliary 12V Voltage | MEDIUM | Injected | Yellow MIL, vehicle runs normally |

Faults that cannot be produced on the small-scale hardware are simulated through a hidden **service menu** (touch and hold the odometer for 2 s).

## Test results

| Scenario | How it was tested | Result |
|---|---|---|
| CAN loss | Unplugged the CAN line | After 2 s the VCU reports `CAN TIMEOUT`, red FAULT overlay, motor cut |
| Motor stall | Blocked the motor shaft while accelerating | `MOTOR STALL` reported, motor cut |
| Voltage sensor loss | Disconnected the ADC wire (PA2) | Sensor fault detected, battery level shown as unknown |
| Low battery | Low pack voltage | Low-battery warning lamp turns on |
| CRITICAL DTC (P0AA6) | Fault injection | Red FAULT, motor cut |
| HIGH DTC (P0A3F) | Fault injection | Limp-home, power limited to 30% |
| MEDIUM DTC (P0560, P0D0A) | Fault injection | MIL only; P0D0A shows PENDING first and CONFIRMED after a key cycle |
| Charging | Plugged in the charger | State `CHARGING`, motor disabled |

| CAN TIMEOUT | MOTOR STALL |
|---|---|
| ![CAN timeout](docs/images/fault-can-timeout.jpg) | ![Motor stall](docs/images/fault-motor-stall.jpg) |

| Limp-home (P0A3F) | DTC list |
|---|---|
| ![Limp-home](docs/images/limp-home.jpg) | ![DTC list](docs/images/dtc-list.jpg) |

## Limitations

- Measured battery voltage is still noisy while the motor runs and while charging.
- The model uses a small motor, so the physical speed range does not represent a real vehicle.
- The hardware is bulky and not optimized for vibration or electrical noise in an automotive environment.

## Future work

- Add UDS (ISO 14229) diagnostics, a fuller DTC set and timestamped fault logs.
- Extend to more ECU nodes or upgrade to CAN-FD to model a distributed vehicle network.
- Add remote telemetry (cloud, phone app).

## Repository structure

```
.
├── README.md
├── docs/                              # Project slides and README images
│   └── images/
└── Source_code/
    ├── EV_ECU_Node/
    │   └── EV_ECU_Node/               # STM32CubeIDE project (STM32F103C8T6)
    │       ├── Core/                  # Application code
    │       ├── Drivers/               # STM32 HAL and CMSIS
    │       ├── Middlewares/           # FreeRTOS
    │       ├── EV_ECU_Node.ioc        # CubeMX configuration
    │       └── STM32F103C8TX_FLASH.ld # Linker script
    └── vcu_phase4_source_new/         # Raspberry Pi VCU and instrument cluster
        ├── src/                       # C++ sources (CAN receiver/sender, state machine, VehicleData, QML bridge)
        ├── include/                   # Headers
        ├── qml/                       # Qt Quick (QML) instrument cluster
        ├── UI/                        # UI resources
        ├── scripts/                   # Helper scripts
        └── vcu_ipc.pro                # qmake project file
```

## Build and run

### STM32 ECU firmware

1. Open STM32CubeIDE and choose **File → Open Projects from File System**.
2. Select the folder `Source_code/EV_ECU_Node/EV_ECU_Node`.
3. Build the project and flash the STM32F103C8T6 through an ST-Link.

### Raspberry Pi VCU

Requirements: Raspberry Pi 4B running Linux, Qt with QML and qmake, `can-utils`, and the MCP2515 enabled through a device tree overlay.

1. Bring up the CAN interface at 500 kbit/s:

   ```bash
   sudo ip link set can0 up type can bitrate 500000
   ```

2. Build the VCU with qmake:

   ```bash
   cd Source_code/vcu_phase4_source_new
   qmake vcu_ipc.pro
   make -j4
   ```

   You can also open `vcu_ipc.pro` in Qt Creator and build from there.

3. Run the application on the Raspberry Pi (the binary is named after the target in `vcu_ipc.pro`, usually `./vcu_ipc`).
4. To inspect CAN traffic while the system runs:

   ```bash
   candump can0
   ```

## Documentation

- Project slides (Vietnamese): [`docs/`](docs/)

## Author

**Le Thanh Nguyen**. Capstone project completed in a team of 2.
