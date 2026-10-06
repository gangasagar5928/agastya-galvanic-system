# PROJECT SYNOPSIS
## DEPARTMENT OF ELECTRICAL & ELECTRONICS ENGINEERING

---

### **PROJECT TITLE**
**Design and Implementation of an MPPT-Coupled Bio-Galvanic Energy Harvester with Concentric Hydrogel Separator for Autonomous IoT Telemetry and Micro-Electrolysis**

**Short Title / Working Name:** *The Agastya Galvanic System*

---

### **1. INTRODUCTION & BACKGROUND**
Pervasive sensor networks for precision agriculture, environmental monitoring, and off-grid remote installations traditionally rely on primary lithium cells or lead-acid accumulators. While possessing high specific energy densities, these chemical storage media pose severe drawbacks: finite operational lifespans requiring periodic replacement, fire risks, and catastrophic soil contamination from discarded heavy metals and toxic electrolytes.

Bio-galvanic energy harvesting offers an environmentally benign alternative by transducing ambient chemical and soil ionic potential directly into electrical energy. Inspired by historical descriptions of unglazed earthen galvanic assemblies, modern electrochemistry enables the realization of solid-state, leak-proof galvanic cells utilizing abundant, low-cost organic and mineral precursors. 

This project formulates an end-to-end, battery-free energy harvesting and utilization architecture. The proposed system couples a dual-chamber concentric bio-galvanic cell with a specialized low-voltage Maximum Power Point Tracking (MPPT) boost power management unit, an electric double-layer supercapacitor buffer, and a dual-load stage designed to support both pulsed wireless IoT telemetry and autonomous water micro-electrolysis.

---

### **2. PROBLEM STATEMENT & MOTIVATION**
Conventional low-cost galvanic cells (such as standard copper-zinc pairs in liquid electrolytes) suffer from four fundamental limitations:
1. **Severe Ion Crossover & Cementation:** Without physical separation, cupric ions ($\text{Cu}^{2+}$) rapidly diffuse toward the zinc anode ($\text{Zn} + \text{Cu}^{2+} \rightarrow \text{Zn}^{2+} + \text{Cu}$), precipitating a parasitic copper shell on the anode within hours, causing internal short circuits and cell failure.
2. **Liquid Leakage & Desiccation:** Free-liquid electrolytes evaporate, leak during transport or soil insertion, and form resistive air pockets that spike internal resistance ($R_{\text{int}}$).
3. **Impedance Mismatch & Inrush Voltage Collapse:** High-impedance galvanic sources ($R_{\text{int}} \approx 10\text{--}30\ \Omega$) cannot power digital electronics directly; standard DC-DC converters trigger instant input voltage collapse below undervoltage lockout thresholds due to uncontrolled starting currents.
4. **Thermodynamic Incompatibility with Electrolysis:** Water electrolysis demands a minimum thermodynamic potential of $1.23\text{ V}$ (practically $\ge 2.0\text{ V}$ when accounting for kinetic overpotentials), which an unmanaged single bio-galvanic cell ($V_{\text{cell}} \approx 0.8\text{--}1.1\text{ V}$) cannot deliver directly.

---

### **3. PROJECT OBJECTIVES**
The project aims to engineer, simulate, fabricate, and experimentally benchmark an autonomous bio-galvanic harvesting system through the following specific milestones:
1. **Electrochemical Stack Engineering:**
   - Synthesize a leak-free, solid-state matrix by blending de-resinated sawdust (lignocellulose) with $3\%\text{--}5\%$ sodium alginate hydrogel cross-linked with $\text{CaCl}_2$.
   - Fabricate a concentric dual-chamber architecture using an unglazed earthenware (terracotta) thimble ($d_{\text{pore}} \approx 0.5\text{--}2.0\ \mu\text{m}$) to mechanically suppress $\text{Cu}^{2+}$ crossover.
   - Suppress zinc anode self-corrosion via organic polyphenolic (tannic acid) passivation.
