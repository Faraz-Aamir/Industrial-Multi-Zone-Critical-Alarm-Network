# 🚨 Industrial Multi-Zone Critical Alarm Network

![Industrial Alarm Network banner](assets/banner.png)

A hardware alarm system for 8 industrial zones. When several zones trigger at once, it shows **only the most critical one** — instantly, with no software and no microcontroller.

## What is this?

Imagine a factory with 8 safety zones — chemical storage, server room, production floor, and more. If alarms go off in several zones at the same time, operators need to know at a glance which one is the most dangerous.

This circuit does that in hardware:
- 8 push buttons = 8 zone sensors
- Zone 7 = highest priority, Zone 0 = lowest
- Only the highest-priority active zone's LED flashes

## How it works

![Alarm system diagram](assets/diagram.png)

```
[8 Buttons] → [74LS148 Priority Encoder] → 3-bit code → [74LS138 Decoder] → [LED]
                                                      ↑
                                        [NE555 Timer] ─┘ flashes the LED
```

1. **Press a button** — a zone triggers.
2. **74LS148** picks the highest-numbered active zone and encodes it as a 3-bit code.
3. **74LS138** decodes that code and lights only that zone's LED.
4. **NE555** makes the LED flash (~6.9 Hz) so it is easy to notice.

## Why it matters / Uses

- **Factories and plants:** instantly find the most critical fault among many alarms.
- **Chemical storage, server rooms, warehouses:** one clear alarm instead of confusing noise.
- **Safety training:** a physical example of how a SIEM system works — a SIEM also triages thousands of events and surfaces only the critical ones.
- **Digital logic learning:** priority encoding, decoding, and timers in one working circuit, with no code.

## Components

74LS148 priority encoder, 74LS138 decoder, NE555 timer, 8 push buttons, 8 LEDs, resistors, 10µF capacitor, breadboard, 5V supply.

## Final solution

**One critical connection:** 74LS138 Pin 5 (G2B) → 74LS148 Pin 14 (GS).

GS goes LOW only when a button is pressed. So the decoder is enabled only for a real alarm. No button pressed = all LEDs OFF. No false alarms.

## Prototype

![Breadboard prototype, all LEDs red and off](assets/prototype.png)

The prototype has 8 blue push buttons and 8 red LEDs, all off when no zone is triggered.

## Try it

1. Power the circuit with 5V.
2. Press a button — its LED flashes.
3. Press two buttons — only the higher zone flashes.
