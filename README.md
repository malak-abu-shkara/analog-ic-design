# Analog Integrated Circuit Design (Cadence Virtuoso)

Four transistor-level amplifier designs from the *Analog Integrated Circuits* course at Tel Aviv University (course grade: 92).
Each exercise started from a specification, and we chose the topology, sized every transistor, set the operating points and verified the result with DC, AC, transient, noise and stability simulations in **Cadence Virtuoso**.

**Featured design:** [the fully differential amplifier with common-mode feedback](#4-fully-differential-amplifier-with-common-mode-feedback), the most complete design in the course, including its own CMFB loop and full bias and reference circuits.

| # | Design | Key results |
|---|---|---|
| 1 | Ultra-low-power amplifier | 30.4 dB gain, 20.8 kHz bandwidth, 0.95 µW |
| 2 | Wideband linear driver | 25.01 dB gain, 1.01 GHz bandwidth, 165.4 µW |
| 3 | Two-stage Miller OTA | 60 dB gain, 138.9 MHz GBW, CMRR ≈ 60.8 dB |
| 4 | Fully differential amplifier with CMFB | 57.6 dB open-loop gain, 141.1 MHz GBW, 65.4° phase margin, 49.9 ns settling |

---

## 1. Ultra-low-power amplifier
**Goal:** about 30 dB of gain and 20 kHz of bandwidth from a 1.2 V supply while using no more than **1 µW**.

- Two stages: a **common-drain** buffer, so the dominant pole is set by the output of the gain stage, followed by a **common-source** gain stage with a transistor current-source load, biased from a current mirror.
- The 1 µW budget allows at most 833 nA from the 1.2 V supply, so the branch currents were split to stay under that limit. The final circuit draws **789.5 nA**.
- Transistors were sized with DC sweeps to hit target currents of a few hundred nanoamperes while keeping every device in saturation. Long channels (tens of µm) were needed to reach such small currents and to raise the output resistance for gain.

| | Target | Achieved |
|---|---|---|
| DC gain | 30 dB | 30.4 dB |
| 3 dB bandwidth | 20 kHz | 20.8 kHz |
| Power | ≤ 1 µW | 0.95 µW |

| Schematic | Frequency response |
|---|---|
| ![Schematic](images/ex1_schematic.png) | ![Frequency response](images/ex1_frequency_response.png) |

## 2. Wideband linear driver
**Goal:** 25 dB of gain with 1 GHz of bandwidth into a 10 fF load, under 200 µW from a 1 V supply, with harmonics at least 20 dB below the fundamental.

- Multi-stage amplifier with a feedback resistor (R<sub>F</sub>) that sets the gain and extends the bandwidth.
- Linearity was checked with a transient simulation (1 kHz, 20 mV input) and an FFT of the output: the largest harmonic is more than 20 dB below the fundamental.

| | Target | Achieved |
|---|---|---|
| DC gain | 25 ± 0.1 dB | 25.01 dB |
| 3 dB bandwidth | 1 ± 0.02 GHz | 1.01 GHz |
| Power | ≤ 200 µW | 165.4 µW |

| Schematic | Frequency response |
|---|---|
| ![Schematic](images/ex2_schematic.png) | ![Frequency response](images/ex2_frequency_response.png) |

## 3. Two-stage Miller OTA
**Goal:** a high-gain, stable operational transconductance amplifier driving a 10 pF load from a ±1 V supply.

- **Topology:** a differential pair with a current-mirror load (first stage), a common-source second stage and a current-mirror bias network.
- **Compensation:** without compensation the amplifier reached 60 dB and 198 MHz but had a negative phase margin. A **3 pF Miller capacitor** split the poles, and a **2.3 kΩ series resistor**, chosen with a sweep, moved the right-half-plane zero.
- **Verification:** operating point, open-loop gain and phase, stability analysis (stb), CMRR, differential input and output resistance, step response and slew rate, and output noise.

| A<sub>0</sub> | GBW | Phase margin | CMRR | Power | Load |
|---|---|---|---|---|---|
| 60.02 dB | 138.92 MHz | 47.06° | ≈ 60.8 dB | 1.5 mW | 10 pF |

| Schematic | Gain and phase |
|---|---|
| ![Schematic](images/ex3_schematic.png) | ![Gain and phase](images/ex3_gain_phase.png) |

![Differential gain, common-mode gain and CMRR](images/ex3_cmrr.png)

## 4. Fully differential amplifier with common-mode feedback
**Goal:** a fully differential closed-loop amplifier in the **GlobalFoundries BiCMOS8HP** process, from a single 2 V supply, driving 8 pF and settling to within 0.5 mV in under 50 ns, with a phase margin above 65°. Every device, including the bias and reference circuits, had to come from the technology library.

- Two-stage open-loop amplifier with a **capacitive feedback network** that sets the closed-loop gain to 4.
- **Common-mode feedback (CMFB):** an error-amplifier (quad) CMFB loop keeps the output common-mode voltage stable. It was chosen because its loop is faster than a linear-MOSFET CMFB and uses less power than a source-follower CMFB.
- Complete bias and reference circuits designed from technology devices only.

| Closed-loop gain | A<sub>0</sub> | GBW | Phase margin | Settling time | Settling error | Power | Load |
|---|---|---|---|---|---|---|---|
| 3.97 V/V (11.98 dB) | 57.6 dB | 141.11 MHz | 65.43° | 49.9 ns | 0.47 mV | 5.26 mW | 8 pF |

**Full amplifier**

![Full amplifier schematic](images/ex4_schematic.png)

**Common-mode feedback (CMFB) circuit:** an error amplifier compares the average of the two outputs with a reference voltage and adjusts the bias of the output stage, keeping the output common-mode level fixed.

![CMFB schematic](images/ex4_cmfb_schematic.png)

**Bias and reference circuits**, built from technology devices only:

![Bias circuits](images/ex4_bias_circuits.png)

| Open-loop gain | Stability (phase margin 65.43°) |
|---|---|
| ![Open-loop gain](images/ex4_open_loop_gain.png) | ![Stability summary](images/ex4_stability.png) |

---

## Repository structure
```
docs/     Full report of each design exercise (PDF, in Hebrew)
images/   Schematics with operating points and simulation results
```
The Cadence Virtuoso libraries are not included; the designs are documented through the schematics, the device tables in the reports and the simulation results.

## Team
Malak Abu Shkara and Maisam Atamleh, Tel Aviv University. All four exercises were designed together as a pair.

**Tools:** Cadence Virtuoso (schematic, ADE / Maestro, DC, AC, transient, noise and stb analyses), GlobalFoundries BiCMOS8HP (exercise 4)
