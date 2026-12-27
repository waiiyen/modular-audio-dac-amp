# EXP-005 - Headphone Load Driving Capability

Date: 27 December 2026

## Objective

Evaluate the effect of headphone load impedance
and input amplitude on the output performance
of a non-inverting operational amplifier.

## Preliminary Design Target

- Output voltage: 1 Vrms
- Reference load: 32 Ohm
- Required RMS current: 31.25 mA
- Required peak current: 44.19 mA
- Required output power: 31.25 mW
- Nominal voltage gain: 2 V/V

## Test A - Fixed 32 Ohm Load

At an input amplitude of 0.3 V peak:

- Input voltage: 0.212131 Vrms
- Output voltage: 0.424266 Vrms
- Load current: 13.258308 mArms
- Voltage gain: 2.000015 V/V
- Average load power: 5.625047 mW

The amplifier maintains the expected gain
under this low-amplitude test condition.

## Test B - Input Amplitude Sweep

Load impedance: 32 Ohm.

| Input peak (V) | Output RMS (V) | Peak current (mA) | Gain (V/V) | Power (mW) |
| ---: | ---: | ---: | ---: | ---: |
| 0.3 | 0.424266 | 18.750 | 2.000015 | 5.625 |
| 0.5 | 0.635820 | 24.960 | 1.798378 | 12.633 |
| 0.707107 | 0.692923 | 24.960 | 1.385851 | 15.004 |
| 1.0 | 0.727051 | 24.961 | 1.028209 | 16.519 |
| 1.5 | 0.752313 | 24.961 | 0.709290 | 17.687 |
| 2.0 | 0.764410 | 24.962 | 0.540522 | 18.260 |
| 2.5 | 0.771533 | 24.961 | 0.436446 | 18.602 |

The output peak-to-peak voltage saturates near
1.5975 V, while the peak load current remains
approximately 24.96 mA.

These results are consistent with output
current limiting in the simulated configuration.

The highest measured average power does not
represent maximum undistorted audio power.

## Test C - Headphone Load Sweep

Input amplitude: 0.70710678 V peak.

| Load (Ohm) | Output RMS (V) | Peak current (mA) | Gain (V/V) | Power (mW) |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 0.375143 | 24.981 | 0.750288 | 8.796 |
| 32 | 0.692923 | 24.960 | 1.385851 | 15.004 |
| 80 | 1.000004 | 17.678 | 2.000016 | 12.500 |
| 300 | 1.000005 | 4.714 | 2.000016 | 3.333 |

The 16 Ohm and 32 Ohm loads fail to meet
the preliminary output voltage requirement.

The 80 Ohm and 300 Ohm loads achieve the
nominal output voltage and voltage gain.

## Engineering Findings

- Voltage gain alone is insufficient when designing
  a headphone amplifier.
- Lower load impedance requires greater output current.
- Current limiting reduces effective RMS voltage gain
  and introduces waveform distortion.
- The model cannot achieve the target of 1 Vrms
  into 32 Ohm in its current configuration.
- A higher-current output stage or suitable
  headphone amplifier IC should be investigated.

## Design Decision

Evaluate a higher-current amplifier configuration
before selecting the final analogue output architecture.

## Limitations

The headphone loads are purely resistive.

The operational amplifier is a generic model.

THD, noise, thermal performance and stability
have not yet been fully evaluated.

No physical measurements have been performed.

## Supporting Files

- [Fixed load schematic](../simulation/05_opamp_load_32ohm.asc)
- [Amplitude sweep schematic](../simulation/05_opamp_amplitude_sweep.asc)
- [Load sweep schematic](../simulation/05_opamp_load_sweep.asc)
- [Fixed load measurements](../tests/EXP-005-load-32ohm.txt)
- [Amplitude sweep measurements](../tests/EXP-005-amplitude-sweep.txt)
- [Load sweep measurements](../tests/EXP-005-load-sweep.txt)