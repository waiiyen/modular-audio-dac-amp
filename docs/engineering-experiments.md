# Engineering Experiments

Historical experiment overview migrated from the original project README. Statuses below reflect that earlier snapshot; consult the [technical documentation index](README.md) for later reports.

| ID | Experiment | Status |
| --- | --- | --- |
| EXP-001 | Audio Signal and Resistive Load Analysis | Completed |
| EXP-002 | Headphone Load and Output Impedance Analysis | Simulation verified |
| EXP-003 | Analogue RC Filter and Frequency Response | Completed |
| EXP-004 | Operational Amplifier and Voltage Gain | Completed |
| EXP-005 | Headphone Amplifier Load Driving Capability | Completed - design limitation identified |
| EXP-006 | AD8397 Amplifier Performance Evaluation | Completed |
| EXP-007 | Distortion and Noise Analysis | Planned |
| EXP-008 | Power Supply and DC Offset Analysis | Planned |

The experiment sequence may be revised according to engineering findings and component selection.

### EXP-001 — Audio Signal and Resistive Load Analysis

**Date:** 15 December 2026

**Simulation environment:** LTspice 26.2.1 for Windows

The first experiment investigates the fundamental relationships between voltage, current and power using an ideal sinusoidal voltage source and a nominal 32-ohm resistive headphone load.

#### Simulation Configuration

- Input frequency: 1 kHz
- Peak voltage: 1 V
- DC offset: 0 V
- Load resistance: 32 Ω
- Simulation duration: 5 ms
- Maximum time step: 1 µs
- Simulation temperature: 27 °C

#### Verified Simulation Results

| Parameter | Theoretical | Simulated | Unit |
| --- | ---: | ---: | --- |
| Peak voltage | 1.000000 | 0.999998 | V |
| Peak-to-peak voltage | 2.000000 | 1.999996 | V |
| RMS voltage | 0.707107 | 0.707104 | V |
| Peak current | 31.250000 | 31.249940 | mA |
| RMS current | 22.097087 | 22.097014 | mA |
| Average load power | 15.625000 | 15.624897 | mW |
| Peak load power | 31.250000 | 31.249881 | mW |

- Successful automated measurements: 7/7
- Maximum relative numerical difference: approximately 0.000661%
- Simulation runtime: 0.070 seconds

The results establish an analytical reference for subsequent headphone amplifier development.

#### Supporting Files

- [Technical report](EXP-001-audio-signal-load.md)
- [LTspice schematic](../simulation/01_audio_signal_load.asc)
- [Simulation measurement evidence](../tests/EXP-001-measurements.txt)

### EXP-002 — Headphone Load and Output Impedance Analysis

**Date:** 17 December 2026

**Simulation environment:** LTspice 26.2.1 for Windows

This experiment investigates the effects of non-zero source output impedance on the voltage, current and power delivered to different resistive headphone loads.

Three simulation tests were conducted:

- Test A — Fixed output impedance.
- Test B — Output impedance parameter sweep.
- Test C — Nested output impedance and headphone load sweep.

#### Simulation Coverage

| Test | Configurations | Measurement results |
| --- | ---: | ---: |
| Fixed output impedance | 1 | 8 |
| Output impedance sweep | 6 | 48 |
| Nested parameter sweep | 24 | 192 |
| Total simulation runs | 31 | 248 |

The totals include repeated configurations across the three tests.

#### Test A — Fixed Output Impedance

- Source resistance: 10 Ω
- Load resistance: 32 Ω
- Input frequency: 1 kHz
- Input peak voltage: 1 V

| Parameter | Simulated result |
| --- | ---: |
| Input peak voltage | 0.999998 V |
| Output peak voltage | 0.761903 V |
| Output RMS voltage | 0.538746 V |
| Peak current | 23.809478 mA |
| RMS current | 16.835820 mA |
| Average load power | 9.070235 mW |
| Voltage loss | 23.809526% |
| Voltage gain | -2.361987 dB |

Compared with EXP-001, the addition of a 10-ohm source resistance reduces the average load power by approximately 41.95%.

#### Test B — Output Impedance Parameter Sweep

The headphone load was fixed at 32 Ω while the source resistance was varied.

| Rs (Ω) | Output peak (V) | Load power (mW) | Gain (dB) |
| ---: | ---: | ---: | ---: |
| 0.1 | 0.996883 | 15.527697 | -0.027101 |
| 1 | 0.969695 | 14.692281 | -0.267279 |
| 4 | 0.888887 | 12.345597 | -1.023051 |
| 10 | 0.761903 | 9.070235 | -2.361987 |
| 32 | 0.499999 | 3.906224 | -6.020600 |
| 100 | 0.242424 | 0.918268 | -12.308479 |

