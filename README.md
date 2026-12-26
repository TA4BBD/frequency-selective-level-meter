# Frequency-Selective Analog Level Meter (312 Hz – 3.12 kHz)

[![Live Schematic](https://img.shields.io/badge/Live%20Demo-Interactive%20Schematic%20%26%20LED%20Sim-2ea44f?style=flat-square)](https://ta4bbd.github.io/frequency-selective-level-meter/hardware/schematic.html)
![Hardware](https://img.shields.io/badge/Hardware-%C2%B5A741%20%7C%20LM339%20%7C%20LM393-blue?style=flat-square)
![Topology](https://img.shields.io/badge/Filters-4x%20Sallen--Key%20(2nd--Order)-teal?style=flat-square)
![Passband](https://img.shields.io/badge/Passband-312%20Hz%20--%203.12%20kHz-orange?style=flat-square)
![Supply](https://img.shields.io/badge/Supply-%C2%B112V%20Dual%20Rail-red?style=flat-square)
![Enclosure](https://img.shields.io/badge/Enclosure-3D--Printed%20(0--Support%20DFM)-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

A pure-analog **Frequency-Selective Level Meter** designed, hand-soldered on a `150 × 100 mm` perfboard, bench-verified, and housed in a custom parametric 3D-printed test enclosure.

The instrument evaluates whether an incoming sinusoidal signal falls inside a `312 Hz – 3.12 kHz` passband and drives a 5-LED display indicating either **out-of-band frequency alerts** (`FREQ LOW` / `FREQ HIGH`) or **three discrete in-band amplitude tiers** (`LEVEL 1–3`)—a classic analog front-end architecture used in audio mixers, telecom line testers, and vibration monitors.

> **[Launch Live Interactive Schematic & 5-Step LED Simulator](https://ta4bbd.github.io/frequency-selective-level-meter/hardware/schematic.html)**

![Hardware Overview](media/enclosure_overview.jpg)
*Completed Frequency-Selective Level Meter mounted inside its support-free 3D-printed test and transport enclosure.*

---

## Key Engineering Highlights

- **4-Stage Pure Analog Signal Chain:** Integrates four 2nd-order (`-40 dB/decade`) unity-gain Sallen-Key active filters, diode envelope peak detectors ($\tau = 100\text{ ms}$), a resistive threshold ladder, and open-collector LED comparators.
- **Exact $Q = 0.5$ Response Characterization:** Accounts for coincident poles in equal-component unity-gain Sallen-Key stages (`-6 dB` at $f_c$, true `-3 dB` corners at $0.644\,f_c$ and $1.554\,f_c$, and `0.826` / `-1.66 dB` band-pass peak gain at $f_0 \approx 987\text{ Hz}$).
- **Oscillation-Safe Comparator Termination:** Unused section of `LM393` (`U6B`) is statically biased (`Pin 5 -> T1`, `Pin 6 -> GND`, `Pin 7 NC`) to prevent parasitic switching and rail noise.
- **Test-First Hardware Layout:** Standardized edge connectors (`J1` power, `J2` input, `J3` 10-pin diagnostic header exposing `TP1–TP9` & `GND`), IC sockets, color-coded power rails, and local `100 nF` supply decoupling.
- **DFM-Optimized 3D-Printed Enclosure:** Custom housing engineered for **support-free (`0 support`) FDM printing** with direct probe and terminal cutouts for in-case bench testing.

---

## System Architecture

```mermaid
flowchart LR
    IN["Sine Input (J2, High-Z)"] --> LP["U1 (µA741)\n2nd-Order LPF\nfL ≈ 312 Hz (TP1)"]
    IN --> BP1["U2 (µA741)\n2nd-Order HPF\nfL ≈ 312 Hz"] --> BP2["U3 (µA741)\n2nd-Order LPF\nfH ≈ 3.12 kHz (TP2)"]
    IN --> HP["U4 (µA741)\n2nd-Order HPF\nfH ≈ 3.12 kHz (TP3)"]

    LP --> PD1["Peak Detector 1\nD1, C9 (1µF), R9 (100kΩ)\nTP4: VdL"]
    BP2 --> PD2["Peak Detector 2\nD2, C10 (1µF), R10 (100kΩ)\nTP5: VdB"]
    HP --> PD3["Peak Detector 3\nD3, C11 (1µF), R11 (100kΩ)\nTP6: VdH"]

    LAD["+12V Threshold Ladder\nR12–R15 (I ≈ 0.909 mA)\nT1=0.91V | T2=2.55V | T3=4.55V\n(TP7–TP9)"] --> CMP["Open-Collector Comparators\nU5 (LM339) + U6 (LM393)\n1 kΩ Current Limit (~10 mA)"]

    PD1 & PD2 & PD3 --> CMP
    CMP --> LED["5-LED Bar Display\nLED1: FREQ LOW (Red)\nLED2–3: LEVEL 1–2 (Green)\nLED4: LEVEL 3 (Yellow)\nLED5: FREQ HIGH (Red)"]
```

---

## Interactive Circuit Schematic

[![Interactive KiCad-Style Schematic](hardware/schematic_preview.png)](https://ta4bbd.github.io/frequency-selective-level-meter/hardware/schematic.html)

> **[Open Live Interactive Schematic & 5-Step LED Simulator](https://ta4bbd.github.io/frequency-selective-level-meter/hardware/schematic.html)** — Click `TP1–TP9` or any component for bench diagnostics, highlight power/signal nets, simulate all 5 frequency/amplitude LED test steps live, or export high-resolution SVG/PNG.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Filter Resistors (`R1–R8`)** | `5.1 kΩ` (1/4 W, ±5%) |
| **Lower Corner Frequency ($f_L$)** | $\approx 312\text{ Hz}$ (`C1–C4 = 100 nF`) |
| **Upper Corner Frequency ($f_H$)** | $\approx 3.12\text{ kHz}$ (`C5–C8 = 10 nF`) |
| **Band-Pass Center Frequency ($f_0$)** | $\sqrt{f_L \times f_H} \approx 987\text{ Hz}$ (Peak gain: `0.826` / `-1.66 dB`) |
| **Filter Topology** | 4× Unity-Gain Sallen-Key, 2nd-order (`-40 dB/decade`), $Q = 0.5$ |
| **Power Rails** | `±12 V` DC for op-amps (`U1–U4`); `+12 V / GND` single-supply for comparators (`U5–U6`) |
| **Reference Thresholds (`TP7–TP9`)** | $T_1 \approx 0.91\text{ V}$, $T_2 \approx 2.55\text{ V}$, $T_3 \approx 4.55\text{ V}$ |
| **Peak Detector Constant ($\tau$)** | $100\text{ k}\Omega \times 1\text{ }\mu\text{F} = 100\text{ ms}$ (`1N4148`, $V_D \approx 0.6\text{ V}$) |
| **LED Drive Current** | $\approx (12\text{ V} - 2\text{ V}) / 1\text{ k}\Omega \approx 10\text{ mA}$ per channel |
| **Board Footprint & Test Access** | `150 × 100 mm` perfboard (`2.54 mm` grid) + `1×10` header (`TP1–TP9`, `GND`) |

---

## Circuit Design & Equations

### Stage 1 — Active Sallen-Key Filter Bank (`U1–U4`, `µA741`)
All four stages use equal-component unity-gain Sallen-Key sections with corner frequency:

$$f_c = \frac{1}{2\pi R C}$$

Because equal-component unity-gain sections place two coincident real poles ($Q = 0.5$), the magnitude responses are:

$$|H_{LP}(f)| = \frac{1}{1 + (f/f_c)^2}, \qquad |H_{HP}(f)| = \frac{(f/f_c)^2}{1 + (f/f_c)^2}$$

At $f = f_c$, each stage attenuates by `0.5` (`-6 dB`); the true `-3 dB` points occur at $0.644\,f_c$ (`~201 Hz` for LPF) and $1.554\,f_c$ (`~4.85 kHz` for HPF). Cascading the `312 Hz` HPF (`U2`) into the `3.12 kHz` LPF (`U3`) forms the band-pass channel peaking at `0.826` (`-1.66 dB`) at $f_0 \approx 987\text{ Hz}$.

### Stage 2 — Diode Peak Detectors (`D1–D3`, `C9–C11`, `R9–R11`)
Each filter output charges a `1 µF` electrolytic capacitor (`+` lead toward diode cathode) through a `1N4148` diode, yielding a DC envelope $V_d \approx V_{peak} - 0.6\text{ V}$. The `100 kΩ` bleed resistor provides $\tau = 100\text{ ms}$—limiting droop to `~10%` even at `100 Hz` (`10 ms` period).

### Stage 3 — Threshold Ladder (`R12–R15`)
A four-resistor series divider (`8.2 kΩ`, `2.2 kΩ`, `1.8 kΩ`, `1.0 kΩ`) across `+12 V` establishes a ladder current of $I \approx 0.909\text{ mA}$, producing stable references at `TP7` (`0.91 V`), `TP8` (`2.55 V`), and `TP9` (`4.55 V`).

### Stage 4 — Open-Collector Comparators & LEDs (`U5` `LM339`, `U6` `LM393`)
Each detector voltage connects to an inverting (`-`) input and its reference threshold to the non-inverting (`+`) input. When $V_d > T_x$, the open-collector output pulls low and sinks `~10 mA` through the LED and `1 kΩ` series resistor.

| LED | Comparator | `IN−` (Pin) | `IN+` (Pin) | `OUT` (Pin) | Trigger Condition |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LED1 — FREQ LOW (Red)** | `U5A` (`LM339`) | `VdL` (Pin 4) | `T1` (Pin 5) | Pin 2 | `VdL > 0.91 V` |
| **LED2 — LEVEL 1 (Green)** | `U5B` (`LM339`) | `VdB` (Pin 6) | `T1` (Pin 7) | Pin 1 | `VdB > 0.91 V` |
| **LED3 — LEVEL 2 (Green)** | `U5C` (`LM339`) | `VdB` (Pin 8) | `T2` (Pin 9) | Pin 14 | `VdB > 2.55 V` |
| **LED4 — LEVEL 3 (Yellow)** | `U5D` (`LM339`) | `VdB` (Pin 10) | `T3` (Pin 11) | Pin 13 | `VdB > 4.55 V` |
| **LED5 — FREQ HIGH (Red)** | `U6A` (`LM393`) | `VdH` (Pin 2) | `T1` (Pin 3) | Pin 1 | `VdH > 0.91 V` |
| *Unused Section* | `U6B` (`LM393`) | `GND` (Pin 6) | `T1` (Pin 5) | Pin 7 (NC) | Tied off against oscillation |

*Example Operating Point:* At `1 kHz`, `10 Vpp` (`5 V` peak), the band-pass channel outputs $V_{BP} \approx 0.826 \times 5\text{ V} = 4.13\text{ V}$ peak, giving $V_{dB} \approx 3.53\text{ V}$ (`> T1`, `> T2`, `< T3`) so **LEVEL 1 + LEVEL 2** illuminate while LPF/HPF outputs remain below the diode drop (`~0.45 V` peak).

---

## Hardware Build & 3D-Printed Enclosure

### Perfboard Placement & Wiring Standards (`150 × 100 mm`)
- **Signal Flow Layout:** Active filters (`U1–U4`) across the top row; peak detectors, threshold ladder, and comparators (`U5–U6`) across the bottom row; 5-LED bar display along the right edge (`FREQ LOW` to `FREQ HIGH`, bottom to top).
- **Power & Decoupling:** Color-coded rails (`+12 V` Red, `-12 V` Blue, `GND` Black) with local `100 nF` decoupling (`C12` on `+12 V`, `C13` on `-12 V` near op-amps; `C14` on `+12 V` near comparators).
- **BOM:** Full component list available in [`hardware/bom.csv`](hardware/bom.csv).

![Component Placement Layout](hardware/perfboard_layout.png)

### Parametric 3D-Printed Test & Transport Enclosure
Custom housing designed around the `150 × 100 mm` board footprint so the hardware can be **transported safely and probed directly on the bench without removal**:
- `7 mm` under-board clearance for solder joints and wire routing + 4 corner alignment pins.
- `20 mm` top component clearance.
- Precision access cutouts for `J1`/`J2` screw terminals, `J3` oscilloscope probe header, and the 5-LED indicator bank.
- Top lid geometry engineered for **support-free (`0 support`) FDM printing**.
- STL files located in [`hardware/enclosure/`](hardware/enclosure/).

| Assembled Top View | Soldering & Wiring |
| :---: | :---: |
| ![Perfboard Top](media/perfboard_top.jpg) | ![Perfboard Soldering](media/perfboard_solder.jpg) |

---

## Verification & 5-Step Functional Test

Verified with a `±12 V` DC bench supply and a High-Z function generator input monitored on oscilloscope Channel 1 at `J2`:

| Step | Input Signal (`J2`, High-Z) | Active LEDs | All Others Off | Behavior |
| :---: | :--- | :--- | :---: | :--- |
| **1** | `100 Hz`, `5 Vpp` | `FREQ LOW` (Red) | Yes | Below-passband frequency alert |
| **2** | `1 kHz`, `5 Vpp` | `LEVEL 1` (Green) | Yes | In-band, low amplitude |
| **3** | `1 kHz`, `10 Vpp` | `LEVEL 1` + `LEVEL 2` (Green) | Yes | In-band, medium amplitude |
| **4** | `1 kHz`, `15 Vpp` | `LEVEL 1` + `LEVEL 2` + `LEVEL 3` (Yellow) | Yes | In-band, high amplitude |
| **5** | `10 kHz`, `15 Vpp` | `FREQ HIGH` (Red) | Yes | Above-passband frequency alert |

---

## Author

**Yusuf Sefa Durmaz**
- GitHub: [github.com/TA4BBD](https://github.com/TA4BBD)
- LinkedIn: [linkedin.com/in/ysdurmaz](https://linkedin.com/in/ysdurmaz)