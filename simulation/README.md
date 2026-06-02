# 🔬 Simulation Files

> This directory is reserved for circuit simulation files. Use these tools to simulate, test, and verify the circuit before (or without) building the physical hardware.

---

## Recommended Simulation Tools

### 1. Proteus ISIS (Recommended)

**Best for:** Accurate TTL IC simulation with real component models.

| Feature | Details |
|:--------|:--------|
| **Platform** | Windows |
| **License** | Commercial (student licenses available) |
| **File format** | `.DSN` |
| **IC Library** | Full 74LS series, NE555, LEDs, buttons |

**How to simulate:**
1. Open Proteus ISIS
2. Place NE555, 74LS148, 74LS138 from the component library
3. Wire according to the [Wiring Guide](../docs/WIRING_GUIDE.md)
4. Add virtual instruments (oscilloscope on NE555 output)
5. Run simulation → press virtual buttons → observe LED behavior

---

### 2. Logisim / Logisim Evolution (Free)

**Best for:** Educational logic design — simple, free, and cross-platform.

| Feature | Details |
|:--------|:--------|
| **Platform** | Windows, macOS, Linux |
| **License** | Open Source (GPL) |
| **File format** | `.circ` |
| **Download** | [github.com/logisim-evolution/logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) |

**How to simulate:**
1. Download and install Logisim Evolution
2. Use the built-in Priority Encoder and Decoder components
3. Build the circuit using the gate-level or IC-level components
4. Use the "hand" tool to toggle inputs
5. Observe outputs in real-time

> [!NOTE]
> Logisim may not have exact 74LS148/138 models, but it has generic priority encoder and decoder components that function identically.

---

### 3. Tinkercad Circuits (Free, Browser-Based)

**Best for:** Quick prototyping without installing any software.

| Feature | Details |
|:--------|:--------|
| **Platform** | Any web browser |
| **License** | Free (Autodesk account required) |
| **URL** | [tinkercad.com/circuits](https://www.tinkercad.com/circuits) |

**How to simulate:**
1. Go to Tinkercad → Circuits → Create New Circuit
2. Drag components from the sidebar (ICs, buttons, LEDs, resistors)
3. Wire according to the project schematic
4. Click "Start Simulation"
5. Click virtual buttons to test

> [!TIP]
> Tinkercad has a limited IC library. You may need to build the encoder/decoder using basic gates, or use the available 74-series chips in their library.

---

### 4. Multisim (NI)

**Best for:** Industry-standard simulation with advanced analysis tools.

| Feature | Details |
|:--------|:--------|
| **Platform** | Windows |
| **License** | Commercial (student edition available) |
| **File format** | `.ms14` |
| **Manufacturer** | National Instruments |

**How to simulate:**
1. Open Multisim
2. Place components from the TTL library
3. Wire the circuit
4. Use the virtual oscilloscope to verify NE555 output
5. Use the logic analyzer to verify encoder outputs
6. Run simulation and test with interactive buttons

---

## Contributing Simulation Files

If you've simulated this circuit in any of the above tools, consider contributing your files:

1. Save your simulation file
2. Place it in this `simulation/` directory with a clear name:
   - `alarm_network_proteus.DSN`
   - `alarm_network_logisim.circ`
3. Include a screenshot of the working simulation in `assets/`
4. Submit a Pull Request

See [CONTRIBUTING.md](../CONTRIBUTING.md) for full contribution guidelines.

---

<p align="center">
  <sub>🔧 Build it virtually first, then build it physically!</sub>
</p>
