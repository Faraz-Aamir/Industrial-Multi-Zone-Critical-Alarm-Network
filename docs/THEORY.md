# Theory — Short

- **74LS148:** 8-to-3 priority encoder. Takes 8 active-low button inputs, outputs the highest active zone as a 3-bit code. GS goes LOW when any input is active.
- **74LS138:** 3-to-8 decoder. Takes that 3-bit code and turns on only the matching LED output.
- **NE555:** Astable timer, ~6.9 Hz. Its output flashes the active LED.
- **Together:** Buttons → 74LS148 → 74LS138 → LED, with NE555 flashing. This is the hardware version of a SIEM: many events in, only the critical one shown.