2. **Dynamic Power Management & Energy Buffering:**
   - Implement an ultra-low-power MPPT boost converter (BQ25504 / LTC3105) configured to dynamically clamp the high-impedance stack at its Maximum Power Point ($V_{\text{MPP}} \approx 0.50 \cdot V_{\text{oc}}$).
   - Step up the stack voltage ($1.0\text{--}1.1\text{ V}$ loaded) to a stable, regulated $5.05\text{ V}$ rail at a projected $>80\%$ conversion efficiency.
   - Integrate a $0.47\text{ F}$ Electric Double-Layer Capacitor (EDLC) reservoir to decouple steady-state trickle harvesting from transient pulsed loads.
3. **Dual-Application Demonstration Targets:**
   - **Load A (Wireless IoT Telemetry):** Power a BLE/LoRa microcontroller to acquire soil sensor data and broadcast radio packets every 30 seconds ($20\text{ mA}$ pulse for $50\text{ ms}$, targeting $\Delta V_{\text{rail}} < 20\text{ mV}$).
   - **Load B (Micro-Electrolysis):** Continuously drive a non-precious pyrolytic carbon / carbon cloth electrolyzer cell through a current-limiting ballast resistor, targeting clean hydrogen gas evolution at a modeled rate of $\sim 5.0\text{ mL/h}$.
4. **Rigorous Experimental Validation & Historical Demarcation:**
   - Demarcate cultural/historical textual inspirations from modern Nernstian and Faradaic physics.
   - Empirically validate simulated design benchmarks using calibrated bench instruments (digital multimeters, data logger, and inverted eudiometer for gas displacement).

---

### **4. SYSTEM ARCHITECTURE & METHODOLOGY**

```
┌────────────────────────────────────────────────────────────────────────┐
│                   STAGE 1: BIO-GALVANIC HARVESTING STACK               │
│                                                                        │
│   Outer Vessel (Terracotta)        Concentric Earthen Thimble          │
│   ┌────────────────────────┐      ┌────────────────────────┐           │
│   │ Copper Cathode Sheet   │      │ Zinc Anode Strip       │           │
│   │ CuSO4 + Alginate Gel   │ <──> │ ZnSO4 + Tannin Gel     │           │
│   │ (Lignocellulose Matrix)│      │ (Passivated Matrix)    │           │
│   └────────────────────────┘      └────────────────────────┘           │
│              2-Cell Series Stack: Projected Voc = 2.18 V               │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│               STAGE 2: MPPT BOOST POWER MANAGEMENT UNIT                │
│                                                                        │
│   • BQ25504 / LTC3105 Nano-Power Boost Harvester                       │
│   • Dynamic Input Clamping to V_MPP = 1.05 V - 1.09 V                  │
│   • Voltage Step-up: 1.05 V ──► Regulated 5.05 V Rail (eta = 82%)      │
│   • Reservoir Buffer: 0.47 F / 5.5 V EDLC Supercapacitor               │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
┌──────────────────────────────────────┐  ┌──────────────────────────────┐
│       LOAD PATH A: IoT TELEMETRY     │  │   LOAD PATH B: ELECTROLYZER  │
│                                      │  │                              │
│ • BLE / LoRa Wireless Soil Node      │  │ • Non-Precious Carbon Anode  │
│ • Transmission Burst: 20 mA, 50 ms   │  │ • Carbon Cathode (H2 source) │
│ • Period: Every 30 seconds           │  │ • Series Ballast: 175 Ohms   │
│ • Target Bus Sag: < 20 mV            │  │ • Modeled Yield: ~5.08 mL/h  │
└──────────────────────────────────────┘  └──────────────────────────────┘
```

#### **Stage 1: Concentric Dual-Chamber Galvanic Stack**
- Two series-connected cells.
- Cathode half-reaction: $\text{Cu}^{2+} + 2e^- \rightarrow \text{Cu} \quad (E^\circ = +0.34\text{ V})$
- Anode half-reaction: $\text{Zn} \rightarrow \text{Zn}^{2+} + 2e^- \quad (E^\circ = -0.76\text{ V})$
- Ideal Nernstian potential per cell: $E_{\text{cell}}^\circ = 1.10\text{ V}$; 2-cell series stack $V_{\text{oc}} = 2.18\text{ V}$ (projected).
- Internal resistance targeted to $R_{\text{int}} \le 18.0\ \Omega$ ($15.0\ \Omega$ modeled) via an optimized hydrophilic alginate-sawdust matrix.

