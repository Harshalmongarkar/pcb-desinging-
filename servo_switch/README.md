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

![Schematic](images/schematic.png)

## PCB Layout

![PCB layout](images/pcb_layout.png)

## 3D View

### Front

![3D front view](images/3d_front.png)

### Back

![3D back view](images/3d_back.png)

## Custom Symbol and Footprints

### ESP32-C3 symbol

![ESP32-C3 symbol](images/esp32_symbol.png)

### ESP32-C3 footprint

![ESP32-C3 footprint](images/esp32_footprint.png)

### Mini buck converter footprint

![Buck converter footprint](images/buck_footprint.png)

## Before manufacturing

- [ ] Change J1, J2 and J3 to 2.54 mm pitch headers. The current footprints are too fine for servo plugs.
- [ ] Match J1 to the breakout board's pin count and printed pin order (the schematic has 5 pins).
- [ ] Review the buck converter. With only 5 V input, it cannot provide a regulated 5 V output.
- [ ] Check that SW1's footprint and current rating match the real switch.
- [ ] Correct the Servo(1) / Servo(2) labels.
- [ ] Run DRC until there are no errors or unconnected items.

## Tools

- KiCad

## Author

Harshal Mongarkar
