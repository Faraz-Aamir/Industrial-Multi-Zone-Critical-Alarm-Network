# 🔌 Wiring Guide — Step-by-Step Build Instructions

> Follow this guide to build the Industrial Multi-Zone Critical Alarm Network on a breadboard from scratch.

---

## 📋 Before You Begin

### Tools Required
- Breadboard (830 tie-point recommended)
- Jumper wires (male-to-male, assorted colors)
- Wire stripper / cutter
- Multimeter (for testing)
- 5V regulated DC power supply

### Color Coding Convention (Recommended)
| Wire Color | Purpose |
|:-----------|:--------|
| 🔴 Red | +5V Power |
| ⚫ Black | GND |
| 🟡 Yellow | Clock / timing signals |
| 🔵 Blue | Address lines (A0, A1, A2) |
| 🟢 Green | Enable / control signals |
| 🟠 Orange | LED output connections |

### Safety Notes
> [!CAUTION]
> - Always build the circuit with **power OFF**
> - Double-check all connections before applying power
> - Never exceed 5V — these are TTL ICs rated for 4.75V–5.25V
> - Ensure electrolytic capacitor polarity is correct (negative to GND)

---

## Phase 1 — Power Rails

**Goal:** Establish clean +5V and GND across the breadboard.

| Step | Action |
|:----:|:-------|
| 1.1 | Connect your **5V power supply positive (+)** to the top **red (+) rail** |
| 1.2 | Connect your **power supply ground (−)** to the top **blue (−) rail** |
| 1.3 | Bridge the top and bottom power rails with jumper wires (both + and −) |
| 1.4 | *(Optional but recommended)* Place a **100µF electrolytic capacitor** between + and − rails for power filtering |

```
    +5V ═══════════════════════════════════════════ (+) Rail
                    │                 │
                  [100µF]           [ICs will go here]
                    │                 │
    GND ═══════════════════════════════════════════ (−) Rail
```

> [!TIP]
> Always verify 5V between the rails with a multimeter before inserting any ICs.

---

## Phase 2 — NE555 Timer Circuit (Clock Generator)

**Goal:** Build the astable oscillator that generates the flashing clock signal.

| Step | Action | Notes |
|:----:|:-------|:------|
| 2.1 | Place **NE555** on the breadboard, straddling the center gap | Pin 1 should be at bottom-left |
| 2.2 | **Pin 1 (GND)** → GND rail | Black wire |
| 2.3 | **Pin 8 (VCC)** → +5V rail | Red wire |
| 2.4 | **Pin 4 (RESET)** → +5V rail | Keeps timer always active |
| 2.5 | **1kΩ resistor (R1)** from Pin 8 to Pin 7 | Between VCC and DISCHARGE |
| 2.6 | **10kΩ resistor (R2)** from Pin 7 to Pin 6 | Between DISCHARGE and THRESHOLD |
| 2.7 | **Jumper wire** from Pin 6 to Pin 2 | Connects THRESHOLD to TRIGGER |
| 2.8 | **10µF capacitor** from Pin 2 to GND | ⚠️ Negative leg to GND! |
| 2.9 | Leave **Pin 3 (OUTPUT)** unconnected for now | Will connect to decoder later |
| 2.10 | **Pin 5** — leave floating or add 100nF cap to GND | Noise filtering (optional) |

### Verification
1. Apply power
2. Measure Pin 3 with a multimeter (AC mode) — you should see approximately **6.86 Hz** oscillation
3. If you have an LED + 220Ω resistor, connect temporarily from Pin 3 to GND — the LED should visibly flash
4. Power off before continuing

```
    +5V ──┬────────────────────────── Pin 8 (VCC)
          │       ┌── Pin 4 (+5V)
         [1kΩ]    │
          │       │
          ├───────┴── Pin 7 (DISCHARGE)
          │
         [10kΩ]
          │
          ├───┬────── Pin 6 (THRESHOLD)
          │   │
          │   └────── Pin 2 (TRIGGER)
          │
         [10µF]
          │(−)
    GND ──┴────────── Pin 1 (GND)

    Pin 3 (OUTPUT) → will go to 74LS138 Pin 4
```