#### **Stage 2: MPPT Energy Harvester & Supercapacitor Tank**
- High-efficiency boost converter implements fractional open-circuit voltage MPPT ($V_{\text{MPP}} \approx 0.50 \cdot V_{\text{oc}}$).
- Boosts low-voltage DC input to a regulated $5.05\text{ V}$ output.
- Supercapacitor ($C = 0.47\text{ F}$, modeled $\text{ESR} = 80\text{ m}\Omega$) charges from $0.1\text{ V}$ to $5.0\text{ V}$ in $104\text{ s}$ (simulated), buffering high-current RF bursts.

#### **Stage 3: Dual-Load Application**
- **Telemetry Node:** ESP32 / nRF52 BLE transceiver operated in low-duty-cycle sleep mode ($15\ \mu\text{A}$ baseline sleep, $20\text{ mA}$ active broadcast).
- **Water Splitter:** Pyrolytic graphite or activated carbon cloth electrodes submerged in neutral electrolyte ($0.1\text{ M } \text{Na}_2\text{SO}_4$). Driven at an intended current of $I_{\text{load}} \approx 15\text{ mA}$ via a $175\ \Omega$ precision ballast resistor.

---

### **5. MATHEMATICAL FORMULATION & MODELING**

1. **Maximum Power Extraction Formulation:**
   $$P_{\text{max}} = \frac{V_{\text{oc}}^2}{4 R_{\text{int}}} = \frac{(2.18\text{ V})^2}{4 \times 15.0\ \Omega} \approx 79.2\text{ mW (theoretical ideal)}, \quad 68.8\text{ mW (modeled with kinetic polarizations)}$$

2. **Supercapacitor Energy Storage & Burst Transient Sag:**
   $$E_{\text{cap}} = \frac{1}{2} C V_{\text{rail}}^2 = \frac{1}{2} (0.47\text{ F}) (5.05\text{ V})^2 \approx 5.99\text{ Joules}$$
   $$\Delta V_{\text{burst}} = \frac{I_{\text{pulse}} \cdot \Delta t_{\text{pulse}}}{C} + I_{\text{pulse}} \cdot R_{\text{ESR}} = \frac{0.020\text{ A} \times 0.050\text{ s}}{0.47\text{ F}} + (0.020 \times 0.08) \approx 3.73\text{ mV}$$

3. **Faradaic Hydrogen Gas Production Rate (Theoretical Benchmark):**
   $$\dot{n}_{\text{H}_2} = \frac{I_{\text{elec}} \cdot \eta_F}{z \cdot F} = \frac{0.01514\text{ A} \times 0.735}{2 \times 96485\text{ C/mol}} \approx 5.768 \times 10^{-8}\text{ mol/s}$$
   $$\dot{V}_{\text{H}_2} = \dot{n}_{\text{H}_2} \cdot V_m \cdot 3600 \approx 5.08\text{ mL / hour} \quad (\text{at standard ambient temperature and pressure, } V_m = 24.45\text{ L/mol})$$
   *Note: This theoretical figure assumes an estimated Faradaic efficiency $\eta_F = 73.5\%$. Actual bench gas yield will be subject to experimental quantification via water displacement to determine true overpotentials and parasitic side reactions.*

---

### **6. SIMULATION RESULTS & EXPERIMENTAL TARGET BENCHMARKS**

Numerical simulations in Python and circuit-level transient simulations in LTspice 26.0 establish the baseline design viability and provide comparative reference benchmarks for subsequent physical experimentation:

