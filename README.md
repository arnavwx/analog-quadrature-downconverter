# Analog Quadrature Downconverter

A ~150 kHz analog I/Q quadrature downconverter designed and simulated in **LTspice** and built on a breadboard using discrete components. The system pairs a dual-op-amp quadrature local oscillator with two NMOS switching mixers, passive first-order RC low-pass filters, and common-source NMOS output stages.

**Tools & Hardware:** `LTspice`  · `UA741 op-amp`  · `Oscilloscope` 

## Key Results

- **Quadrature Oscillator ([ltspice/oscillator.asc](ltspice/oscillator.asc)):** Oscillates at **148.01 kHz** in LTspice with **1.05 Vpp** (`out1`) and **1.04 Vpp** (`out2`) amplitudes and an **83.0°** I/Q phase separation. Bench measurements on the breadboard prototype capture **162.76 kHz / 82.2°** (`1.07 Vpp`, `960 mVpp`) and **157.00 kHz** (`-10.1 dBV` fundamental).
- **Dual NMOS Switching Mixers ([ltspice/mixer.asc](ltspice/mixer.asc)):** Driven at `f_LO = 150 kHz` (`1.0 Vpp` AC-coupled, `V_bias = 1.0 V`) with `100 mVpk` RF across `145–155 kHz`, the mixers produce **28.55–28.56 mVpp** IF outputs (`-16.9 dB` conversion loss) with **±90.0°** sideband phase inversion (`-90.0°` for `f_RF < f_LO`, `+90.0°` for `f_RF > f_LO`). On the bench with two function generators, the mixer produces a **4.98 kHz** (`ΔX = 201 µs`) IF beat envelope.
- **Passive RC Low-Pass Filter ([ltspice/low-pass-filter.asc](ltspice/low-pass-filter.asc)):** The `470 Ω / 100 nF` RC section has a **3.39 kHz** `-3 dB` cutoff (`-45.0°`) standalone and **~2.80 kHz** under mixer and output-stage loading.
- **Complete Downconverter ([ltspice/downconverter.asc](ltspice/downconverter.asc)):** With the `147.91 kHz` oscillator and `150 kHz` RF input (`f_IF = 2.09 kHz`), the filtered baseband nodes (`I1`, `Q1`) deliver **30.5 mVpp** at **+83.4°** phase separation. The `W = 10 µm, L = 180 nm` common-source output stages (`M7`, `M8`) provide **4.36×** gain (**132.7 mVpp** / **132.2 mVpp** at `Iout` / `Qout`). On the breadboard, discrete NMOS and BJT common-emitter amplifier stages did not achieve the `400 mVpp` output target.

---

## Complete System Schematic

![Complete Analog Quadrature Downconverter Schematic](ltspice/schematics/downconverter-schematic.png)

*Complete QDC schematic ([ltspice/downconverter.asc](ltspice/downconverter.asc)).*

---

## Signal Flow

![System Block Diagram](ltspice/schematics/system-block-diagram.png)

1. **Quadrature Local Oscillator (`U1`, `U2`):** Dual `UA741` integrators (`±12 V` rails) with anti-parallel `1N4148` diode-resistor clippers (`D1–D4`, `1 kΩ`) generate two ~1 Vpp quadrature tones (`1` / `out1` and `2` / `out2`).
2. **Unity-Gain Buffers (`U3`, `U4`):** `UA741` voltage followers decouple the oscillator outputs from the mixer gate-bias networks and probe/gate capacitances.
3. **Dual NMOS Mixers (`M1`, `M3`):** `TSMC 180 nm` NMOS switches (`W = 10 µm, L = 180 nm`) receive the RF input at their sources (`100 mVpk`), AC-coupled LO (`Cc = 1 µF`) plus DC bias (`Vbias = 1 V`, `Rbias = 100 kΩ`) at their gates, and drive `RL = 1 kΩ` load resistors at drains `Iif` and `Qif`.
4. **First-Order RC Low-Pass Filters (`R12/C7`, `R1/C15`):** `470 Ω` and `100 nF` passive RC sections attenuate the sum frequency (`f_RF + f_LO`) and LO/RF feedthrough, yielding baseband signals `I1` and `Q1`.
5. **Common-Source Output Stages (`M7`, `M8`):** AC-coupled (`1 µF` input, `22 µF` output) NMOS common-source amplifiers biased from `1.8 V` (`30 kΩ / 10 kΩ` gate divider, `70 kΩ` drain load, `100 Ω || 10 µF` source degeneration) drive outputs `Iout` and `Qout` across `1 MΩ` probe loads.

