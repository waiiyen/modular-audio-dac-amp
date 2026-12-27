
# Modular Audio DAC & Headphone Amplifier

![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Project](https://img.shields.io/badge/Project-EEE--P01-grey)
![Simulation](https://img.shields.io/badge/Simulation-LTspice-red)
![PCB](https://img.shields.io/badge/PCB-KiCad-blue)
![Validation](https://img.shields.io/badge/Validation-Simulation%20Only-orange)

An independent electrical and electronic engineering project focused on the research, design, circuit simulation and preliminary PCB development of a modular audio DAC and headphone amplifier.

The project explores analogue electronics, digital audio interfaces, signal processing, component selection and hardware integration through a structured engineering development process.

---

## 1. Project Overview

- **Project ID:** EEE-P01
- **Status:** In development
- **Start date:** 15 December 2026
- **Last updated:** 17 December 2026
- **Target milestone:** 31 December 2026
- **Development budget:** Â£0
- **Target release:** v0.1.0
- **Development approach:** Software-based engineering

The initial development phase focuses on the analogue headphone amplifier subsystem, supported by theoretical calculations and circuit simulation.

The longer-term objective is to develop a complete modular USB audio DAC and headphone amplifier architecture.

---

## 2. Engineering Objectives

- Understand digital-to-analogue conversion and digital audio fundamentals.
- Investigate analogue audio circuit design.
- Analyse headphone load and amplifier output impedance.
- Investigate analogue filtering and frequency response.
- Research and evaluate suitable DACs, audio codecs and operational amplifiers.
- Analyse voltage gain, current drive capability and output power.
- Investigate noise, distortion and power management.
- Develop and verify electronic circuits using LTspice.
- Produce preliminary schematics and PCB layouts using KiCad.
- Investigate PCB grounding, signal integrity and component placement.
- Document engineering decisions, simulation results and design limitations.

---

## 3. Proposed System Architecture

```mermaid
flowchart TD
    A[USB Digital Audio Input] --> B[USB Audio Interface]
    B --> C[I2S Digital Audio]
    C --> D[Digital-to-Analogue Converter]
    D --> E[Analogue Low-Pass Filter]
    E --> F[Buffer and Gain Stage]
    F --> G[Headphone Amplifier]
    G --> H[Headphone Output]
    F -.-> I[Optional Line Output]

    J[Power Management] -.-> B
    J -.-> D
    J -.-> E
    J -.-> F
    J -.-> G
```

The proposed architecture is conceptual and subject to revision following component research and circuit simulation.

### Development Scope

The current development phase prioritises:

- Fundamental analogue audio electronics.
- Headphone load modelling.
- Output impedance analysis.
- Analogue filtering.
- Amplifier circuit design.
- Frequency response and performance evaluation.
- Preliminary analogue subsystem PCB design.

USB audio processing and physical DAC implementation remain research-stage objectives.

---

## 4. Preliminary Design Requirements

The following specifications represent preliminary engineering targets rather than verified amplifier performance.

| Parameter | Design target |
| --- | --- |
| Audio channels | Stereo |
| Primary headphone load | 32 Î© |
| Additional test loads | 16 Î©, 80 Î© and 300 Î© |
| Audio frequency range | 20 Hz â€“ 20 kHz |
| Frequency response | Within Â±1 dB relative to 1 kHz |
| Nominal voltage gain | 2 V/V (6.02 dB) |
| Target output voltage | 1 Vrms into 32 Î© |
| Target output power | 31.25 mW per channel |
| Required peak current | 44.19 mA into 32 Î© |
| Target output impedance | â‰¤ 1 Î© |
| Preferred output impedance | â‰¤ 0.5 Î© |
| Target DC offset | Below 10 mV |
| Digital audio format | PCM, 24-bit / 48 kHz |
| Digital interface | I2S |
| Primary output | Single-ended headphone output |
| PCB architecture | Preliminary two-layer PCB |

These requirements will be reviewed as circuit development progresses.

---

## 5. Engineering Experiments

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

### EXP-001 â€” Audio Signal and Resistive Load Analysis

**Date:** 15 December 2026

**Simulation environment:** LTspice 26.2.1 for Windows

The first experiment investigates the fundamental relationships between voltage, current and power using an ideal sinusoidal voltage source and a nominal 32-ohm resistive headphone load.

#### Simulation Configuration

- Input frequency: 1 kHz
- Peak voltage: 1 V
- DC offset: 0 V
- Load resistance: 32 Î©
- Simulation duration: 5 ms
- Maximum time step: 1 Âµs
- Simulation temperature: 27 Â°C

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

- [Technical report](docs/EXP-001-audio-signal-load.md)
- [LTspice schematic](simulation/01_audio_signal_load.asc)
- [Simulation measurement evidence](tests/EXP-001-measurements.txt)

### EXP-002 â€” Headphone Load and Output Impedance Analysis

**Date:** 17 December 2026

**Simulation environment:** LTspice 26.2.1 for Windows

This experiment investigates the effects of non-zero source output impedance on the voltage, current and power delivered to different resistive headphone loads.

Three simulation tests were conducted:

- Test A â€” Fixed output impedance.
- Test B â€” Output impedance parameter sweep.
- Test C â€” Nested output impedance and headphone load sweep.

#### Simulation Coverage

| Test | Configurations | Measurement results |
| --- | ---: | ---: |
| Fixed output impedance | 1 | 8 |
| Output impedance sweep | 6 | 48 |
| Nested parameter sweep | 24 | 192 |
| Total simulation runs | 31 | 248 |

The totals include repeated configurations across the three tests.

#### Test A â€” Fixed Output Impedance

- Source resistance: 10 Î©
- Load resistance: 32 Î©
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

#### Test B â€” Output Impedance Parameter Sweep

The headphone load was fixed at 32 Î© while the source resistance was varied.

| Rs (Î©) | Output peak (V) | Load power (mW) | Gain (dB) |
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

#### Test C â€” Nested Parameter Sweep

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

| Rs (Î©) | 16 Î© | 32 Î© | 80 Î© | 300 Î© |
| ---: | ---: | ---: | ---: | ---: |
| 0.1 | 0.6211 | 0.3115 | 0.1248 | 0.0333 |
| 1 | 5.8824 | 3.0303 | 1.2346 | 0.3322 |
| 4 | 20.0000 | 11.1111 | 4.7619 | 1.3158 |
| 10 | 38.4615 | 23.8095 | 11.1111 | 3.2258 |
| 32 | 66.6667 | 50.0000 | 28.5714 | 9.6386 |
| 100 | 86.2069 | 75.7576 | 55.5556 | 25.0000 |

##### Simulated Average Load Power (mW)

| Rs (Î©) | 16 Î© | 32 Î© | 80 Î© | 300 Î© |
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
- At a source resistance of 1 Î©, voltage loss remains below 6% for all four tested loads.
- Low-impedance headphones require greater current capability to achieve a given power level.
- High-impedance headphones require a greater voltage swing to achieve the same power level.
- A target output impedance of 1 Î© or lower is proposed for subsequent amplifier development.
- An output impedance of 0.5 Î© or lower is preferred where practical.

These findings are based on ideal voltage sources and purely resistive load models.

#### Supporting Files

- [Technical report](docs/EXP-002-output-impedance.md)
- [Fixed impedance schematic](simulation/02_output_impedance.asc)
- [Output impedance sweep](simulation/02_output_impedance_sweep.asc)
- [Nested headphone load sweep](simulation/02_headphone_load_sweep.asc)
- [Fixed impedance measurements](tests/EXP-002-fixed-impedance.txt)
- [Output impedance sweep measurements](tests/EXP-002-output-impedance-sweep.txt)
- [Nested sweep measurements](tests/EXP-002-headphone-load-sweep.txt)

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

- [Technical report](docs/EXP-003-analogue-filters.md)
- [Baseline low-pass schematic](simulation/03_rc_lowpass.asc)
- [Low-pass capacitor sweep](simulation/03_rc_lowpass_sweep.asc)
- [High-pass capacitor sweep](simulation/03_rc_highpass.asc)
- [Baseline measurements](tests/EXP-003-lowpass.txt)
- [Low-pass measurements](tests/EXP-003-lowpass-sweep.txt)
- [High-pass measurements](tests/EXP-003-highpass-sweep.txt)

### EXP-004 - Operational Amplifier and Voltage Gain

The non-inverting amplifier achieved a simulated
voltage gain of 2.000017 V/V, agreeing with
the theoretical gain of 2 V/V.

- [Technical report](docs/EXP-004-opamp-voltage-gain.md)
- [Schematic](simulation/04_opamp_noninverting.asc)
- [Measurements](tests/EXP-004-noninverting.txt)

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

- [Technical report](docs/EXP-005-headphone-load-driving.md)
- [Amplitude sweep](simulation/05_opamp_amplitude_sweep.asc)
- [Load sweep](simulation/05_opamp_load_sweep.asc)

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

- [Technical report](docs/EXP-006-ad8397-performance.md)
- [Load driving simulation](simulation/06_ad8397_load_sweep.asc)
- [Frequency response simulation](simulation/06_ad8397_frequency_response.asc)
- [THD simulation](simulation/06_ad8397_thd_analysis.asc)
- [Output impedance simulation](simulation/06_ad8397_output_impedance.asc)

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

- [Technical report](docs/INT-001-analogue-integration.md)
- [AC simulation](simulation/int01_analogue_ac.asc)
- [Transient simulation](simulation/int01_analogue_transient.asc)
- [AC measurements](tests/INT-001-frequency-response.txt)
- [Transient measurements](tests/INT-001-transient-response.txt)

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

- [Technical report](docs/DAC-001-dac-fundamentals.md)
- [DAC code sweep](simulation/dac01_r2r_ladder.cir)
- [Output loading](simulation/dac01_r2r_loading.cir)
- [Sampled waveform](simulation/dac01_sampled_waveform.cir)

---

## 6. Development Tools

| Tool | Application |
| --- | --- |
| LTspice | Analogue circuit simulation and verification |
| KiCad | Schematic capture and preliminary PCB design |
| Python | Numerical calculations and data visualisation |
| MATLAB | Optional signal processing and engineering analysis |
| Visual Studio Code | Documentation and development |
| Git | Version control |
| GitHub | Project repository and engineering portfolio |

---

## 7. Repository Structure

```text
modular-audio-dac-amp/
â”‚
â”œâ”€â”€ analysis/
â”‚   â””â”€â”€ Numerical and signal processing scripts
â”‚
â”œâ”€â”€ assets/
â”‚   â””â”€â”€ Diagrams, screenshots and waveforms
â”‚
â”œâ”€â”€ calculations/
â”‚   â””â”€â”€ Engineering calculations
â”‚
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ EXP-001-audio-signal-load.md
â”‚   â””â”€â”€ EXP-002-output-impedance.md
â”‚
â”œâ”€â”€ pcb/
â”‚   â””â”€â”€ KiCad schematics and PCB layouts
â”‚
â”œâ”€â”€ research/
â”‚   â””â”€â”€ Component and architecture research
â”‚
â”œâ”€â”€ simulation/
â”‚   â”œâ”€â”€ 01_audio_signal_load.asc
â”‚   â”œâ”€â”€ 02_output_impedance.asc
â”‚   â”œâ”€â”€ 02_output_impedance_sweep.asc
â”‚   â””â”€â”€ 02_headphone_load_sweep.asc
â”‚
â”œâ”€â”€ tests/
â”‚   â”œâ”€â”€ EXP-001-measurements.txt
â”‚   â”œâ”€â”€ EXP-002-fixed-impedance.txt
â”‚   â”œâ”€â”€ EXP-002-output-impedance-sweep.txt
â”‚   â””â”€â”€ EXP-002-headphone-load-sweep.txt
â”‚
â”œâ”€â”€ .gitignore
â””â”€â”€ README.md
```

Directories are populated progressively throughout the development process. Empty directories may not appear in the GitHub repository.

---

## 8. Engineering Methodology

Each development stage follows a structured engineering workflow.

```mermaid
flowchart TD
    A[Define Requirements] --> B[Research]
    B --> C[Theoretical Calculations]
    C --> D[Circuit Design]
    D --> E[Simulation]
    E --> F[Verification]
    F --> G{Results Acceptable?}
    G -->|No| D
    G -->|Yes| H[Technical Documentation]
    H --> I[Git Commit and Push]
    I --> J[Next Development Stage]
```

The project distinguishes between:

- Analytical predictions.
- Numerical simulation results.
- Proposed engineering specifications.
- Physical hardware measurements.

No physical hardware measurements have been conducted during the current development phase.

---

## 9. Development Roadmap

### Phase 01 â€” Project Preparation

- [x] Define project scope and objectives
- [x] Establish preliminary design requirements
- [x] Install engineering development software
- [x] Initialise GitHub repository
- [x] Configure local engineering workspace
- [x] Develop conceptual system architecture

### Phase 02 â€” Fundamental Audio Electronics

- [x] Audio signal and resistive load simulation
- [x] Voltage, current and power verification
- [x] EXP-001 technical documentation
- [x] EXP-001 version control
- [x] Fixed output impedance analysis
- [x] Output impedance parameter sweep
- [x] Nested headphone load parameter sweep
- [x] EXP-002 technical report preparation
- [x] Establish preliminary output impedance requirements
- [x] EXP-002 version control
- [x] Analogue RC low-pass filter
- [x] Analogue RC high-pass filter
- [x] AC frequency response analysis
- [x] Bode plot and phase response analysis

### Phase 03 â€” Component Research

- [ ] Research USB digital audio interfaces
- [ ] Investigate I2S communication
- [ ] Compare DAC and audio codec architectures
- [x] Evaluate operational amplifiers
- [ ] Research headphone amplifier architectures
- [ ] Investigate power supply requirements
- [ ] Produce preliminary component selection

### Phase 04 â€” Analogue Circuit Development

- [ ] Design voltage amplification stage
- [ ] Develop headphone output stage
- [ ] Evaluate voltage swing and current capability
- [ ] Evaluate different headphone loads
- [ ] Verify output impedance
- [x] Analyse audio frequency response
- [ ] Investigate harmonic distortion
- [ ] Investigate circuit noise
- [ ] Analyse DC offset
- [ ] Investigate power supply behaviour

### Phase 05 â€” Preliminary PCB Development

- [ ] Develop KiCad schematic
- [ ] Assign component footprints
- [ ] Create preliminary PCB layout
- [ ] Investigate analogue and digital grounding
- [ ] Investigate signal routing and component placement
- [ ] Conduct electrical rule checks
- [ ] Conduct design rule checks
- [ ] Prepare preliminary bill of materials

### Phase 06 â€” Documentation and Release

- [ ] Consolidate simulation results
- [ ] Review engineering requirements
- [ ] Complete technical documentation
- [ ] Document remaining limitations
- [ ] Prepare final engineering review
- [ ] Publish project release v0.1.0

---

## 10. Reference Product

### MOONDROP Dawn Pro 2

The MOONDROP Dawn Pro 2 serves as a functional reference for understanding the architecture and design considerations of compact audio DAC and headphone amplifier systems.

This project is independently developed for educational purposes.

It is not affiliated with MOONDROP and does not aim to reproduce its proprietary hardware or firmware.

---

## 11. Scope and Limitations

The current development phase is entirely software-based.

- No physical prototype has been manufactured.
- No PCB has been fabricated or assembled.
- No laboratory measurements have been conducted.
- Simulation results depend on component model accuracy.
- Initial headphone models are purely resistive.
- Frequency-dependent headphone impedance is not yet modelled.
- Practical amplifier current limiting has not yet been evaluated.
- Noise, distortion and thermal performance remain unverified.
- USB audio implementation remains a research-stage objective.
- Preliminary PCB designs will require further review before manufacturing.

Simulation verification must not be interpreted as physical hardware validation.

---

## 12. Author

**Trá»‹nh Huy (Jimmy)**

Electrical and Electronic Engineering undergraduate

Liverpool John Moores University, United Kingdom

### Technical Interests

- Analogue and digital electronics
- Telecommunications
- Audio electronics
- Signal processing
- Embedded systems
- Semiconductor technologies
- PCB and hardware development

GitHub: [@waiiyen](https://github.com/waiiyen)

---

*Developed as an independent engineering learning and portfolio project.*