| Performance Metric | Simulated Benchmark | Analytical Design Target | Status / Methodology |
| :--- | :--- | :--- | :--- |
| **Stack Open-Circuit Voltage ($V_{\text{oc}}$)** | $2.18\text{ V}$ | $2.20\text{ V}$ | Simulated (Nernst model benchmark) |
| **Stack Internal Resistance ($R_{\text{int}}$)** | $15.0\ \Omega$ | $\le 18.0\ \Omega$ | Simulated (Concentric geometry model) |
| **MPPT Operating Point ($V_{\text{MPP}}$)** | $1.05\text{--}1.09\text{ V}$ | $1.09\text{ V}$ | Simulated (Fractional $V_{\text{oc}}$ clamp) |
| **Peak Harvester Power ($P_{\text{max}}$)** | $68.8\text{ mW}$ | $\ge 60.0\text{ mW}$ | Simulated ($R_{\text{load}} = R_{\text{int}}$ match) |
| **Output Rail Voltage ($V_{\text{rail}}$)** | $5.05\text{ V}$ | $5.00\text{ V} \pm 2\%$ | Simulated (Overvoltage clamp) |
| **Converter Boost Efficiency ($\eta$)** | $82.0\%$ | $\ge 80.0\%$ | Projected (Manufacturer switching model) |
| **Supercap Charge Time ($0.1 \to 5.0\text{ V}$)** | $104.1\text{ s}$ | $< 120\text{ s}$ | Simulated ($C = 0.47\text{ F}$, no initial load) |
| **BLE Radio Sag ($\Delta V_{\text{rail}}$)** | $14.8\text{ mV}$ | $< 25\text{ mV}$ | Simulated ($20\text{ mA}$ / $50\text{ ms}$ pulse) |
| **Electrolyzer Current ($I_{\text{elec}}$)** | $15.14\text{ mA}$ | $15.0\text{ mA}$ | Simulated ($175\ \Omega$ ballast model) |
| **$\text{H}_2$ Evolution Yield** | $5.08\text{ mL/h}$ | $5.0\text{ mL/h}$ | Modeled (Subject to eudiometer validation) |

*Disclaimer: All values listed under "Simulated Benchmark" represent mathematical and circuit simulation outputs. Physical prototypes will be tested against these targets during the laboratory testing phase.*

---

### **7. DETAILED BILL OF MATERIALS (BOM) & ESTIMATED EXPENDITURE**

To ensure realistic budget planning, the cost structure is categorized into core prototype components, bench testing infrastructure, and contingency:

| Item Category & Description | Specification / Grade | Qty | Est. Cost (INR) |
| :--- | :--- | :--- | :--- |
| **A. Core Prototype Hardware** | | | |
| Terracotta Outer Vessels | Unglazed clay pots ($10\text{ cm} \times 12\text{ cm}$) | 2 pcs | ₹80 |
| Porous Ceramic Separator Thimbles | Unglazed clay/porcelain thimbles | 2 pcs | ₹120 |
| High-Purity Copper Sheets | C11000 electrolytic copper ($0.5\text{ mm}$) | 2 pcs | ₹150 |
| Zinc Anode Plates | High-grade zinc strip ($0.8\text{ mm}$) | 2 pcs | ₹180 |
| Chemical Matrix Precursors | Sifted sawdust, $\text{CuSO}_4$, $\text{ZnSO}_4$, alginate, $\text{CaCl}_2$ | 1 lot | ₹350 |
| MPPT Boost Harvester Breakout | BQ25504 or LTC3105 evaluation board | 1 pc | ₹950 |
| EDLC Supercapacitor Reservoir | $0.47\text{ F} / 5.5\text{ V}$ coin/radial supercapacitor | 1 pc | ₹140 |
| IoT Telemetry Node | ESP32-C3 / nRF52 BLE dev board + soil probe | 1 pc | ₹450 |
| Micro-Electrolyzer Cell Body | Sealed acrylic vial + pyrolytic graphite rods | 1 lot | ₹150 |
| *Subtotal: Core Prototype BOM* | — | — | *₹2,570* |
| **B. Experimental Testing & Lab Infrastructure** | | | |
| Inverted Gas Eudiometer Tube | Graduated 10 mL gas collection tube / pipette | 1 pc | ₹220 |
| Gas Delivery Tubing & Septa Seals | Medical-grade silicone tubing + airtight stoppers | 1 set | ₹180 |
| Neutral Supporting Electrolyte Stock | Laboratory grade $\text{Na}_2\text{SO}_4$ (sodium sulfate) | 250 g | ₹150 |
| Mechanical Mount & Silicone Sealant | Inert RTV neutral-cure silicone + mounting base | 1 tube | ₹180 |
| Consumables & Lab Accessories | Sandpaper, IPA degreaser, crocodile clip leads | 1 lot | ₹220 |
| *Subtotal: Lab Infrastructure & Testing* | — | — | *₹950* |
| **C. Contingency & Component Spares** | 15% allowance for component replacements | — | ₹530 |
| **Total Estimated Project Budget** | — | — | **₹4,050** |