---

## Implementation Decisions

### 1. Oscillator Topology, Amplitude Limiting & GBW Shift

The oscillator uses a two-integrator feedback loop (`U1` inverting integrator with `R2 = 2.68 kΩ`, `C2 = 182 pF`; `R4 = 1 kΩ`, `C4 = 1 nF` lag network; `U2` non-inverting integrator with `R3 = 4.58 kΩ`, `C3 = 200 pF`). Due to the `UA741` finite unity-gain bandwidth (`~1.13 MHz`), phase lag near 150 kHz shifts the oscillation frequency and phase. Output `1` (`out1`) passes through `R9 = 326 Ω` into `R10 = 10 kΩ || C5 = 1 nF`, matching `U1` and `U2` amplitudes (`1.05 Vpp` vs. `1.04 Vpp`) and setting an **83.0°** phase difference. Anti-parallel `1N4148` pairs with `1 kΩ` series resistors limit swing to `±0.57 V` (`~1.15 Vpp` at `U1` output) with `-28.2 dBc` third-harmonic distortion on `out1` and `-38.9 dBc` on `out2`.

### 2. Oscillator Buffering (`U3`, `U4`)

`UA741` unity-gain followers (`U3`, `U4`) isolate the oscillator tank nodes from the mixer gate-bias networks (`Cc = 1 µF`, `Rbias = 100 kΩ`) and from discrete MOSFET input capacitance and oscilloscope probes on the breadboard.

### 3. Mixer Gate Bias & Geometry

Each mixer biases the NMOS gate at `Vbias = 1.0 V` via `Rbias = 100 kΩ` (`VTH0 = 0.3662 V` in `TSMC_180nm.txt`), so the channel conducts even during oscillator startup (`0–0.12 ms`), passing `~50–70 mVpk` of RF feedthrough until LO modulation builds up. Mixer transistors `M1` and `M3` use `W = 10 µm, L = 180 nm, AS = AD = 2.7 p, PS = PD = 10.54 µ`.

### 4. Passive RC Low-Pass Filter & Loading

The `470 Ω / 100 nF` RC section is a first-order passive filter (`fc = 3.388 kHz` standalone, `-20 dB/decade` roll-off). In the complete chain, mixer output impedance (`RL = 1 kΩ || R_on`) in series with `470 Ω` and the `7.5 kΩ` (`30 kΩ || 10 kΩ`) amplifier gate-bias divider across `C16 = 1 µF` shifts the effective `-3 dB` cutoff to **~2.80 kHz** (`-2.44 dB` passband insertion loss).

### 5. Output Amplifier Stage

Both [amplifier-schematic.png](ltspice/schematics/amplifier-schematic.png) and [downconverter-schematic.png](ltspice/schematics/downconverter-schematic.png) implement an NMOS common-source stage (`Vdd = 1.8 V`, `30 kΩ / 10 kΩ` gate divider `V_G = 0.45 V`, `70 kΩ` drain resistor, `100 Ω || 10 µF` source network, `1 µF` input and `22 µF` output coupling). With `W = 10 µm, L = 180 nm`, `M7`/`M8` bias at `V_D = 1.60 V` (`I_D ≈ 2.8 µA`) and deliver **4.36×** gain (`132.7 mVpp` at `2.09 kHz` IF). In hardware testing, discrete NMOS and BJT common-emitter amplifier stages did not reach the `400 mVpp` output target.

---

## Simulation & Measurement Results

### System & Subsystem Summary

