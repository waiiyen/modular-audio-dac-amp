# EXP-002 — Headphone Load and Output Impedance Analysis

## 1. Experiment Information

- Project: EEE-P01 — Modular Audio DAC & Headphone Amplifier
- Date: 17 December 2026
- Author: Trinh Huy (Jimmy)
- Software: LTspice 26.2.1 for Windows
- Analysis: Transient analysis and parameter sweeps
- Status: Simulation completed

## 2. Objective

To investigate the effects of non-zero source output
impedance on the voltage, current and power delivered
to different resistive headphone loads.

The experiment extends the ideal voltage source model
developed in EXP-001.

## 3. Circuit Configuration

- Input signal: SINE(0 1 1000)
- Peak input voltage: 1 V
- Frequency: 1 kHz
- DC offset: 0 V
- Simulation duration: 5 ms
- Maximum time step: 1 us
- Simulation temperature: 27 degrees Celsius
- Solver: Normal
- Integration method: Trapezoidal

Transient analysis:

    .tran 0 5m 0 1u

The circuit consists of an ideal voltage source, a series
source resistance Rs and a headphone load resistance RL.

## 4. Theoretical Calculations

### 4.1. Output Voltage

    Vout_peak = Vin_peak * RL / (Rs + RL)

### 4.2. RMS Output Voltage

    Vout_rms = Vout_peak / sqrt(2)

### 4.3. Load Current

    Ipeak = Vin_peak / (Rs + RL)

    Irms = Ipeak / sqrt(2)

### 4.4. Average Load Power

    Pload = Vout_rms^2 / RL

### 4.5. Voltage Loss

    Voltage_loss_percent = 100 * (1 - Vout_peak / Vin_peak)

### 4.6. Voltage Gain

    Gain_dB = 20 * log10(Vout_peak / Vin_peak)

### 4.7. Nominal Damping Factor

    DF = RL / Rs

## 5. Test A — Fixed Output Impedance

- Source resistance: 10 ohms
- Load resistance: 32 ohms

| Parameter | Simulated value |
|---|---:|
| Input peak voltage | 0.999998 V |
| Output peak voltage | 0.761903 V |
| Output RMS voltage | 0.538746 V |
| Peak current | 23.809478 mA |
| RMS current | 16.835820 mA |
| Average load power | 9.070235 mW |
| Voltage loss | 23.809526% |
| Voltage gain | -2.361987 dB |

The output voltage and load power agree closely with
the analytical voltage-divider model.

Compared with EXP-001, the addition of a 10-ohm
source resistance reduces the load power by
approximately 41.95%.

## 6. Test B — Output Impedance Parameter Sweep

The headphone load was fixed at 32 ohms.

The source resistance was varied using:

    .step param Rout list 0.1 1 4 10 32 100

| Rs (ohms) | Vout peak (V) | Load power (mW) | Gain (dB) |
|---:|---:|---:|---:|
| 0.1 | 0.996883 | 15.527697 | -0.027101 |
| 1 | 0.969695 | 14.692281 | -0.267279 |
| 4 | 0.888887 | 12.345597 | -1.023051 |
| 10 | 0.761903 | 9.070235 | -2.361987 |
| 32 | 0.499999 | 3.906224 | -6.020600 |
| 100 | 0.242424 | 0.918268 | -12.308479 |

- Configurations: 6
- Successful measurement results: 48
- Simulation runtime: 0.250 seconds

Increasing the source resistance reduces the voltage
and power delivered to the headphone load.

## 7. Test C — Nested Parameter Sweep

Both source resistance and load resistance were varied.

    .step param Rout list 0.1 1 4 10 32 100
    .step param Rload list 16 32 80 300

- Source resistance values: 6
- Load resistance values: 4
- Total configurations: 24
- Successful measurement results: 192
- Simulation runtime: 0.971 seconds

### 7.1. Measured Voltage Loss (%)

| Rs (ohms) | 16 ohms | 32 ohms | 80 ohms | 300 ohms |
|---:|---:|---:|---:|---:|
| 0.1 | 0.6211 | 0.3115 | 0.1248 | 0.0333 |
| 1 | 5.8824 | 3.0303 | 1.2346 | 0.3322 |
| 4 | 20.0000 | 11.1111 | 4.7619 | 1.3158 |
| 10 | 38.4615 | 23.8095 | 11.1111 | 3.2258 |
| 32 | 66.6667 | 50.0000 | 28.5714 | 9.6386 |
| 100 | 86.2069 | 75.7576 | 55.5556 | 25.0000 |

### 7.2. Measured Average Load Power (mW)

| Rs (ohms) | 16 ohms | 32 ohms | 80 ohms | 300 ohms |
|---:|---:|---:|---:|---:|
| 0.1 | 30.8628 | 15.5277 | 6.2344 | 1.6655 |
| 1 | 27.6815 | 14.6923 | 6.0966 | 1.6556 |
| 4 | 19.9999 | 12.3456 | 5.6689 | 1.6231 |
| 10 | 11.8342 | 9.0702 | 4.9382 | 1.5609 |
| 32 | 3.4722 | 3.9062 | 3.1888 | 1.3609 |
| 100 | 0.5945 | 0.9183 | 1.2346 | 0.9375 |

## 8. Engineering Discussion

The simulation results demonstrate that source output
impedance significantly influences the voltage and
power delivered to a resistive headphone load.

Low-impedance loads experience greater voltage loss
for a given source resistance.

At a source resistance of 1 ohm, the measured voltage
loss remains below 6% for all four tested loads.

The results support the selection of a low output
impedance as a preliminary design requirement.

Low-impedance headphones require greater current
capability to achieve a given power level.

High-impedance headphones require a greater voltage
swing to achieve the same power level.

Both constraints must be considered when selecting
operational amplifiers and output-stage components.

## 9. Proposed Design Requirements

- Primary load: 32 ohms
- Additional test loads: 16, 80 and 300 ohms
- Target output impedance: 1 ohm or lower
- Preferred output impedance: 0.5 ohms or lower
- Target output voltage: 1 Vrms into 32 ohms
- Target output power: 31.25 mW per channel

These are proposed design targets rather than verified
performance specifications of a physical amplifier.

## 10. Limitations

- The voltage source is ideal.
- Source impedance is modelled as a pure resistance.
- Headphone loads are purely resistive.
- Frequency-dependent impedance is excluded.
- Amplifier current limiting is excluded.
- Noise, distortion and thermal effects are excluded.
- Headphone sensitivity and acoustic output are not modelled.
- No physical hardware validation has been conducted.

## 11. Conclusion

The fixed-resistance and parameter sweep simulations
demonstrate the effect of source output impedance
on headphone voltage, current and power.

A low output impedance is therefore adopted as a
preliminary requirement for the headphone amplifier
subsystem.

Further investigation is required using realistic
amplifier models and frequency-dependent loads.

## 12. Supporting Files

- [Fixed impedance schematic](../simulation/02_output_impedance.asc)
- [Output impedance sweep](../simulation/02_output_impedance_sweep.asc)
- [Nested headphone load sweep](../simulation/02_headphone_load_sweep.asc)
- [Fixed impedance measurements](../tests/EXP-002-fixed-impedance.txt)
- [Output impedance sweep measurements](../tests/EXP-002-output-impedance-sweep.txt)
- [Nested sweep measurements](../tests/EXP-002-headphone-load-sweep.txt)

## 13. Next Experiment

EXP-003 — Analogue RC Filter and Frequency Response
