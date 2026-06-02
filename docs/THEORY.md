# 📖 Theory — Digital Logic Components

> A comprehensive reference covering the theoretical foundations of each IC used in the Industrial Multi-Zone Critical Alarm Network.

---

## Table of Contents

- [1. Priority Encoder — 74LS148](#1-priority-encoder--74ls148)
- [2. Decoder/Demultiplexer — 74LS138](#2-decoderdemultiplexer--74ls138)
- [3. Astable Multivibrator — NE555 Timer](#3-astable-multivibrator--ne555-timer)
- [4. System Integration](#4-system-integration)
- [5. Cybersecurity SIEM Analogy](#5-cybersecurity-siem-analogy)

---

## 1. Priority Encoder — 74LS148

### What is a Priority Encoder?

A priority encoder is a combinational circuit that encodes the **highest-order active input** into a binary code. Unlike a standard encoder (which assumes only one input is active at a time), a priority encoder handles **multiple simultaneous inputs** by always selecting the highest-priority one.

### Why "Priority"?

In real-world systems, multiple events can occur simultaneously. A standard encoder would produce an undefined output if two inputs were active. A priority encoder resolves this conflict by assigning a **fixed hierarchy** — the input with the highest index always wins.

### Active-Low Logic

The 74LS148 uses **active-low logic** for both inputs and outputs:

- **Inputs:** An input is considered "active" when it is **LOW (0)**, not HIGH (1)
- **Outputs:** The encoded binary output is **inverted** (complemented)
- **Why?** Active-low logic provides better noise immunity in industrial environments and is a TTL-era design convention

> **Important:** When no button is pressed, all inputs are HIGH (pulled up by 10kΩ resistors). The pull-up resistors are essential — without them, inputs would "float" and produce unpredictable behavior.

### Truth Table

| EI̅ | I7̅ | I6̅ | I5̅ | I4̅ | I3̅ | I2̅ | I1̅ | I0̅ | A2̅ | A1̅ | A0̅ | GS̅ | EO̅ |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| H | X | X | X | X | X | X | X | X | H | H | H | H | H |
| L | H | H | H | H | H | H | H | H | H | H | H | H | L |
| L | H | H | H | H | H | H | H | L | H | H | L | L | H |
| L | H | H | H | H | H | H | L | X | H | L | H | L | H |
| L | H | H | H | H | H | L | X | X | H | L | L | L | H |
| L | H | H | H | H | L | X | X | X | L | H | H | L | H |
| L | H | H | H | L | X | X | X | X | L | H | L | L | H |
| L | H | H | L | X | X | X | X | X | L | L | H | L | H |
| L | H | L | X | X | X | X | X | X | L | L | L | L | H |
| L | L | X | X | X | X | X | X | X | L | L | L | L | H |

> **X** = Don't care (can be either HIGH or LOW)  
> **H** = HIGH, **L** = LOW

### Key Output Signals

| Signal | Name | Description |
|:-------|:-----|:------------|
| **A2̅ A1̅ A0̅** | Encoded Output | Inverted binary code of highest-priority active input |
| **GS̅** | Group Signal | Goes LOW when **any** input is active (used to enable the decoder) |
| **EO̅** | Enable Output | Goes LOW when chip is enabled but NO input is active (for cascading) |

---

## 2. Decoder/Demultiplexer — 74LS138

### What is a Decoder?

A decoder is a combinational circuit that converts a **binary code** into a **one-of-N output**. A 3-to-8 decoder takes a 3-bit input (8 possible combinations) and activates exactly **one** of its 8 outputs.

### Enable Logic (The Key to This Project)

The 74LS138 has **three enable inputs** that must ALL be satisfied for the decoder to function:

```
Decoder Active = G1 AND (NOT G2A̅) AND (NOT G2B̅)
```

| Enable Pin | Active State | Our Connection | Purpose |
|:-----------|:-------------|:---------------|:--------|
| G1 | HIGH | +5V (always HIGH) | Always enabled |
| G2A̅ | LOW | NE555 Output | Creates flashing — decoder alternates ON/OFF |
| G2B̅ | LOW | 74LS148 GS̅ | Only enabled when a button is pressed |

**When disabled:** All 8 outputs go HIGH (inactive), and all LEDs turn OFF.

### Truth Table (Enable Logic)

| G1 | G2A̅ | G2B̅ | Result |
|:--:|:----:|:----:|:-------|
| 0 | X | X | All outputs HIGH (disabled) |
| X | 1 | X | All outputs HIGH (disabled) |
| X | X | 1 | All outputs HIGH (disabled) |
| 1 | 0 | 0 | **Normal decoding operation** |

### Output Truth Table (When Enabled)

| C | B | A | Y0̅ | Y1̅ | Y2̅ | Y3̅ | Y4̅ | Y5̅ | Y6̅ | Y7̅ |
|:-:|:-:|:-:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 0 | 0 | 0 | **L** | H | H | H | H | H | H | H |
| 0 | 0 | 1 | H | **L** | H | H | H | H | H | H |
| 0 | 1 | 0 | H | H | **L** | H | H | H | H | H |
| 0 | 1 | 1 | H | H | H | **L** | H | H | H | H |
| 1 | 0 | 0 | H | H | H | H | **L** | H | H | H |
| 1 | 0 | 1 | H | H | H | H | H | **L** | H | H |
| 1 | 1 | 0 | H | H | H | H | H | H | **L** | H |
| 1 | 1 | 1 | H | H | H | H | H | H | H | **L** |

> **Note:** Outputs are **active-LOW** — the selected output goes LOW while all others remain HIGH.

---

## 3. Astable Multivibrator — NE555 Timer

### What is Astable Mode?

In astable mode, the NE555 timer operates as a **free-running oscillator**, producing a continuous square wave without any external trigger. It has **no stable state** — it continuously oscillates between HIGH and LOW.

### How It Works

1. **Charging Phase (Output HIGH):**
   - Current flows through R1 and R2 to charge capacitor C
   - When C reaches ⅔ VCC (threshold), the internal flip-flop resets
   - Output goes LOW

2. **Discharging Phase (Output LOW):**
   - Capacitor discharges through R2 and the discharge transistor (Pin 7)
   - When C drops to ⅓ VCC (trigger), the internal flip-flop sets
   - Output goes HIGH
   - Cycle repeats

### Formulas

**Frequency:**
```
           1.44
f = ─────────────────
    (R1 + 2·R2) × C
```

**Time HIGH (t₁):**
```
t₁ = 0.693 × (R1 + R2) × C
```

**Time LOW (t₂):**
```
t₂ = 0.693 × R2 × C
```

**Duty Cycle:**
```
         R1 + R2
D = ─────────────── × 100%
     R1 + 2·R2
```

### Our Circuit Values

| Parameter | Value | Calculated |
|:----------|:------|:-----------|
| R1 | 1 kΩ | — |
| R2 | 10 kΩ | — |
| C | 10 µF | — |
| **Frequency** | — | **6.86 Hz** |
| **Period** | — | **145.8 ms** |
| **t₁ (HIGH)** | — | **76.2 ms** |
| **t₂ (LOW)** | — | **69.3 ms** |
| **Duty Cycle** | — | **52.4%** |

> The ~7 Hz frequency creates a visible flashing effect. If you want a slower flash, increase C or R2. For faster, decrease them.

---

## 4. System Integration

### How All Three ICs Work Together

```
┌──────────────────────────────────────────────────────────────────┐
│                         SIGNAL FLOW                              │
│                                                                  │
│  [Button Press]                                                  │
│       │                                                          │
│       ▼                                                          │
│  ┌──────────┐    3-bit code    ┌──────────┐    Active-LOW    ┌──┐│
│  │ 74LS148  │ ──────────────── │ 74LS138  │ ──────────────── │LED│
│  │ Encoder  │  A2̅, A1̅, A0̅   │ Decoder  │    output        └──┘│
│  └──────────┘                  └──────────┘                      │
│       │                              ▲                           │
│       │ GS̅ (enable)                 │                           │
│       └──────────────────────────────┤                           │
│                                      │                           │
│                              ┌──────────┐                        │
│                              │  NE555   │ (clock enable)         │
│                              │  Timer   │                        │
│                              └──────────┘                        │
└──────────────────────────────────────────────────────────────────┘
```

### Timing Diagram

```
NE555 Output:   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
                │   │   │   │   │   │   │   │   │   │
            ────┘   └───┘   └───┘   └───┘   └───┘   └───

Button Press:       ┌───────────────────────────────┐
(Active LOW)        │         BUTTON HELD            │
            ────────┘                               └────

GS̅ Output:         ┌───────────────────────────────┐
(Active LOW)        │           GS̅ LOW              │
            ────────┘                               └────

LED (result):       ┌───┐   ┌───┐   ┌───┐   ┌───┐
                    │   │   │   │   │   │   │   │
            ────────┘   └───┘   └───┘   └───┘   └───────
                    ↑ LED flashes only while button is held
```

---

## 5. Cybersecurity SIEM Analogy

### What is SIEM?

**SIEM (Security Information and Event Management)** is a cybersecurity solution that collects, correlates, and prioritizes security events from across an organization's IT infrastructure. Examples include:

- **Splunk Enterprise Security**
- **IBM QRadar**
- **Microsoft Sentinel**
- **Elastic Security**

### How This Circuit Maps to SIEM

```
┌─────────────────────────────────────────────────────────────┐
│                    SIEM ARCHITECTURE                         │
│                                                              │
│  ┌────────────┐                                              │
│  │ Firewall   │──┐                                           │
│  │ Logs       │  │     ┌──────────────┐    ┌─────────────┐  │
│  ├────────────┤  ├────▶│  Correlation │───▶│  SOC Alert   │  │
│  │ IDS/IPS    │──┤     │  Engine      │    │  Dashboard   │  │
│  │ Alerts     │  │     │              │    │              │  │
│  ├────────────┤  │     │ (Prioritizes │    │ (Shows most  │  │
│  │ Endpoint   │──┤     │  by severity)│    │  critical    │  │
│  │ Events     │  │     └──────────────┘    │  alert)      │  │
│  ├────────────┤  │           ↕              └─────────────┘  │
│  │ Auth       │──┘     ┌──────────────┐          ↕           │
│  │ Failures   │        │  74LS148     │    ┌─────────────┐  │
│  └────────────┘        │  Encoder     │    │  74LS138    │  │
│       ↕                └──────────────┘    │  Decoder    │  │
│  ┌────────────┐                            │  + LEDs     │  │
│  │ 8 Push     │                            └─────────────┘  │
│  │ Buttons    │                                              │
│  └────────────┘                                              │
└─────────────────────────────────────────────────────────────┘
```

### Severity Mapping

| SIEM Severity | Priority | Circuit Zone | Example Cyber Event |
|:--------------|:---------|:-------------|:--------------------|
| 🔴 Critical | Highest | Zone 7 | Active ransomware encryption |
| 🟠 High | ↑ | Zone 6 | Privilege escalation detected |
| 🟡 Medium-High | ↑ | Zone 5 | Lateral movement observed |
| 🟡 Medium | ↑ | Zone 4 | Suspicious outbound traffic |
| 🔵 Medium-Low | ↑ | Zone 3 | Multiple failed logins |
| 🔵 Low | ↑ | Zone 2 | Port scan detected |
| ⚪ Informational | ↑ | Zone 1 | New device on network |
| ⚪ Debug | Lowest | Zone 0 | Routine log entry |

### Key Insight

> Just as this circuit **suppresses** lower-priority alarms when a higher-priority zone triggers, a SIEM system **suppresses** informational alerts when a critical incident is in progress — ensuring analysts focus on what matters most.

---

<p align="center">
  <sub>📚 For more details, see the <a href="../README.md">main README</a> or the <a href="PIN_DIAGRAMS.md">Pin Diagrams</a> reference.</sub>
</p>