| Parameter                                | Target             | LTspice Simulation                                                                   | Lab Bench Measurement                                                                                                                                                                           |
| ---------------------------------------- | ------------------ | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Oscillator Frequency**           | 150 kHz            | **148.01 kHz** (standalone) / **147.91 kHz** (QDC)                       | **162.76 kHz** ([capture 1](measurements/oscillator/oscillator-scope-163khz-82deg.png)), **157.00 kHz** ([capture 2](measurements/oscillator/oscillator-scope-157khz-fft.png))        |
| **Oscillator Amplitude (I / Q)**   | 1.0 Vpp            | **1.05 Vpp / 1.04 Vpp**                                                        | **1.07 Vpp / 960 mVpp** ([capture 1](measurements/oscillator/oscillator-scope-163khz-82deg.png)), **~1.0 Vpp** ([capture 2](measurements/oscillator/oscillator-scope-157khz-fft.png)) |
| **Oscillator Phase Diff (I–Q)**   | 90°               | **83.0°**                                                                     | **82.2°** ([capture 1](measurements/oscillator/oscillator-scope-163khz-82deg.png))                                                                                                        |
| **LPF −3 dB Cutoff**              | 3.0 kHz            | **3.39 kHz** (unloaded) / **~2.80 kHz** (loaded)                         | 3.15 kHz (reported in [report.pdf](report.pdf))                                                                                                                                                  |
| **Standalone Mixer IF (`f_IF`)** | `\|f_RF − f_LO\|` | **5.0, 2.0, 1.0 kHz** (`28.6 mVpp`, `-16.9 dB`)                            | **4.98 kHz** (`ΔX = 201 µs`, [mixer capture](measurements/mixer/mixer-scope-4k97-if.png))                                                                                              |
| **Mixer + LPF Bench Test**         | `f_IF < 3 kHz`   | **25.7–30.5 mVpp** (`2.1–2.9 kHz` IF in QDC)                               | **11.0 kHz** (`~8 mVpp`, `-62.05 dBV`, [filter capture](measurements/filter/mixer-lpf-scope-11khz-fft.png))                                                                            |
| **Complete QDC IF Output (I / Q)** | 400 mVpp, 90°     | **132.7 / 132.2 mVpp**, **+83.4°** (`f_RF = 150 kHz`, `W = 10 µm`) | 375 / 360 mVpp, 86.2° (reported in [report.pdf](report.pdf))                                                                                                                                    |

### Standalone Mixer Frequency Sweep (`ltspice/mixer.asc`, `f_LO = 150 kHz`, `v_LO = 0.5 Vpk`, `v_in = 100 mVpk`)

| RF Input `f_RF` | Expected `f_IF` | `I_IF`   | `Q_IF`   | Conversion Loss | Phase (`Q_IF − I_IF`) |
| ----------------- | ----------------- | ---------- | ---------- | --------------- | ------------------------ |
| 145 kHz           | 5 kHz             | 28.56 mVpp | 28.55 mVpp | −16.91 dB      | −89.98°                |
| 148 kHz           | 2 kHz             | 28.55 mVpp | 28.55 mVpp | −16.91 dB      | −90.00°                |
| 149 kHz           | 1 kHz             | 28.55 mVpp | 28.55 mVpp | −16.91 dB      | −90.00°                |
| 151 kHz           | 1 kHz             | 28.55 mVpp | 28.55 mVpp | −16.91 dB      | +90.01°                 |
| 152 kHz           | 2 kHz             | 28.55 mVpp | 28.55 mVpp | −16.91 dB      | +90.00°                 |
| 155 kHz           | 5 kHz             | 28.55 mVpp | 28.56 mVpp | −16.91 dB      | +89.98°                 |

### Complete Downconverter Sweep (`ltspice/downconverter.asc`, `f_LO = 147.91 kHz`, `W = 10 µm, L = 180 nm`)

| RF Input `f_RF` | Resulting `f_IF` | LPF Out (`I1` / `Q1`) | Amp Out (`Iout` / `Qout`) | Phase (`Qout − Iout`) |
| ----------------- | ------------------ | ------------------------- | ----------------------------- | ------------------------ |
| 145 kHz           | 2.91 kHz           | 25.7 / 25.6 mVpp          | 111.4 / 111.2 mVpp            | −83.4°                 |
| 150 kHz           | 2.09 kHz           | 30.5 / 30.5 mVpp          | 132.7 / 132.2 mVpp            | +83.4°                  |
| 152 kHz           | 4.09 kHz           | 20.3 / 20.3 mVpp          | 87.6 / 87.6 mVpp              | +83.4°                  |