- Simulation configurations: 6
- Successful measurement results: 48
- Simulation runtime: 0.250 seconds

#### Test C — Nested Parameter Sweep

Both source resistance and headphone load resistance were varied using LTspice parameter sweeps.

```spice
.step param Rout list 0.1 1 4 10 32 100
.step param Rload list 16 32 80 300
```

- Source resistance values: 6
- Headphone load values: 4
- Simulation configurations: 24
- Successful measurement results: 192
- Simulation runtime: 0.971 seconds

##### Simulated Voltage Loss (%)

| Rs (Ω) | 16 Ω | 32 Ω | 80 Ω | 300 Ω |
| ---: | ---: | ---: | ---: | ---: |
| 0.1 | 0.6211 | 0.3115 | 0.1248 | 0.0333 |
| 1 | 5.8824 | 3.0303 | 1.2346 | 0.3322 |
| 4 | 20.0000 | 11.1111 | 4.7619 | 1.3158 |
| 10 | 38.4615 | 23.8095 | 11.1111 | 3.2258 |
| 32 | 66.6667 | 50.0000 | 28.5714 | 9.6386 |
| 100 | 86.2069 | 75.7576 | 55.5556 | 25.0000 |

##### Simulated Average Load Power (mW)

| Rs (Ω) | 16 Ω | 32 Ω | 80 Ω | 300 Ω |
| ---: | ---: | ---: | ---: | ---: |
| 0.1 | 30.8628 | 15.5277 | 6.2344 | 1.6655 |
| 1 | 27.6815 | 14.6923 | 6.0966 | 1.6556 |
| 4 | 19.9999 | 12.3456 | 5.6689 | 1.6231 |
| 10 | 11.8342 | 9.0702 | 4.9382 | 1.5609 |
| 32 | 3.4722 | 3.9062 | 3.1888 | 1.3609 |
| 100 | 0.5945 | 0.9183 | 1.2346 | 0.9375 |

#### Engineering Findings

- Increasing source resistance reduces the voltage and power delivered to a given headphone load.
- Low-impedance headphone loads experience greater voltage loss for a given source resistance.
- At a source resistance of 1 Ω, voltage loss remains below 6% for all four tested loads.
- Low-impedance headphones require greater current capability to achieve a given power level.
- High-impedance headphones require a greater voltage swing to achieve the same power level.
- A target output impedance of 1 Ω or lower is proposed for subsequent amplifier development.
- An output impedance of 0.5 Ω or lower is preferred where practical.

These findings are based on ideal voltage sources and purely resistive load models.

#### Supporting Files

- [Technical report](EXP-002-output-impedance.md)
- [Fixed impedance schematic](../simulation/02_output_impedance.asc)
- [Output impedance sweep](../simulation/02_output_impedance_sweep.asc)
- [Nested headphone load sweep](../simulation/02_headphone_load_sweep.asc)
- [Fixed impedance measurements](../tests/EXP-002-fixed-impedance.txt)
- [Output impedance sweep measurements](../tests/EXP-002-output-impedance-sweep.txt)
- [Nested sweep measurements](../tests/EXP-002-headphone-load-sweep.txt)

---


### EXP-003 - Analogue RC Filters and Frequency Response

**Date:** 17 December 2026

First-order RC low-pass and high-pass filters were
investigated using AC analysis and capacitor parameter sweeps.

| Parameter | Preliminary selection |
| --- | --- |
| Low-pass resistance | 1 kilohm |
| Low-pass capacitance | 3.3 nF |
| Low-pass cutoff | 48.229 kHz |
| Relative gain at 20 kHz | -0.6873 dB |
| High-pass resistance | 10 kilohms |
| High-pass capacitance | 4.7 uF |
| High-pass cutoff | 3.386 Hz |
| Relative gain at 20 Hz | -0.1227 dB |

Both individual filters satisfy the preliminary audio
frequency response target in their simulated configurations.

Combined circuit performance remains unverified.

#### Supporting Files

