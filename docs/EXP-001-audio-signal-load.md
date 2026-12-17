
# EXP-001 — Audio Signal and Resistive Load Analysis

## 1. Experiment Information

- Project: EEE-P01 — Modular Audio DAC & Headphone Amplifier
- Date: 15 December 2026
- Author: Trịnh Huy (Jimmy)
- Software: LTspice 26.2.1 for Windows
- Analysis: Transient analysis
- Status: Simulation verified

## 2. Objective

To investigate the fundamental relationships between voltage,
current and power in an audio circuit using an ideal sinusoidal
voltage source and a resistive headphone load.

This experiment establishes an analytical reference for
subsequent headphone amplifier development.

## 3. Circuit Configuration

| Parameter | Value |
|---|---|
| Voltage source | SINE(0 1 1000) |
| DC offset | 0 V |
| Peak voltage | 1 V |
| Frequency | 1 kHz |
| Load resistance | 32 Ω |
| Simulation duration | 5 ms |
| Maximum time step | 1 µs |
| Temperature | 27 °C |
| Solver | Normal |
| Integration method | Trapezoidal |

Transient analysis command:

    .tran 0 5m 0 1u

Schematic:

[LTspice schematic](../simulation/01_audio_signal_load.asc)

## 4. Theoretical Calculations

### 4.1. Signal Period

    T = 1 / f
      = 1 / 1000
      = 1 ms

### 4.2. RMS Voltage

    Vrms = Vpeak / sqrt(2)
         = 1 / sqrt(2)
         = 0.707106781 V

### 4.3. Peak-to-Peak Voltage

    Vpp = 2 × Vpeak
        = 2 V

### 4.4. Peak Current

    Ipeak = Vpeak / R
          = 1 / 32
          = 31.25 mA

### 4.5. RMS Current

    Irms = Vrms / R
         = 22.097086912 mA

### 4.6. Average Power

    Pavg = Vrms² / R
         = 15.625 mW

### 4.7. Peak Instantaneous Power

    Ppeak = Vpeak² / R
          = 31.25 mW

## 5. Measurement Commands

    .meas TRAN V_PEAK MAX V(out) FROM=0 TO=5m
    .meas TRAN V_PP PP V(out) FROM=0 TO=5m
    .meas TRAN V_RMS RMS V(out) FROM=0 TO=5m
    .meas TRAN I_PEAK MAX I(R1) FROM=0 TO=5m
    .meas TRAN I_RMS RMS I(R1) FROM=0 TO=5m
    .meas TRAN P_AVG AVG V(out)*I(R1) FROM=0 TO=5m
    .meas TRAN P_PEAK MAX V(out)*I(R1) FROM=0 TO=5m

## 6. Simulation Results

| Parameter | Theory | Simulation | Unit |
|---|---:|---:|---|
| Peak voltage | 1.000000 | 0.999998 | V |
| Peak-to-peak voltage | 2.000000 | 1.999996 | V |
| RMS voltage | 0.707107 | 0.707104 | V |
| Peak current | 31.250000 | 31.249940 | mA |
| RMS current | 22.097087 | 22.097014 | mA |
| Average power | 15.625000 | 15.624897 | mW |
| Peak power | 31.250000 | 31.249881 | mW |

- Successful measurements: 7/7
- Maximum relative error: approximately 0.000661%
- Simulation runtime: 0.070 seconds

[Measurement evidence](../tests/EXP-001-measurements.txt)

## 7. Verification Method

The relative difference between analytical and simulated
results is calculated using:

    Error (%) = |Simulation - Theory| / |Theory| × 100

All seven measurements agree closely with their
corresponding theoretical predictions.

Minor numerical differences may result from time
discretisation, numerical integration, waveform compression
and finite numerical precision.

## 8. Engineering Discussion

The voltage and current waveforms are sinusoidal and in
phase because the load is purely resistive.

The instantaneous load power remains non-negative and
oscillates at twice the input signal frequency.

The voltage source supplies energy to the resistive load,
which explains the negative source power observed in the
simulation under the passive sign convention.

The results demonstrate that a 32-ohm load requires
approximately 22.10 mA RMS to maintain an output voltage
of 0.707 V RMS.

This highlights the importance of current drive capability
when developing headphone amplifier circuits.

The experiment does not establish that a practical DAC
can directly supply the required current.

## 9. Limitations

- The voltage source is ideal.
- The source output impedance is zero.
- The headphone load is purely resistive.
- Frequency-dependent headphone impedance is not modelled.
- Source current limiting is excluded.
- Noise and harmonic distortion are not evaluated.
- No physical DAC or amplifier is implemented.
- No physical hardware measurements have been conducted.

## 10. Conclusion

The experiment successfully verifies fundamental voltage,
current and power relationships for an ideal sinusoidal
audio signal driving a 32-ohm resistive load.

The results provide a baseline for investigating non-zero
source output impedance and practical headphone amplifier
requirements.

## 11. Next Experiment

EXP-002 — Headphone Load and Output Impedance Analysis

The next experiment will introduce a non-zero source output
impedance and investigate its effect on delivered voltage,
current and power across different headphone loads.