---

## Phase 3 — 74LS148 Priority Encoder + Push Buttons

**Goal:** Wire the encoder with 8 push buttons and pull-up resistors.

| Step | Action | Notes |
|:----:|:-------|:------|
| 3.1 | Place **74LS148** on the breadboard, straddling the center gap | Pin 1 at top-left |
| 3.2 | **Pin 16 (VCC)** → +5V rail | Red wire |
| 3.3 | **Pin 8 (GND)** → GND rail | Black wire |
| 3.4 | **Pin 5 (EI̅)** → GND | Enable the chip (active-low) |

### Button Wiring (Repeat for all 8 inputs)

For **each** of the following pins, connect a pull-up resistor and a push button:

| Zone | IC Pin | Pin Name |
|:----:|:------:|:---------|
| 0 | 10 | I0 (lowest priority) |
| 1 | 11 | I1 |
| 2 | 12 | I2 |
| 3 | 13 | I3 |
| 4 | 1 | I4 |
| 5 | 2 | I5 |
| 6 | 3 | I6 |
| 7 | 4 | I7 (highest priority) |

**For each pin:**

| Step | Action |
|:----:|:-------|
| 3.5 | Connect a **10kΩ pull-up resistor** from the pin to **+5V** |
| 3.6 | Connect a **push button** from the pin to **GND** |

```
    +5V ──── [10kΩ] ──┬──── Pin X (Input)
                       │
                     [BTN]
                       │
    GND ──────────────┘
```

### Leave Outputs Unconnected for Now
- Pin 9 (A0̅), Pin 7 (A1̅), Pin 6 (A2̅) — will connect to decoder
- Pin 14 (GS̅) — will connect to decoder
- Pin 15 (EO̅) — not used

### Verification
1. Apply power
2. With no button pressed: A2̅, A1̅, A0̅ should all read HIGH (~5V)
3. Press Zone 7 button (Pin 4): outputs should show `000` (inverted = Zone 7)
4. Press Zone 0 button (Pin 10): outputs should show `111` (inverted = Zone 0)
5. Power off before continuing

---

## Phase 4 — 74LS138 Decoder + LEDs

**Goal:** Wire the decoder with 8 LEDs and enable logic.

| Step | Action | Notes |
|:----:|:-------|:------|
| 4.1 | Place **74LS138** on the breadboard | Pin 1 at top-left |
| 4.2 | **Pin 16 (VCC)** → +5V rail | Red wire |
| 4.3 | **Pin 8 (GND)** → GND rail | Black wire |
| 4.4 | **Pin 6 (G1)** → +5V rail | Active-HIGH enable, always on |

### LED Wiring (Repeat for all 8 outputs)

| Zone | IC Pin | Pin Name |
|:----:|:------:|:---------|
| 0 | 15 | Y0̅ |
| 1 | 14 | Y1̅ |
| 2 | 13 | Y2̅ |
| 3 | 12 | Y3̅ |
| 4 | 11 | Y4̅ |
| 5 | 10 | Y5̅ |
| 6 | 9 | Y6̅ |
| 7 | 7 | Y7̅ |

**For each output pin:**

| Step | Action |
|:----:|:-------|
| 4.5 | Connect a **220Ω–330Ω resistor** from the output pin |
| 4.6 | Connect an **LED** from the resistor to **GND** (anode to resistor, cathode to GND) |

```
    IC Pin (Y0̅–Y7̅) ──── [220Ω] ──── [LED ►|] ──── GND
                                      Anode    Cathode
```

> [!NOTE]
> LEDs light up when the output goes **LOW** (active-low outputs). Current flows from +5V through the IC to GND via the LED.

---

## Phase 5 — Inter-IC Connections (The Critical Step!)

**Goal:** Connect all three ICs together.

