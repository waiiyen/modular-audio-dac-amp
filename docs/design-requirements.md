# Design Requirements

This page preserves the initial design baseline from the earlier project README. These targets and the conceptual architecture are historical, not verified final specifications. Consult [SYS-001](SYS-001-system-architecture.md) and [SYS-002](SYS-002-integrated-power-supply.md) for subsequent decisions and simulation evidence.

## Original engineering objectives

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


## Proposed system architecture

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


## Preliminary design requirements

The following specifications represent preliminary engineering targets rather than verified amplifier performance.

| Parameter | Design target |
| --- | --- |
| Audio channels | Stereo |
| Primary headphone load | 32 Ω |
| Additional test loads | 16 Ω, 80 Ω and 300 Ω |
| Audio frequency range | 20 Hz – 20 kHz |
| Frequency response | Within ±1 dB relative to 1 kHz |
| Nominal voltage gain | 2 V/V (6.02 dB) |
| Target output voltage | 1 Vrms into 32 Ω |
| Target output power | 31.25 mW per channel |
| Required peak current | 44.19 mA into 32 Ω |
| Target output impedance | ≤ 1 Ω |
| Preferred output impedance | ≤ 0.5 Ω |
| Target DC offset | Below 10 mV |
| Digital audio format | PCM, 24-bit / 48 kHz |
| Digital interface | I2S |
| Primary output | Single-ended headphone output |
| PCB architecture | Preliminary two-layer PCB |

These requirements will be reviewed as circuit development progresses.

