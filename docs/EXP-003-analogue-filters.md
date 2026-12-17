# EXP-003 - Analogue RC Filters and Frequency Response

## 1. Experiment Information

- Project: EEE-P01
- Date: 17 December 2026
- Author: Trinh Huy (Jimmy)
- Software: LTspice 26.2.1 for Windows
- Analysis: AC small-signal analysis
- Status: Simulation completed

## 2. Objective

To investigate first-order passive RC filters and select
preliminary component values for an analogue audio signal
conditioning stage.

The primary design objective is to maintain the frequency
response within +/-1 dB relative to 1 kHz across the audio
band from 20 Hz to 20 kHz.

## 3. Theory

### 3.1. Capacitive Reactance

    Xc = 1 / (2 * pi * f * C)

### 3.2. Low-Pass Transfer Function

    H(s) = 1 / (1 + sRC)

### 3.3. High-Pass Transfer Function

    H(s) = sRC / (1 + sRC)

### 3.4. Cutoff Frequency

    fc = 1 / (2 * pi * R * C)

At the cutoff frequency, the magnitude is approximately
-3.0103 dB relative to the passband.

A first-order filter has an asymptotic roll-off of
20 dB per decade.

## 4. Test A - Baseline Low-Pass Filter

### Configuration

- Resistance: 1 kilohm
- Capacitance: 6.8 nF
- AC amplitude: 1 V
- AC phase: 0 degrees
- Frequency range: 10 Hz to 10 MHz
- Resolution: 1000 points per decade

    .ac dec 1000 10 10Meg
    .options meascplxfmt=bode

### Simulation Results

| Frequency | Magnitude (dB) | Phase (degrees) |
| --- | ---: | ---: |
| 20 Hz | -0.000003 | -0.048960 |
| 1 kHz | -0.007921 | -2.446512 |
| 20 kHz | -2.380945 | -40.514322 |
| 100 kHz | -12.845395 | -76.826967 |
| 1 MHz | -32.616154 | -88.659229 |

- Simulated cutoff: 23405.138714 Hz
- Relative gain at 20 kHz: -2.373024 dB
- Audio response requirement: FAIL

The baseline filter does not satisfy the preliminary
audio frequency response target.

## 5. Test B - Low-Pass Capacitor Optimisation

Resistance was fixed at 1 kilohm.

    .step param Cfilter list 1n 2.2n 3.3n 4.7n 6.8n

| C (nF) | Cutoff (kHz) | Relative gain at 20 kHz (dB) | Result |
| ---: | ---: | ---: | --- |
| 1.0 | 159.155 | -0.0679 | PASS |
| 2.2 | 72.343 | -0.3190 | PASS |
| 3.3 | 48.229 | -0.6873 | PASS |
| 4.7 | 33.863 | -1.2958 | FAIL |
| 6.8 | 23.405 | -2.3730 | FAIL |

### Selected Preliminary Configuration

- Resistance: 1 kilohm
- Capacitance: 3.3 nF
- Cutoff frequency: 48.229 kHz
- Gain at 20 kHz: -0.689158 dB
- Relative gain at 20 kHz: -0.687291 dB
- Phase at 20 kHz: -22.523307 degrees
- Gain at 100 kHz: -7.242103 dB
- Gain at 1 MHz: -26.343966 dB

The 3.3 nF capacitor provides the greatest high-frequency
attenuation among the tested values that satisfy the
individual filter response requirement.

## 6. Test C - High-Pass Capacitor Optimisation

A series coupling capacitor and a 10-kilohm resistance
were used to investigate low-frequency attenuation.

The resistance represents an assumed input resistance
of a subsequent amplifier stage.

    .ac dec 1000 0.1 1Meg
    .step param Ccouple list 100n 470n 1u 2.2u 4.7u

| C (uF) | Cutoff (Hz) | Relative gain at 20 Hz (dB) | Result |
| ---: | ---: | ---: | --- |
| 0.10 | 159.155 | -17.9752 | FAIL |
| 0.47 | 33.863 | -5.8684 | FAIL |
| 1.00 | 15.916 | -2.1294 | FAIL |
| 2.20 | 7.234 | -0.5338 | PASS |
| 4.70 | 3.386 | -0.1227 | PASS |

### Selected Preliminary Configuration

- Resistance: 10 kilohms
- Capacitance: 4.7 uF
- Cutoff frequency: 3.386 Hz
- Gain at 20 Hz: -0.122749 dB
- Relative gain at 20 Hz: -0.122699 dB
- Phase at 20 Hz: 9.609829 degrees

The 4.7 uF capacitor provides additional low-frequency
response margin for subsequent circuit integration.

## 7. Preliminary Filter Requirements

| Parameter | Selected value |
| --- | --- |
| Low-pass resistance | 1 kilohm |
| Low-pass capacitance | 3.3 nF |
| Low-pass cutoff | 48.229 kHz |
| High-pass resistance | 10 kilohms |
| High-pass capacitance | 4.7 uF |
| High-pass cutoff | 3.386 Hz |
| Audio bandwidth | 20 Hz to 20 kHz |
| Response target | Within +/-1 dB relative to 1 kHz |

These values are preliminary design candidates.

## 8. Engineering Discussion

The low-pass filter attenuates high-frequency components
while maintaining the required audio passband.

The high-pass filter demonstrates how AC coupling can
attenuate DC and low-frequency signal components.

The selected filters individually satisfy the preliminary
audio frequency response requirement in their simulated
configurations.

The combined response has not yet been verified.
Direct interconnection may introduce loading effects.

Whether AC coupling is required in the final amplifier
will depend on the DAC output architecture, DC bias
requirements and power supply arrangement.

## 9. Reproducibility

The schematic filenames and simulation logs were corrected
after a file organisation issue.

All three circuits were subsequently rerun using LTspice
batch mode.

The following simulation runs completed with exit code 0:

- Baseline low-pass filter: 0.050 seconds
- Low-pass parameter sweep: 0.128 seconds
- High-pass parameter sweep: 0.120 seconds

The numerical values presented above were obtained from
the original recorded measurement results. The accompanying
logs contain the subsequent batch-mode runs.

## 10. Limitations

- Ideal resistors and capacitors are used.
- Component tolerances have not been evaluated.
- Capacitor leakage and parasitic effects are excluded.
- DAC output impedance is not included.
- Practical amplifier input loading is not included.
- Combined filter performance remains unverified.
- DAC reconstruction and imaging rejection requirements
  have not yet been established.
- No physical hardware measurements have been conducted.

## 11. Conclusion

The simulations demonstrate the fundamental frequency
response of first-order RC filters.

Preliminary component values have been selected for
subsequent analogue circuit development.

Further verification is required after integration with
the operational amplifier and practical DAC architecture.

## 12. Supporting Files

- [Baseline low-pass schematic](../simulation/03_rc_lowpass.asc)
- [Low-pass sweep schematic](../simulation/03_rc_lowpass_sweep.asc)
- [High-pass sweep schematic](../simulation/03_rc_highpass.asc)
- [Baseline measurements](../tests/EXP-003-lowpass.txt)
- [Low-pass sweep measurements](../tests/EXP-003-lowpass-sweep.txt)
- [High-pass sweep measurements](../tests/EXP-003-highpass-sweep.txt)

## 13. Next Experiment

EXP-004 - Operational Amplifier, Negative Feedback and Voltage Gain
