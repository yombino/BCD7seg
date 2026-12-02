<!---


## How it works

his project implements a purely combinational 4-input to 8-output logic decoder designed in Wokwi (`wokwi_id: 482250856156445697`). It reads a 4-bit binary input (`w` as MSB on `ui[3]` down to `z` as LSB on `ui[0]`) and drives a 7-segment display (`SEG_A` through `SEG_G` on `uo[0..6]`) plus an additional logic output (`Y0_DP` on `uo[7]`) using `NOT`, 2-input `AND`, and 2-input `OR` gates according to a custom 16-row truth table.

## How to test

1. Set the clock frequency to `0 Hz` (the circuit is purely combinational and requires no clock signal).
2. Apply the 16 input combinations from `0000` to `1111` across inputs `ui[3:0]` (`w`, `x`, `y`, `z`), where `ui[0]` is `z` (bit 0) and `ui[3]` is `w` (bit 3).
3. Observe the active-high outputs on `uo[0..6]` (`SEG_A` to `SEG_G`) and `uo[7]` (`Y0_DP`) and verify that each input pattern matches the expected truth table output.

## External hardware

- 4-position DIP switch with 1 kΩ pull-down resistors connected to inputs `ui[0..3]`.
- Common-cathode 7-segment LED display connected to outputs `uo[0..7]` through 200 Ω current-limiting resistors.
