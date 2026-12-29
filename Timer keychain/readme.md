# Heart LED Keychain

A heart-shaped LED blinker on a square PCB, designed in KiCad. A TLC555 timer drives 10 LEDs through a transistor, with no microcontroller or code.

**Status:** Work in progress. Design only, not yet fabricated or tested.

## Schematic
![Schematic](<Photos/Screenshot 2026-12-29 181938.png>)

## PCB Layout
![PCB layout](<Photos/Screenshot 2026-12-29 182002.png>)

## 3D Front View (LEDs)
![3D front view](<Photos/Screenshot 2026-12-29 121525.png>)

## 3D Back View (Components and Battery)
![3D back view](<Photos/Screenshot 2026-12-29 121538.png>)

## How It Works
1. The TLC555 runs in astable mode and blinks at about 1.4 Hz (calculated).
2. Its output drives the base of a 2N3904 transistor.
3. The transistor switches all 10 LEDs on and off together.

## Components

| Reference | Part | Qty |
|---|---|---|
| U1 | TLC555 (DIP-8) | 1 |
| Q1 | 2N3904 | 1 |
| D1-D10 | 3 mm LED | 10 |
| R1 | 10k | 1 |
| R2 | 47k | 1 |
| R3-R13 | 1k | 11 |
| C1 | 0.1 uF | 1 |
| C2 | 10 uF electrolytic | 1 |
| C3 | 0.01 uF | 1 |
| BT1 | CR2032 with holder | 1 |
| SW1 | SPDT slide switch | 1 |

## Board Features
- Square board, about 85 x 86 mm, with a keychain hole
- LEDs on the front in a heart shape, most other parts on the back
- Through-hole components
- Ground plane on both copper layers
