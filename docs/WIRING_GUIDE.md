# Wiring Guide — Short (Final)

1. Power rails: 5V and GND on the breadboard.
2. NE555: R1 1kΩ, R2 10kΩ, C 10µF. Output (Pin 3) → 74LS138 Pin 4 (G2A).
3. 74LS148: each input (I0–I7) → a push button + 10kΩ pull-up to 5V. Outputs A0–A2 → 74LS138 Pins 1–3 (A–C).
4. 74LS138: each output Y0–Y7 → an LED + 220–330Ω resistor to 5V.
5. **Final connection:** 74LS148 Pin 14 (GS) → 74LS138 Pin 5 (G2B).
6. Test: no button = all LEDs off. Press a button = its LED flashes. Press two = only the higher zone flashes.