---

## Hardware Prototype & Laboratory Evidence

### Breadboard Implementation

| Breadboard Prototype                                                                                                         | Bench Power & Probe Setup                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [![Breadboard Prototype](measurements/breadboard-prototype.jpg)](measurements/breadboard-prototype.jpg)                       | [![Bench Test Setup](measurements/bench-test-setup.jpg)](measurements/bench-test-setup.jpg)                           |
| *Breadboard build with 741 op-amp ICs, diode amplitude-limiting network, passive RC stages, and dual oscilloscope probes.* | *Bench setup powered by a Keysight E3630A DC supply (`1.76 V` shown on the `+6 V` rail) during stage testing.* |

### Oscilloscope Captures

| Evidence Capture                                                                                                                             | Subsystem & Setup                                                                         | Observed Values                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [![Oscillator 163 kHz](measurements/oscillator/oscillator-scope-163khz-82deg.png)](measurements/oscillator/oscillator-scope-163khz-82deg.png) | **Bench Oscillator** (Keysight DC coupling, `500 mV/div`, `2 µs/div`)          | `Freq(2) = 162.76 kHz`, `Pk-Pk(1) = 1.07 V`, `Pk-Pk(2) = 960 mV`, `Phase(1→2) = 82.2°`                           |
| [![Oscillator 157 kHz FFT](measurements/oscillator/oscillator-scope-157khz-fft.png)](measurements/oscillator/oscillator-scope-157khz-fft.png) | **Bench Oscillator + FFT** (`EDUX1052A`, `500 mV/div`)                          | `X1 = 157.00 kHz` at `-10.115 dBV`; `X2 = 2.074 MHz` at `-75.105 dBV` (`ΔY = −64.99 dB`)                       |
| [![Mixer Beat](measurements/mixer/mixer-scope-4k97-if.png)](measurements/mixer/mixer-scope-4k97-if.png)                                       | **Bench Standalone Mixer** (two function generators, `10 mV/div`, `50 µs/div`) | Beat period `ΔX = +201.0 µs` (`f_IF = 4.975 kHz`), `~25 mV` envelope                                               |
| [![Mixer + LPF](measurements/filter/mixer-lpf-scope-11khz-fft.png)](measurements/filter/mixer-lpf-scope-11khz-fft.png)                        | **Bench Mixer + RC LPF** (`10 mV/div`, `500 µs/div` + FFT)                     | Filtered IF `X2 = 11.00 kHz` (`-62.049 dBV`, `~8 mVpp`), `X1 = 151.00 kHz` (`-115.704 dBV`, `ΔY = +53.66 dB`) |

Simulation waveforms and spectra are stored under [ltspice/plots/](ltspice/plots/) (including [oscillator-transient.png](ltspice/plots/oscillator/oscillator-transient.png), [mixer-vs-lpf-if-outputs.png](ltspice/plots/complete-system/mixer-vs-lpf-if-outputs.png), [amplifier-drain-if-outputs.png](ltspice/plots/complete-system/amplifier-drain-if-outputs.png), and the `145–155 kHz` mixer sweeps).

---

## Repository Structure

```text
.
├── README.md
├── report.pdf
├── ltspice/
│   ├── downconverter.asc
│   ├── low-pass-filter.asc
│   ├── mixer.asc
│   ├── oscillator.asc
│   ├── models/
│   │   ├── TSMC_180nm.txt
│   │   └── UA741.301
│   ├── plots/
│   │   ├── complete-system/
│   │   ├── mixer/
│   │   └── oscillator/
│   └── schematics/
└── measurements/
    ├── bench-test-setup.jpg
    ├── breadboard-prototype.jpg
    ├── filter/
    ├── mixer/
    └── oscillator/
```

## Contributors

Developed for *Analog Electronic Circuits (EC2.103)*, Spring 2026, IIIT Hyderabad:

- **Parth Tehlan** (`2025102041`)
- **Arnav Jain** (`2025102030`)
- **Navya Upadhyay** (`2025112019`)