| Step | From | To | Signal | Wire Color |
|:----:|:-----|:---|:-------|:-----------|
| 5.1 | **74LS148 Pin 9** (A0̅) | **74LS138 Pin 1** (A) | Address LSB | 🔵 Blue |
| 5.2 | **74LS148 Pin 7** (A1̅) | **74LS138 Pin 2** (B) | Address Mid | 🔵 Blue |
| 5.3 | **74LS148 Pin 6** (A2̅) | **74LS138 Pin 3** (C) | Address MSB | 🔵 Blue |
| 5.4 | **74LS148 Pin 14** (GS̅) | **74LS138 Pin 5** (G2B̅) | Enable signal | 🟢 Green |
| 5.5 | **NE555 Pin 3** (Output) | **74LS138 Pin 4** (G2A̅) | Clock signal | 🟡 Yellow |

> [!IMPORTANT]
> **Step 5.4 is the critical fix!** Do NOT connect Pin 5 of the 74LS138 to GND. It must go to the GS̅ output of the 74LS148. See [MODIFICATIONS.md](MODIFICATIONS.md) for details.

### Final Connection Diagram

```
    ┌──────────────┐              ┌──────────────┐
    │   74LS148    │              │   74LS138    │
    │              │              │              │
    │   Pin 9 (A0̅)├─── 🔵 ──────►│Pin 1 (A)    │
    │   Pin 7 (A1̅)├─── 🔵 ──────►│Pin 2 (B)    │
    │   Pin 6 (A2̅)├─── 🔵 ──────►│Pin 3 (C)    │
    │  Pin 14 (GS̅)├─── 🟢 ──────►│Pin 5 (G2B̅) │
    └──────────────┘              │              │
                                  │              │
    ┌──────────────┐              │              │
    │    NE555     │              │              │
    │   Pin 3 (OUT)├─── 🟡 ──────►│Pin 4 (G2A̅) │
    └──────────────┘              └──────────────┘
```

---

## Phase 6 — Final Testing

### Test Procedure

| Test | Action | Expected Result | Status |
|:----:|:-------|:----------------|:------:|
| 1 | Power on, no buttons pressed | All LEDs OFF | ☐ |
| 2 | Press Zone 0 button | LED 0 flashes (~7 Hz) | ☐ |
| 3 | Press Zone 7 button | LED 7 flashes (~7 Hz) | ☐ |
| 4 | Press Zone 3 only | LED 3 flashes | ☐ |
| 5 | Press Zone 3 AND Zone 7 together | **Only** LED 7 flashes (priority!) | ☐ |
| 6 | Press Zone 0 AND Zone 5 together | **Only** LED 5 flashes (priority!) | ☐ |
| 7 | Press ALL buttons | **Only** LED 7 flashes (highest priority) | ☐ |
| 8 | Release all buttons | All LEDs OFF immediately | ☐ |

> [!TIP]
> If Test 1 fails (LED 0 is on with no buttons pressed), check that Pin 5 of the 74LS138 is connected to Pin 14 of the 74LS148, NOT to GND.

---

## 🐛 Troubleshooting

| Symptom | Likely Cause | Fix |
|:--------|:-------------|:----|
| Nothing works at all | No power | Check 5V with multimeter |
| IC gets hot | Pin wired incorrectly, possible short | Power off immediately, check all connections |
| LED on but not flashing | NE555 not oscillating | Check capacitor polarity, verify R1 and R2 |
| Wrong LED lights up | Address wires crossed | Verify A0→A, A1→B, A2→C (one-to-one) |
| LED 0 always on (no button pressed) | G2B̅ (Pin 5) tied to GND | Connect to 74LS148 GS̅ (Pin 14) instead |
| Button press not detected | Missing pull-up resistor | Add 10kΩ from input pin to +5V |
| Multiple LEDs on at once | Short between output pins | Check for accidental solder bridges |
| Erratic behavior | Power supply noise | Add 100nF bypass caps near each IC's VCC/GND |

---

<p align="center">
  <sub>🔧 Having issues? Check the <a href="FAQ.md">FAQ</a> or the <a href="MODIFICATIONS.md">Modifications</a> guide.</sub>
</p>
