# 📌 Pin Diagrams — IC Pinout Reference

> Detailed pin diagrams and descriptions for every integrated circuit used in this project.

---

## Table of Contents

- [NE555 Timer IC](#ne555-timer-ic)
- [74LS148 — 8-to-3 Priority Encoder](#74ls148--8-to-3-priority-encoder)
- [74LS138 — 3-to-8 Decoder](#74ls138--3-to-8-decoder)
- [Inter-IC Connection Map](#inter-ic-connection-map)

---

## NE555 Timer IC

### Pinout Diagram

```
                    ┌─────────────┐
                    │   NE555     │
                    │   Timer     │
         GND ──── 1│ ●           │8 ──── VCC (+5V)
                    │             │
    TRIGGER ──── 2│             │7 ──── DISCHARGE
                    │             │
      OUTPUT ──── 3│             │6 ──── THRESHOLD
                    │             │
       RESET ──── 4│             │5 ──── CONTROL
                    │             │
                    └─────────────┘
```

### Pin Description

| Pin | Name | Direction | Description | Connection in This Circuit |
|:---:|:-----|:---------:|:------------|:---------------------------|
| 1 | **GND** | Power | Ground reference (0V) | → Ground rail |
| 2 | **TRIGGER** | Input | Starts timing when voltage drops below ⅓ VCC | → Pin 6 (jumper) + 10µF cap to GND |
| 3 | **OUTPUT** | Output | Square wave output (switches between 0V and VCC) | → 74LS138 Pin 4 (G2A̅) |
| 4 | **RESET** | Input | Active-LOW reset — grounds this to reset timer | → +5V (always active) |
| 5 | **CONTROL** | Input | Overrides the internal ⅔ VCC threshold | Left floating (or 100nF to GND) |
| 6 | **THRESHOLD** | Input | Resets when voltage exceeds ⅔ VCC | → Pin 2 (jumper) + R2 from Pin 7 |
| 7 | **DISCHARGE** | Output | Open-collector output for capacitor discharge | → R1 (1kΩ) to VCC, R2 (10kΩ) to Pin 6 |
| 8 | **VCC** | Power | Positive supply voltage | → +5V rail |

### Astable Mode Wiring

```
    +5V ──────┬──────────────────────────────────────── Pin 8 (VCC)
              │
              │      ┌──── Pin 4 (RESET) ──── +5V
             [R1]    │
             1kΩ     │
              │      │
              ├──────┴──── Pin 7 (DISCHARGE)
              │
             [R2]
             10kΩ
              │
              ├───────┬─── Pin 6 (THRESHOLD)
              │       │
              │       └─── Pin 2 (TRIGGER)
              │
             [C]
             10µF
              │
    GND ──────┴──────────────────────────────────────── Pin 1 (GND)

    Pin 3 (OUTPUT) ────────────────────────────────────→ 74LS138 Pin 4
```

---

## 74LS148 — 8-to-3 Priority Encoder

### Pinout Diagram

```
                    ┌──────────────────┐
                    │     74LS148      │
                    │  Priority Encoder │
         I4 ──── 1│ ●                │16 ──── VCC (+5V)
                    │                  │
         I5 ──── 2│                  │15 ──── EO̅ (Enable Out)
                    │                  │
         I6 ──── 3│                  │14 ──── GS̅ (Group Signal)
                    │                  │
         I7 ──── 4│                  │13 ──── I3
                    │                  │
         EI̅ ──── 5│                  │12 ──── I2
                    │                  │
         A2̅ ──── 6│                  │11 ──── I1
                    │                  │
         A1̅ ──── 7│                  │10 ──── I0
                    │                  │
        GND ──── 8│                  │ 9 ──── A0̅
                    └──────────────────┘
```

### Pin Description

| Pin | Name | Direction | Type | Description | Connection |
|:---:|:-----|:---------:|:----:|:------------|:-----------|
| 1 | **I4** | Input | Active-LOW | Zone 4 input | Push button + 10kΩ pull-up to +5V |
| 2 | **I5** | Input | Active-LOW | Zone 5 input | Push button + 10kΩ pull-up to +5V |
| 3 | **I6** | Input | Active-LOW | Zone 6 input | Push button + 10kΩ pull-up to +5V |
| 4 | **I7** | Input | Active-LOW | Zone 7 input (HIGHEST priority) | Push button + 10kΩ pull-up to +5V |
| 5 | **EI̅** | Input | Active-LOW | Enable Input — must be LOW to operate | → GND (always enabled) |
| 6 | **A2̅** | Output | Active-LOW | MSB of encoded output (inverted) | → 74LS138 Pin 3 (C) |
| 7 | **A1̅** | Output | Active-LOW | Middle bit of encoded output (inverted) | → 74LS138 Pin 2 (B) |
| 8 | **GND** | Power | — | Ground reference | → Ground rail |
| 9 | **A0̅** | Output | Active-LOW | LSB of encoded output (inverted) | → 74LS138 Pin 1 (A) |
| 10 | **I0** | Input | Active-LOW | Zone 0 input (LOWEST priority) | Push button + 10kΩ pull-up to +5V |
| 11 | **I1** | Input | Active-LOW | Zone 1 input | Push button + 10kΩ pull-up to +5V |
| 12 | **I2** | Input | Active-LOW | Zone 2 input | Push button + 10kΩ pull-up to +5V |
| 13 | **I3** | Input | Active-LOW | Zone 3 input | Push button + 10kΩ pull-up to +5V |
| 14 | **GS̅** | Output | Active-LOW | Group Signal — LOW when any input active | → 74LS138 Pin 5 (G2B̅) |
| 15 | **EO̅** | Output | Active-LOW | Enable Output — LOW when enabled but no input active | Not connected |
| 16 | **VCC** | Power | — | Positive supply | → +5V rail |

### Button Wiring Per Input Pin

```
    +5V ──── [10kΩ Pull-up] ──┬──── IC Input Pin (e.g., Pin 10 for I0)
                               │
                              [Button]
                               │
    GND ──────────────────────┘

    • Button NOT pressed: Pin = HIGH (inactive, held by pull-up)
    • Button PRESSED:     Pin = LOW  (active, pulled to GND)
```

---

## 74LS138 — 3-to-8 Decoder

### Pinout Diagram

```
                    ┌──────────────────┐
                    │     74LS138      │
                    │    3-to-8 Dec    │
          A ──── 1│ ●                │16 ──── VCC (+5V)
                    │                  │
          B ──── 2│                  │15 ──── Y0̅ → LED 0
                    │                  │
          C ──── 3│                  │14 ──── Y1̅ → LED 1
                    │                  │
       G2A̅ ──── 4│                  │13 ──── Y2̅ → LED 2
                    │                  │
       G2B̅ ──── 5│                  │12 ──── Y3̅ → LED 3
                    │                  │
         G1 ──── 6│                  │11 ──── Y4̅ → LED 4
                    │                  │
         Y7̅ ──── 7│                  │10 ──── Y5̅ → LED 5
                    │                  │
        GND ──── 8│                  │ 9 ──── Y6̅ → LED 6
                    └──────────────────┘
```

### Pin Description

| Pin | Name | Direction | Type | Description | Connection |
|:---:|:-----|:---------:|:----:|:------------|:-----------|
| 1 | **A** | Input | Address LSB | Select bit 0 | ← 74LS148 Pin 9 (A0̅) |
| 2 | **B** | Input | Address bit 1 | Select bit 1 | ← 74LS148 Pin 7 (A1̅) |
| 3 | **C** | Input | Address MSB | Select bit 2 | ← 74LS148 Pin 6 (A2̅) |
| 4 | **G2A̅** | Input | Active-LOW Enable | Must be LOW for decoder to work | ← NE555 Pin 3 (creates flash) |
| 5 | **G2B̅** | Input | Active-LOW Enable | Must be LOW for decoder to work | ← 74LS148 Pin 14 (GS̅) |
| 6 | **G1** | Input | Active-HIGH Enable | Must be HIGH for decoder to work | → +5V (always enabled) |
| 7 | **Y7̅** | Output | Active-LOW | Zone 7 alarm LED output | → 220Ω → LED 7 → GND |
| 8 | **GND** | Power | — | Ground reference | → Ground rail |
| 9 | **Y6̅** | Output | Active-LOW | Zone 6 alarm LED output | → 220Ω → LED 6 → GND |
| 10 | **Y5̅** | Output | Active-LOW | Zone 5 alarm LED output | → 220Ω → LED 5 → GND |
| 11 | **Y4̅** | Output | Active-LOW | Zone 4 alarm LED output | → 220Ω → LED 4 → GND |
| 12 | **Y3̅** | Output | Active-LOW | Zone 3 alarm LED output | → 220Ω → LED 3 → GND |
| 13 | **Y2̅** | Output | Active-LOW | Zone 2 alarm LED output | → 220Ω → LED 2 → GND |
| 14 | **Y1̅** | Output | Active-LOW | Zone 1 alarm LED output | → 220Ω → LED 1 → GND |
| 15 | **Y0̅** | Output | Active-LOW | Zone 0 alarm LED output | → 220Ω → LED 0 → GND |
| 16 | **VCC** | Power | — | Positive supply | → +5V rail |

### LED Wiring Per Output Pin

```
    IC Output Pin (e.g., Pin 15 for Y0̅) ──── [220Ω] ──── [LED] ──── GND
                                                           Anode  Cathode

    • Output LOW  (selected): Current flows → LED ON  💡
    • Output HIGH (not selected): No current → LED OFF ⚫
```

---

## Inter-IC Connection Map

```
    ┌──────────────┐                    ┌──────────────┐
    │   74LS148    │                    │   74LS138    │
    │              │                    │              │
    │  Pin 9 (A0̅)├───────────────────►│Pin 1 (A)    │
    │  Pin 7 (A1̅)├───────────────────►│Pin 2 (B)    │
    │  Pin 6 (A2̅)├───────────────────►│Pin 3 (C)    │
    │ Pin 14 (GS̅)├───────────────────►│Pin 5 (G2B̅) │
    └──────────────┘                    │              │
                                        │              │
    ┌──────────────┐                    │              │
    │    NE555     │                    │              │
    │  Pin 3 (OUT) ├───────────────────►│Pin 4 (G2A̅) │
    └──────────────┘                    └──────────────┘
```

### Summary of All Connections

| From | To | Signal |
|:-----|:---|:-------|
| 74LS148 Pin 9 (A0̅) | 74LS138 Pin 1 (A) | Address LSB |
| 74LS148 Pin 7 (A1̅) | 74LS138 Pin 2 (B) | Address mid |
| 74LS148 Pin 6 (A2̅) | 74LS138 Pin 3 (C) | Address MSB |
| 74LS148 Pin 14 (GS̅) | 74LS138 Pin 5 (G2B̅) | Enable signal |
| NE555 Pin 3 (Output) | 74LS138 Pin 4 (G2A̅) | Clock signal |

---

<p align="center">
  <sub>📖 See <a href="THEORY.md">Theory</a> for detailed explanations of how each IC works.</sub>
</p>