- [Technical report](EXP-003-analogue-filters.md)
- [Baseline low-pass schematic](../simulation/03_rc_lowpass.asc)
- [Low-pass capacitor sweep](../simulation/03_rc_lowpass_sweep.asc)
- [High-pass capacitor sweep](../simulation/03_rc_highpass.asc)
- [Baseline measurements](../tests/EXP-003-lowpass.txt)
- [Low-pass measurements](../tests/EXP-003-lowpass-sweep.txt)
- [High-pass measurements](../tests/EXP-003-highpass-sweep.txt)

### EXP-004 - Operational Amplifier and Voltage Gain

The non-inverting amplifier achieved a simulated
voltage gain of 2.000017 V/V, agreeing with
the theoretical gain of 2 V/V.

- [Technical report](EXP-004-opamp-voltage-gain.md)
- [Schematic](../simulation/04_opamp_noninverting.asc)
- [Measurements](../tests/EXP-004-noninverting.txt)

### EXP-005 - Headphone Load Driving Capability

Input amplitude and headphone impedance sweeps
identified an output current limit of approximately
25 mA in the generic operational amplifier model.

| Load | Output RMS voltage | Target status |
| --- | ---: | --- |
| 16 Ohm | 0.375143 V | Not met |
| 32 Ohm | 0.692923 V | Not met |
| 80 Ohm | 1.000004 V | Met |
| 300 Ohm | 1.000005 V | Met |

The next development stage will investigate
a higher-current output amplifier configuration.

- [Technical report](EXP-005-headphone-load-driving.md)
- [Amplitude sweep](../simulation/05_opamp_amplitude_sweep.asc)
- [Load sweep](../simulation/05_opamp_load_sweep.asc)

---

### EXP-006 - AD8397 Amplifier Performance Evaluation

The AD8397 was evaluated as a higher-current
headphone amplifier candidate following EXP-005.

| Parameter | Simulated result |
| --- | --- |
| Output voltage at 32 Ohm | 1.000 Vrms |
| Output power at 32 Ohm | 31.25 mW |
| Output power at 16 Ohm | 62.50 mW |
| Voltage gain | 2 V/V |
| DC offset | 3.664 mV |
| Nominal bandwidth at 32 Ohm | 34.417 MHz |
| Output impedance at 1 kHz | 0.261 mOhm |
| Output impedance at 20 kHz | 4.705 mOhm |

The amplifier meets the preliminary voltage,
current and output impedance targets in simulation.

THD results remain subject to model and numerical
limitations. High-frequency stability and noise
require further engineering evaluation.

- [Technical report](EXP-006-ad8397-performance.md)
- [Load driving simulation](../simulation/06_ad8397_load_sweep.asc)
- [Frequency response simulation](../simulation/06_ad8397_frequency_response.asc)
- [THD simulation](../simulation/06_ad8397_thd_analysis.asc)
- [Output impedance simulation](../simulation/06_ad8397_output_impedance.asc)

---

### INT-001 - Integrated Analogue Audio Circuit

The previously evaluated RC filters and AD8397
headphone amplifier were integrated into a
single analogue audio signal chain.

| Parameter | Simulated result at 32 Ohm |
| --- | --- |
| AC output voltage | 0.999060 Vrms |
| System voltage gain | 1.998147 V/V |
| Audio output power | 31.191 mW |
| Relative gain at 20 Hz | -0.120677 dB |
| Relative gain at 20 kHz | -0.686820 dB |
| DC offset | -0.746488 mV |

The integrated circuit satisfies the preliminary
nominal analogue performance requirements
at the evaluated test conditions.

- [Technical report](INT-001-analogue-integration.md)
- [AC simulation](../simulation/int01_analogue_ac.asc)
- [Transient simulation](../simulation/int01_analogue_transient.asc)
- [AC measurements](../tests/INT-001-frequency-response.txt)
- [Transient measurements](../tests/INT-001-transient-response.txt)

---

### DAC-001 - Digital-to-Analogue Conversion Fundamentals

A 3-bit R-2R ladder DAC was developed and
evaluated using LTspice netlist-based simulations.

- Reference voltage: 3.3 V
- Resolution: 3-bit
- Quantisation levels: 8
- LSB voltage: 0.4125 V
- Maximum output code voltage: 2.8875 V
- Estimated DAC output impedance: 10 kOhm

A sampled 1 kHz waveform was generated using
a 48 kHz update rate to investigate quantisation,
buffering and reconstruction filtering.

- [Technical report](DAC-001-dac-fundamentals.md)
- [DAC code sweep](../simulation/dac01_r2r_ladder.cir)
- [Output loading](../simulation/dac01_r2r_loading.cir)
- [Sampled waveform](../simulation/dac01_sampled_waveform.cir)

