<p align="center">
  <img src="https://img.shields.io/badge/🔥_FIRE_ALARM-PRIORITY_NETWORK-FF4500?style=for-the-badge&labelColor=1a1a2e" alt="Project Banner"/>
</p>

<h1 align="center">🚨 Industrial Multi-Zone Critical Alarm Network</h1>

<p align="center">
  <em>A hardware-based Security Event Prioritization System inspired by enterprise SIEM architectures</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-Digital_Logic_Design-0078D4?style=flat-square&logo=bookstack&logoColor=white" alt="Course"/>
  <img src="https://img.shields.io/badge/Semester-Spring_2026-00C853?style=flat-square&logo=calendar&logoColor=white" alt="Semester"/>
  <img src="https://img.shields.io/badge/Project-05-FF6F00?style=flat-square&logo=target&logoColor=white" alt="Project Number"/>
  <img src="https://img.shields.io/badge/Department-Cyber_Security-7B1FA2?style=flat-square&logo=shield&logoColor=white" alt="Department"/>
  <img src="https://img.shields.io/badge/Status-Completed_✓-4CAF50?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/License-MIT-2196F3?style=flat-square" alt="License"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/74LS148-Priority_Encoder-E91E63?style=flat-square" alt="74LS148"/>
  <img src="https://img.shields.io/badge/74LS138-Decoder-9C27B0?style=flat-square" alt="74LS138"/>
  <img src="https://img.shields.io/badge/NE555-Astable_Clock-FF9800?style=flat-square" alt="NE555"/>
</p>

---

## 📑 Table of Contents

