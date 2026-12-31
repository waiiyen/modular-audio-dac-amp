# Technical Documentation

The following reports document design decisions, simulations and development progress. Simulation results are not physical hardware measurements.

## Project documents

- [Design requirements and initial architecture](design-requirements.md)
- [Development roadmap](development-roadmap.md)
- [Engineering experiments — historical overview](engineering-experiments.md)
- [Design scope and limitations](design-limitations.md)

## Fundamental audio electronics

- [EXP-001 — Audio signal and resistive load](EXP-001-audio-signal-load.md)
- [EXP-002 — Output impedance and headphone loads](EXP-002-output-impedance.md)
- [EXP-003 — Analogue RC filters](EXP-003-analogue-filters.md)
- [EXP-004 — Operational amplifier voltage gain](EXP-004-opamp-voltage-gain.md)
- [EXP-005 — Headphone load driving](EXP-005-headphone-load-driving.md)
- [EXP-006 — AD8397 performance](EXP-006-ad8397-performance.md)
- [INT-001 — Analogue integration](INT-001-analogue-integration.md)

## Digital audio and DAC

- [DAC-001 — DAC fundamentals](DAC-001-dac-fundamentals.md)
- [DAC-002 — Commercial DAC integration](DAC-002-commercial-dac-integration.md)
- [USB-001 — Digital audio interface](USB-001-digital-audio-interface.md)

## Amplifier, power and system integration

- [AMP-002 — Balanced headphone amplifier](AMP-002-balanced-headphone-amplifier.md)
- [PWR-001 — Power supply architecture](PWR-001-power-supply-architecture.md)
- [SYS-001 — System architecture and power budget](SYS-001-system-architecture.md)
- [SYS-002 — Integrated power supply and stereo amplifier](SYS-002-integrated-power-supply.md)

## Repository resources

- [LTspice circuit files](../simulation/)
- [Simulation measurement logs](../tests/)
- [Hardware design and BOMs](../hardware/)
- [KiCad project](../hardware/kicad/modular-audio-dac-amp/)

## Engineering methodology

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


[Back to project overview](../README.md)
