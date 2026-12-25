# ESP32-C3 Mini 2-Servo Control Board

A PCB designed in KiCad to control two servo motors with an ESP32-C3 Mini, powered through a USB Type-C female breakout board.

> **Status: Work in progress.** Read [Before manufacturing](#before-manufacturing) before ordering this board.

## Components

| Ref | Part | Purpose |
|---|---|---|
| U2 | ESP32-C3 Mini (SuperMini) | Controller |
| J1 | USB Type-C female breakout board | 5 V power input |
| SW1 | Slide switch | Power ON/OFF |
| U1 | Mini buck converter module | Voltage regulation |
| J2, J3 | 3-pin headers | Servo connectors |
| - | 2 × servo motors | Outputs |

## Connections

**Power path:** USB-C VBUS → SW1 → buck IN+ → buck OUT+ → ESP32 5V pin and servo power. All grounds are common.

| Connector | Silkscreen label | Signal pin | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|---|---|
| J2 | Servo(1) | GPIO3 (net `Servo2`) | GND | Power | Signal |
| J3 | Servo(2) | GPIO4 (net `Servo1`) | GND | Power | Signal |

**Note:** The silkscreen numbers are currently the reverse of the net names. In code, use **GPIO3 for the connector marked Servo(1)** and **GPIO4 for Servo(2)**.

## Schematic

![Schematic](photos/Screenshot%202026-12-25%20184847.png)

## PCB Layout

![PCB Layout](photos/Screenshot%202026-12-25%20184651.png)

## 3D View

### Front

![3D Front View](photos/Screenshot%202026-12-25%20184745.png)

### Back

![3D Back View](photos/Screenshot%202026-12-25%20184810.png)



## Tools

- KiCad

## Author

Harshal Mongarkar