- [About The Project](#-about-the-project)
- [Cybersecurity Concept — SIEM Analogy](#-cybersecurity-concept--siem-analogy)
- [Features](#-features)
- [Circuit Architecture](#-circuit-architecture)
- [Component List](#-component-list)
- [Pin Configuration](#-pin-configuration)
  - [NE555 Timer](#ne555-timer-ic)
  - [74LS148 Priority Encoder](#74ls148-priority-encoder)
  - [74LS138 Decoder](#74ls138-3-to-8-decoder)
- [How It Works](#-how-it-works)
- [Wiring Guide](#-wiring-guide)
- [Clock Frequency Calculation](#-clock-frequency-calculation)
- [Design Modifications & Fixes](#-design-modifications--fixes)
- [Troubleshooting](#-troubleshooting)
- [Documentation](#-documentation)
- [Course Information](#-course-information)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🏭 About The Project

Imagine an industrial facility with **8 critical safety zones** — from chemical storage to server rooms. When disaster strikes in multiple zones simultaneously, operators need to instantly know which threat is the **most dangerous**.

This project implements a **hardware-based priority alarm system** that:

1. **Monitors** 8 independent safety zones via push-button sensors
2. **Prioritizes** simultaneous alerts using a priority encoder (Zone 7 = highest, Zone 0 = lowest)
3. **Displays** only the highest-priority active alarm by lighting the corresponding LED
4. **Flashes** the alarm LED using a 555-timer-driven clock to draw operator attention
5. **Suppresses** lower-priority alarms automatically — no software, no microcontrollers, pure combinational + sequential logic

> **This is not just a circuit — it's a physical implementation of how enterprise SIEM (Security Information and Event Management) systems triage real-world cyber threats.**

---

## 🛡️ Cybersecurity Concept — SIEM Analogy

<table>
<tr>
<th width="50%">🔌 This Hardware Project</th>
<th width="50%">💻 Enterprise SIEM System</th>
</tr>
<tr>
<td>8 push buttons (zone sensors)</td>
<td>Log sources (firewalls, IDS, endpoints)</td>
</tr>
<tr>
<td>74LS148 Priority Encoder</td>
<td>SIEM Correlation Engine (Splunk, QRadar)</td>
</tr>
<tr>
<td>3-bit binary output (A2 A1 A0)</td>
<td>Alert severity classification (Critical → Low)</td>
</tr>
<tr>
<td>74LS138 Decoder → LED</td>
<td>SOC Dashboard / Alert Panel</td>
</tr>
<tr>
<td>NE555 flashing clock</td>
<td>Visual/audio alert escalation</td>
</tr>
<tr>
<td>Higher zone overrides lower</td>
<td>Critical alert suppresses informational noise</td>
</tr>
</table>

**Real-world parallel:** When a SOC (Security Operations Center) analyst monitors Splunk or IBM QRadar, thousands of events flow in per second. The SIEM **correlates** and **prioritizes** them — a ransomware encryption event (Critical) will always surface above a failed SSH login (Low). This circuit does the same thing in hardware: if Zone 7 (critical) and Zone 2 (low) both trigger, only Zone 7's LED flashes.

---

## ✨ Features

| Feature | Description |
|:--------|:------------|
| 🔢 **8-Zone Monitoring** | Independent push-button inputs for each safety zone |
| ⚡ **Hardware Priority** | Highest-numbered active zone always takes precedence |
| 💡 **Visual Flashing Alarm** | NE555-driven clock creates attention-grabbing LED flash |
| 🚫 **No Microcontroller** | 100% combinational + sequential logic — no code required |
| 🔄 **Real-Time Response** | Propagation delay in nanoseconds — instant alarm switching |
| 🔧 **Modular Design** | Each IC stage is independently testable and replaceable |
| 🛡️ **Active-Low Security** | Pull-up resistors prevent false alarms from floating inputs |
| ✅ **Smart Enable Logic** | Decoder activates *only* when a button is pressed (GS signal) |

---

## 🏗️ Circuit Architecture

```mermaid
graph LR
    subgraph INPUT ["🎛️ Zone Sensors"]
        B0["Zone 0<br/>Push Button"]
        B1["Zone 1<br/>Push Button"]
        B2["Zone 2<br/>Push Button"]
        B3["Zone 3<br/>Push Button"]
        B4["Zone 4<br/>Push Button"]
        B5["Zone 5<br/>Push Button"]
        B6["Zone 6<br/>Push Button"]
        B7["Zone 7<br/>Push Button"]
    end

    subgraph ENCODER ["⚙️ Priority Encoder — 74LS148"]
        ENC["74LS148<br/>8-to-3 Line<br/>Priority Encoder"]
    end

    subgraph CLOCK ["⏱️ Clock Generator"]
        NE555["NE555 Timer<br/>Astable Mode<br/>~6.5 Hz"]
    end

    subgraph DECODER ["📟 Alarm Display — 74LS138"]
        DEC["74LS138<br/>3-to-8 Line<br/>Decoder"]
    end

    subgraph OUTPUT ["💡 Alarm LEDs"]
        L0["LED 0"]
        L1["LED 1"]
        L2["LED 2"]
        L3["LED 3"]
        L4["LED 4"]
        L5["LED 5"]
        L6["LED 6"]
        L7["LED 7"]
    end

    B0 & B1 & B2 & B3 & B4 & B5 & B6 & B7 -->|Active LOW| ENC
    ENC -->|"A2 A1 A0<br/>(3-bit address)"| DEC
    ENC -->|"GS̄ → G2B<br/>(enable signal)"| DEC
    NE555 -->|"Square Wave<br/>→ G2A"| DEC
    DEC --> L0 & L1 & L2 & L3 & L4 & L5 & L6 & L7

    style INPUT fill:#1a1a2e,stroke:#e94560,color:#eee
    style ENCODER fill:#1a1a2e,stroke:#0f3460,color:#eee
    style CLOCK fill:#1a1a2e,stroke:#e94560,color:#eee
    style DECODER fill:#1a1a2e,stroke:#533483,color:#eee
    style OUTPUT fill:#1a1a2e,stroke:#e94560,color:#eee
```

**Signal Flow:**
```
[Push Buttons] → [74LS148 Encoder] → 3-bit Binary Code → [74LS138 Decoder] → [LED Alarm]
                                                                    ↑
                                              [NE555 Clock] ────────┘ (flashing enable)
                                   [74LS148 GS̄] ───────────────────┘ (activation enable)
```

---

## 📦 Component List

| # | Component | Quantity | Specification | Role in Circuit |
|:-:|:----------|:--------:|:--------------|:----------------|
| 1 | **74LS148** | 1 | 8-to-3 Line Priority Encoder | Identifies highest-priority active zone |
| 2 | **74LS138** | 1 | 3-to-8 Line Decoder/Demux | Activates corresponding alarm LED |
| 3 | **NE555** | 1 | Timer IC (Astable Mode) | Generates flashing clock signal |
| 4 | **LEDs** | 8 | Red/Yellow 5mm | Visual alarm indicators per zone |
| 5 | **Push Buttons** | 8 | Momentary tactile switches | Zone alarm trigger inputs |
| 6 | **Resistor 1kΩ** | 1 | ¼W Carbon Film | NE555 timing resistor (R1) |
| 7 | **Resistor 10kΩ** | 9 | ¼W Carbon Film | 1× NE555 timing (R2) + 8× pull-ups |
| 8 | **Resistor 220Ω–330Ω** | 8 | ¼W Carbon Film | LED current limiting |
| 9 | **Capacitor 10µF** | 1 | Electrolytic, 16V+ | NE555 timing capacitor |
| 10 | **Breadboard** | 1 | Full-size (830 tie points) | Prototyping platform |
| 11 | **Jumper Wires** | ~40 | Male-to-Male | Interconnections |
| 12 | **Power Supply** | 1 | 5V DC Regulated | System power |

---

## 🔌 Pin Configuration

### NE555 Timer IC

```
         ┌───────┐
   GND ──┤ 1   8 ├── VCC (+5V)
         │       │
  TRIG ──┤ 2   7 ├── DISCH
         │       │
   OUT ──┤ 3   6 ├── THRESH
         │       │
 RESET ──┤ 4   5 ├── CTRL
         └───────┘
```

| Pin | Name | Connection | Purpose |
|:---:|:-----|:-----------|:--------|
| 1 | GND | Ground rail | Power ground |
| 2 | TRIGGER | → Pin 6 (jumper) + 10µF cap to GND | Trigger threshold input |
| 3 | OUTPUT | → 74LS138 Pin 4 (G2A) | Square wave output for LED flashing |
| 4 | RESET | → +5V | Keep timer always active |
| 5 | CONTROL | — (leave floating or 100nF to GND) | Voltage control (unused) |
| 6 | THRESHOLD | → Pin 2 (jumper) + R2 (10kΩ) from Pin 7 | Charge threshold input |
| 7 | DISCHARGE | → R1 (1kΩ) to +5V, R2 (10kΩ) to Pin 6 | Capacitor discharge path |
| 8 | VCC | +5V | Power supply |

### 74LS148 Priority Encoder

```
         ┌───────────┐
   I4 ──┤ 1      16 ├── VCC (+5V)
         │           │
   I5 ──┤ 2      15 ├── EO̅ (Enable Out)
         │           │
   I6 ──┤ 3      14 ├── GS̅ (Group Signal) → 74LS138 Pin 5
         │           │
   I7 ──┤ 4      13 ├── I3
         │           │
   EI̅ ──┤ 5      12 ├── I2
         │           │
   A2 ──┤ 6      11 ├── I1
         │           │
   A1 ──┤ 7      10 ├── I0
         │           │
  GND ──┤ 8       9 ├── A0
         └───────────┘
```

| Pin | Name | Connection | Purpose |
|:---:|:-----|:-----------|:--------|
| 1 | I4 | Push button + 10kΩ pull-up | Zone 4 input (active LOW) |
| 2 | I5 | Push button + 10kΩ pull-up | Zone 5 input (active LOW) |
| 3 | I6 | Push button + 10kΩ pull-up | Zone 6 input (active LOW) |
| 4 | I7 | Push button + 10kΩ pull-up | Zone 7 input (highest priority, active LOW) |
| 5 | EI̅ | GND | Enable input (active LOW — always enabled) |
| 6 | A2 | → 74LS138 Pin 3 (C) | MSB of encoded output (inverted) |
| 7 | A1 | → 74LS138 Pin 2 (B) | Middle bit of encoded output (inverted) |
| 8 | GND | Ground rail | Power ground |
| 9 | A0 | → 74LS138 Pin 1 (A) | LSB of encoded output (inverted) |
| 10 | I0 | Push button + 10kΩ pull-up | Zone 0 input (lowest priority, active LOW) |
| 11 | I1 | Push button + 10kΩ pull-up | Zone 1 input (active LOW) |
| 12 | I2 | Push button + 10kΩ pull-up | Zone 2 input (active LOW) |
| 13 | I3 | Push button + 10kΩ pull-up | Zone 3 input (active LOW) |
| 14 | GS̅ | → 74LS138 Pin 5 (G2B) | Group Signal — LOW when any input is active |
| 15 | EO̅ | Not connected | Enable output (unused in this design) |
| 16 | VCC | +5V | Power supply |

### 74LS138 3-to-8 Decoder

```
         ┌───────────┐
    A ──┤ 1      16 ├── VCC (+5V)
         │           │
    B ──┤ 2      15 ├── Y0̅ → LED 0
         │           │
    C ──┤ 3      14 ├── Y1̅ → LED 1
         │           │
  G2A ──┤ 4      13 ├── Y2̅ → LED 2
         │           │
  G2B ──┤ 5      12 ├── Y3̅ → LED 3
         │           │
   G1 ──┤ 6      11 ├── Y4̅ → LED 4
         │           │
   Y7̅ ──┤ 7      10 ├── Y5̅ → LED 5
         │           │
  GND ──┤ 8       9 ├── Y6̅ → LED 6
         └───────────┘
```

| Pin | Name | Connection | Purpose |
|:---:|:-----|:-----------|:--------|
| 1 | A | ← 74LS148 Pin 9 (A0) | Address input LSB |
| 2 | B | ← 74LS148 Pin 7 (A1) | Address input middle bit |
| 3 | C | ← 74LS148 Pin 6 (A2) | Address input MSB |
| 4 | G2A̅ | ← NE555 Pin 3 (Output) | Enable gate — creates flashing effect |
| 5 | G2B̅ | ← 74LS148 Pin 14 (GS̅) | Enable gate — activates only on button press |
| 6 | G1 | +5V | Enable gate (active HIGH — always enabled) |
| 7 | Y7̅ | → 220Ω → LED 7 | Zone 7 alarm output (active LOW) |
| 8 | GND | Ground rail | Power ground |
| 9 | Y6̅ | → 220Ω → LED 6 | Zone 6 alarm output (active LOW) |
| 10 | Y5̅ | → 220Ω → LED 5 | Zone 5 alarm output (active LOW) |
| 11 | Y4̅ | → 220Ω → LED 4 | Zone 4 alarm output (active LOW) |
| 12 | Y3̅ | → 220Ω → LED 3 | Zone 3 alarm output (active LOW) |
| 13 | Y2̅ | → 220Ω → LED 2 | Zone 2 alarm output (active LOW) |
| 14 | Y1̅ | → 220Ω → LED 1 | Zone 1 alarm output (active LOW) |
| 15 | Y0̅ | → 220Ω → LED 0 | Zone 0 alarm output (active LOW) |
| 16 | VCC | +5V | Power supply |

---

## ⚙️ How It Works

### Step 1 — Clock Generation
The **NE555 Timer** runs in **astable mode**, generating a continuous square wave at approximately **6.5 Hz**. This signal toggles the decoder's enable pin, causing the selected LED to **flash on and off** — creating a visual alarm that demands attention.

### Step 2 — Zone Detection & Priority Encoding
When an operator presses a zone button, the corresponding input on the **74LS148** goes LOW (active). The encoder immediately:
- Outputs the **3-bit binary address** of the highest-priority active input
- Pulls its **GS̅ (Group Signal)** LOW, indicating that at least one input is active

If multiple buttons are pressed simultaneously, **only the highest-numbered zone** is encoded — lower zones are automatically suppressed.

### Step 3 — Alarm Display
The **74LS138** decoder receives the 3-bit address and activates the corresponding output pin (pulling it LOW). This output drives an LED through a current-limiting resistor.

The decoder is enabled **only when ALL THREE conditions are met:**

| Enable Pin | Signal Source | Condition |
|:-----------|:-------------|:----------|
| G1 (Pin 6) | +5V (tied HIGH) | Always enabled ✅ |
| G2A̅ (Pin 4) | NE555 Output | LOW during half of each clock cycle ⏱️ |
| G2B̅ (Pin 5) | 74LS148 GS̅ | LOW only when a button is pressed 🔘 |

**Result:** The alarm LED flashes at the clock frequency, but *only* when a zone button is actively pressed.

---

## 🔧 Wiring Guide

<details>
<summary><b>📋 Click to expand step-by-step wiring instructions</b></summary>

### Phase 1 — Power Rails
1. Connect +5V DC supply to the breadboard's positive (+) rail
2. Connect GND to the breadboard's negative (−) rail
3. Add a 100µF decoupling capacitor between + and − rails (recommended)

### Phase 2 — NE555 Timer Circuit
1. Place NE555 on the breadboard
2. Pin 1 (GND) → Ground rail
3. Pin 8 (VCC) → +5V rail
4. Pin 4 (RESET) → +5V rail
5. **1kΩ resistor** from Pin 8 to Pin 7
6. **10kΩ resistor** from Pin 7 to Pin 6
7. **Jumper wire** from Pin 6 to Pin 2 (connect Threshold to Trigger)
8. **10µF capacitor** from Pin 2 to GND (⚠️ negative lead to GND)
9. Pin 3 is your clock output — leave it for now

### Phase 3 — 74LS148 Encoder + Buttons
1. Place 74LS148 on the breadboard
2. Pin 16 (VCC) → +5V, Pin 8 (GND) → GND
3. Pin 5 (EI̅) → GND (enable the encoder)
4. For **each** of the 8 input pins (10, 11, 12, 13, 1, 2, 3, 4):
   - Connect a **10kΩ pull-up resistor** from the pin to +5V
   - Connect a **push button** from the pin to GND

### Phase 4 — 74LS138 Decoder + LEDs
1. Place 74LS138 on the breadboard
2. Pin 16 (VCC) → +5V, Pin 8 (GND) → GND
3. Pin 6 (G1) → +5V
4. For **each** output pin (15, 14, 13, 12, 11, 10, 9, 7):
   - Connect a **220Ω–330Ω resistor** in series with an **LED** to GND
   - (LED anode to resistor, LED cathode to GND)

### Phase 5 — Inter-IC Connections
1. **74LS148 Pin 9 (A0)** → **74LS138 Pin 1 (A)**
2. **74LS148 Pin 7 (A1)** → **74LS138 Pin 2 (B)**
3. **74LS148 Pin 6 (A2)** → **74LS138 Pin 3 (C)**
4. **74LS148 Pin 14 (GS̅)** → **74LS138 Pin 5 (G2B̅)**
5. **NE555 Pin 3 (Output)** → **74LS138 Pin 4 (G2A̅)**

### Phase 6 — Test!
1. Power on the circuit
2. Press Zone 0 button → LED 0 should flash
3. Press Zone 7 button → LED 7 should flash
4. Press Zone 3 **and** Zone 7 simultaneously → **only** LED 7 should flash
5. Release all buttons → all LEDs should be OFF

</details>

---

## 📐 Clock Frequency Calculation

The NE555 in astable mode produces a square wave with frequency determined by:

```
                    1.44
  f = ─────────────────────────────
      (R1 + 2 × R2) × C
```

**Substituting our values:**

| Parameter | Value |
|:----------|:------|
| R1 | 1 kΩ = 1,000 Ω |
| R2 | 10 kΩ = 10,000 Ω |
| C | 10 µF = 0.00001 F |

```
              1.44                    1.44
  f = ──────────────────── = ──────────────────── 
      (1000 + 20000) × 0.00001   21000 × 0.00001

              1.44
  f = ──────────────── = 6.857 Hz ≈ 6.86 Hz
            0.21
```

**Duty Cycle:**

```
         R1 + R2        1000 + 10000       11000
  D = ─────────── = ──────────────── = ────────── = 52.38%
       R1 + 2×R2     1000 + 20000       21000
```

> 📊 **Result:** The LED flashes approximately **6.86 times per second** with a **52.4% duty cycle** — fast enough to be clearly visible as a flashing alarm, but not so fast it appears solid.

---

## 🔄 Design Modifications & Fixes

> [!IMPORTANT]
> **Critical Fix Applied — Decoder Enable Logic**

### ❌ Original Design (Problem)

```
74LS138 Pin 5 (G2B̅) → GND (permanently enabled)
```

**Issue:** With G2B̅ permanently grounded, the decoder was **always partially enabled**. When no button was pressed, the encoder outputs defaulted to all-HIGH (inverted `111`), causing **LED 0 to flash continuously** even with no alarm active — a **false alarm**.

### ✅ Modified Design (Fix)

```
74LS138 Pin 5 (G2B̅) → 74LS148 Pin 14 (GS̅)
```

**Solution:** The **GS̅ (Group Signal)** output of the 74LS148 goes LOW **only when at least one input is active** (a button is pressed). By connecting GS̅ to G2B̅:

- **No button pressed** → GS̅ = HIGH → G2B̅ = HIGH → Decoder **disabled** → All LEDs OFF ✅
- **Button pressed** → GS̅ = LOW → G2B̅ = LOW → Decoder **enabled** → Correct LED flashes ✅

```mermaid
graph TD
    subgraph BEFORE ["❌ Before Fix"]
        A1["G2B̅ = GND<br/>(Always LOW)"] --> B1["Decoder always enabled"]
        B1 --> C1["LED 0 falsely flashing<br/>when no button pressed"]
    end

    subgraph AFTER ["✅ After Fix"]
        A2["G2B̅ ← GS̅ from 74LS148"] --> B2{"Button<br/>pressed?"}
        B2 -->|Yes| C2["GS̅ = LOW → Decoder ON<br/>Correct LED flashes"]
        B2 -->|No| D2["GS̅ = HIGH → Decoder OFF<br/>All LEDs off"]
    end

    style BEFORE fill:#2d1117,stroke:#f85149,color:#eee
    style AFTER fill:#0d1117,stroke:#3fb950,color:#eee
```

> This fix mirrors a real SIEM best practice: **don't generate alerts when there are no events to report.**

---

## 🐛 Troubleshooting

| Problem | Possible Cause | Solution |
|:--------|:---------------|:---------|
| No LED lights up at all | Power not connected | Check 5V supply and GND connections |
| LED stays solid (not flashing) | NE555 not oscillating | Verify capacitor polarity, check R1/R2 connections |
| Wrong LED lights up | Address wires swapped | Verify A0→A, A1→B, A2→C mapping |
| LED 0 always flashing | G2B̅ tied to GND (old design) | Apply the GS̅ fix — connect Pin 14 of 74LS148 to Pin 5 of 74LS138 |
| Multiple LEDs on simultaneously | Short circuit on address lines | Check for solder bridges or misplaced jumper wires |
| Button press not detected | Missing pull-up resistor | Ensure each input pin has a 10kΩ resistor to +5V |
| Flashing too fast/slow | Wrong R or C values | Recalculate using the frequency formula |
| Random flickering | Floating inputs / noise | Add 100nF bypass caps near IC power pins |

---

## 📚 Documentation

Detailed documentation is available in the [`docs/`](docs/) directory:

| Document | Description |
|:---------|:------------|
| [📖 Theory](docs/THEORY.md) | IC theory, truth tables, and active-low logic explained |
| [📌 Pin Diagrams](docs/PIN_DIAGRAMS.md) | Detailed pinout diagrams with ASCII art |
| [🔌 Wiring Guide](docs/WIRING_GUIDE.md) | Step-by-step breadboard wiring instructions |
| [🔄 Modifications](docs/MODIFICATIONS.md) | Design fixes and their rationale |
| [❓ FAQ](docs/FAQ.md) | Frequently asked questions |

Additional directories:

| Directory | Purpose |
|:----------|:--------|
| [`simulation/`](simulation/) | Circuit simulation files (Proteus, Logisim, Tinkercad) |

---

## 🎓 Course Information

| Field | Details |
|:------|:--------|
| **Course** | Digital Logic Design (DLD) — Lab |
| **Semester** | Spring 2026 |
| **Department** | Cyber Security |
| **Project Number** | 05 |
| **Project Title** | Industrial Multi-Zone Critical Alarm Network |
| **Key Concepts** | Priority Encoding, Decoding, Astable Multivibrator, SIEM |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, and distribute this project for educational purposes.

---

## 🙏 Acknowledgments

- **DLD Lab Instructors** — For designing a project that bridges digital electronics and cybersecurity
- **Texas Instruments** — For the 74LS-series datasheets that made this implementation possible
- The open-source hardware community for inspiration and knowledge sharing

---

<p align="center">
  <img src="https://img.shields.io/badge/Built_With-Hardware_❤️-FF4500?style=for-the-badge" alt="Built with Hardware"/>
</p>

<p align="center">
  <sub>⭐ If this project helped you understand priority encoders, decoders, or SIEM concepts — consider giving it a star!</sub>
</p>
# Industrial-Multi-Zone-Critical-Alarm-Network