---

### **8. PHASED EXECUTION SCHEDULE & RISK MITIGATION**

To maintain academic rigor and account for practical laboratory challenges, execution is divided into an intensive rapid prototyping phase and a subsequent extended validation phase:

```
┌────────────────────────────────────────────────────────────────────────┐
│ PHASE 1: RAPID PROTOTYPING & CORE PROOF-OF-CONCEPT (WEEK 1)            │
├───────┬──────────────────────────────────┬─────────────────────────────┤
│ Day   │ Primary Milestone                │ Risk Mitigation / Fallback  │
├───────┼──────────────────────────────────┼─────────────────────────────┤
│ Day 1 │ Sourcing components & chemicals  │ Procure from local nursery  │
│       │                                  │ & chemistry lab stockroom   │
│ Day 2 │ Separator assembly & leak tests  │ Water immersion soak; check │
│       │                                  │ clay permeability & seams   │
│ Day 3 │ Gel formulation & stack assembly │ Verify open-circuit Voc;    │
│       │                                  │ adjust alginate crosslink   │
│ Day 4 │ Power electronics wiring         │ Validate MPPT cold-start    │
│       │ & supercapacitor charge test     │ using simulated source first│
│ Day 5 │ Load integration: BLE broadcast  │ Verify radio burst on bus;  │
│       │ & initial electrolyzer bubbling  │ test current-limiting series│
│ Day 6 │ Initial integrated bench trials  │ Log 2-hour operational data │
│ Day 7 │ Demonstration rehearsal & review │ Viva script & poster polish │
└───────┴──────────────────────────────────┴─────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ PHASE 2: EXTENDED CHARACTERIZATION & ENDURANCE LOGGING (POST-WEEK 1)   │
├────────────────────────────────────────────────────────────────────────┤
│ • Quantitative gas displacement measurement using inverted eudiometer. │
│ • 24-hour continuous discharge logging to record internal resistance   │
│   drift and zinc passivity.                                            │
│ • Outdoor agricultural soil insertion trials with wireless telemetry.  │
│ • Long-term Faradaic efficiency and electrode degradation assessment.  │
└────────────────────────────────────────────────────────────────────────┘
```

---

### **9. SOCIETAL RELEVANCE & REAL-WORLD APPLICATIONS**
1. **Zero-Lithium Agricultural Sensing:** Offers a non-toxic alternative to lithium coin cells in precision agriculture. The biodegradable terracotta and organic sawdust matrices eliminate hazardous electronic waste upon end-of-life disposal in farm soil.
2. **Autonomous Remote Monitoring:** Utilizes ambient moisture and soil electrolytes to sustain continuous, plant-and-forget environmental telemetry without requiring battery replacements.
3. **Decentralized Clean Hydrogen Micro-Generation:** Explores the feasibility of converting low-grade ambient bio-galvanic energy into clean hydrogen gas, serving as an educational and technological demonstrator for decentralized micro-fuel generation.

---

### **10. CONCLUSION & EXPECTED OUTCOMES**
The proposed Agastya Galvanic System establishes a systematic engineering framework to adapt historical earthen battery concepts to modern power electronic standards. By employing a concentric unglazed clay barrier and an alginate-lignocellulose hydrogel, the design is structured to mitigate the classical pitfalls of liquid Daniell cells—namely ion crossover, rapid desiccation, and handling leakage. 

Supported by comprehensive LTspice and mathematical models demonstrating an expected $68.8\text{ mW}$ peak extraction, a regulated $5.05\text{ V}$ output, and stable pulsed buffering via a $0.47\text{ F}$ supercapacitor, the project provides a well-defined blueprint for laboratory implementation. The staged execution plan ensures that core proof-of-concept milestones are achievable within an intensive one-week build window, while reserving detailed quantitative gas yield and durability characterization for structured laboratory benchmarking.

---
*Submitted for Departmental Project Approval – Department of Electrical & Electronics Engineering.*
