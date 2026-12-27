# EXP-006 - AD8397 Headphone Amplifier Performance Evaluation

Date: 27 December 2026

## 1. Objective

Evaluate a higher-current operational amplifier as
a potential headphone output stage.

The AD8397 was selected for initial evaluation
following the current limitation identified in EXP-005.

## 2. Simulation Configuration

- Operational amplifier: AD8397
- Manufacturer: Analog Devices
- Simulation model: AD8397.sub
- Supply voltage: +/-5 V
- Feedback resistor: 10 kOhm
- Ground resistor: 10 kOhm
- Nominal voltage gain: 2 V/V
- Reference input amplitude: 0.70710678 V peak
- Reference signal frequency: 1 kHz

## 3. Component Selection

The AD8397 provides high output current capability
and an available manufacturer SPICE model.

It is evaluated as a candidate component rather
than a final production component.

Manufacturer datasheet:

https://www.analog.com/media/en/technical-documentation/data-sheets/ad8397.pdf

Product information:

https://www.analog.com/en/products/ad8397.html

## 4. Test A - Headphone Load Driving Capability

| Load (Ohm) | Output RMS (V) | Peak current (mA) | Power (mW) |
| ---: | ---: | ---: | ---: |
| 16 | 0.999997 | 88.617 | 62.500 |
| 32 | 1.000000 | 44.308 | 31.250 |
| 80 | 1.000002 | 17.723 | 12.500 |
| 300 | 1.000003 | 4.726 | 3.333 |

The AD8397 model achieves the preliminary output
voltage requirement under all four resistive loads.

The simulated output DC offset is approximately
3.664 mV.

## 5. Test B - AC Frequency Response

| Load (Ohm) | Gain at 20 Hz (dB) | Gain at 1 kHz (dB) | Gain at 20 kHz (dB) | Nominal bandwidth (MHz) |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 6.020542 | 6.020542 | 6.020551 | 31.486 |
| 32 | 6.020572 | 6.020572 | 6.020582 | 34.417 |
| 80 | 6.020591 | 6.020591 | 6.020600 | 36.411 |
| 300 | 6.020600 | 6.020600 | 6.020609 | 37.464 |

The nominal bandwidth is referenced to the
theoretical closed-loop gain of 2 V/V.

The amplifier maintains a near-flat simulated
frequency response across the sampled audio frequencies.

High-frequency gain peaking is visible in the
Bode plot. Stability, feedback resistor selection
and capacitive loading require further investigation.

## 6. Test C - Harmonic Distortion Analysis

Fourier analysis was conducted with:

- Fundamental frequency: 1 kHz
- Harmonics evaluated: 20
- Analysis window: final 10 periods
- Maximum timestep: 100 ns
- Waveform compression disabled
- Relative solver tolerance: 1e-5

| Load (Ohm) | Reported total THD (%) |
| ---: | ---: |
| 16 | 0.000000 |
| 32 | 0.000000 |
| 80 | 0.000000 |
| 300 | 0.000013 |

The reported values are affected by numerical
precision and the limitations of the SPICE macro-model.

The results must not be interpreted as proof of
zero distortion or physical hardware performance.

## 7. Test D - Output Impedance

The input excitation was set to zero.

The external load was removed and a normalized
1 A small-signal AC current was injected into the output.

The output impedance was calculated from:

Zout = Vtest / Itest

| Frequency | Output impedance (Ohm) |
| --- | ---: |
| 20 Hz | 0.000112993 |
| 100 Hz | 0.000115319 |
| 1 kHz | 0.000260890 |
| 10 kHz | 0.002354690 |
| 20 kHz | 0.004705323 |
| 100 kHz | 0.023520722 |
| 1 MHz | 0.235833962 |

The corrected input check confirmed negligible
AC excitation at the amplifier input.

The calculated output impedance satisfies the
preliminary 0.5 Ohm target at the sampled audio frequencies.

PCB traces, connectors and protection components
are not included in this measurement.

## 8. Design Decision

Retain the AD8397 as the primary candidate
for preliminary analogue system integration.

Further evaluation is required for:

- Integrated filter response
- Feedback resistor optimisation
- Capacitive load stability
- Noise performance
- Power supply architecture
- PCB layout and thermal behaviour
- Physical hardware validation

## 9. Limitations

All results are software-based simulations.

The loads are purely resistive.

The power supplies are ideal voltage sources.

Manufacturer macro-model results cannot substitute
for experimental validation.

## 10. Supporting Files

- [Load sweep schematic](../simulation/06_ad8397_load_sweep.asc)
- [Frequency response schematic](../simulation/06_ad8397_frequency_response.asc)
- [THD schematic](../simulation/06_ad8397_thd_analysis.asc)
- [Output impedance schematic](../simulation/06_ad8397_output_impedance.asc)
- [Load sweep measurements](../tests/EXP-006-load-sweep.txt)
- [Frequency response measurements](../tests/EXP-006-frequency-response.txt)
- [THD measurements](../tests/EXP-006-thd-analysis.txt)
- [Output impedance measurements](../tests/EXP-006-output-impedance.txt)