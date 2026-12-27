# DAC-001 - Digital-to-Analogue Conversion Fundamentals

Date: 27 December 2026

## 1. Objective

Investigate the fundamentals of digital-to-analogue
conversion using a simplified 3-bit R-2R ladder DAC.

## 2. Simulation Configuration

- DAC architecture: R-2R resistor ladder
- Resolution: 3-bit
- Quantisation levels: 8
- Reference voltage: 3.3 V
- R: 10 kOhm
- 2R: 20 kOhm
- Theoretical LSB voltage: 0.4125 V

## 3. Test A - Digital Code Conversion

| Digital code | Theoretical voltage (V) | Simulated voltage (V) |
| --- | ---: | ---: |
| 000 | 0 | 0 |
| 001 | 0.4125 | 0.412500 |
| 010 | 0.8250 | 0.825000 |
| 011 | 1.2375 | 1.237500 |
| 100 | 1.6500 | 1.650000 |
| 101 | 2.0625 | 2.062500 |
| 110 | 2.4750 | 2.475000 |
| 111 | 2.8875 | 2.887500 |

The simulated output agrees with the
theoretical R-2R voltage conversion.

## 4. Test B - DAC Output Loading

The digital code was fixed at 111.

| Load (Ohm) | Simulated output voltage (V) |
| ---: | ---: |
| 32 | 0.009211 |
| 1000 | 0.262500 |
| 10000 | 1.443750 |
| 100000 | 2.625000 |
| 1000000 | 2.858911 |

The theoretical output resistance of the
ideal R-2R network is 10 kOhm.

A load of 10 kOhm reduces the open-circuit
output voltage by one half.

Direct connection to a 32 Ohm headphone
load produces substantial voltage attenuation.

The results demonstrate the importance
of output buffering and impedance compatibility.

## 5. Test C - Sampled Audio Waveform

- Signal frequency: 1 kHz
- Sampling frequency: 48 kHz
- Resolution: 3-bit
- Sampling intervals per signal period: 48
- Buffer: ideal voltage-controlled voltage source
- Illustrative filter resistance: 3.3 kOhm
- Illustrative filter capacitance: 10 nF

The digital code is updated by behavioural voltage
sources to drive the R-2R resistor ladder.

The raw DAC output exhibits discrete voltage steps.

The buffered and filtered output exhibits
a smoother waveform with phase delay.

The reconstruction filter does not recover
information lost through quantisation.

## 6. Engineering Findings

- Digital code determines the corresponding
  analogue voltage.
- Bit depth determines ideal quantisation resolution.
- Sampling frequency determines the update rate.
- High DAC output impedance can limit load driving.
- Buffering provides isolation between circuit stages.
- Reconstruction filtering reduces unwanted
  higher-frequency components.

## 7. Design Decision

The R-2R circuit is retained as an educational
simulation rather than the final product architecture.

A dedicated audio DAC integrated circuit will
be investigated for the modular USB audio system.

## 8. Limitations

The voltage sources and resistors are idealised.

The sampled waveform uses behavioural digital
bit drivers and does not implement a USB or I2S interface.

The output buffer is ideal.

The demonstration filter is not a final
full-bandwidth audio reconstruction filter.

No physical measurements have been conducted.

## 9. Supporting Files

- [Code sweep netlist](../simulation/dac01_r2r_ladder.cir)
- [Output loading netlist](../simulation/dac01_r2r_loading.cir)
- [Sampled waveform netlist](../simulation/dac01_sampled_waveform.cir)
- [Code sweep results](../tests/DAC-001-code-sweep.txt)
- [Loading results](../tests/DAC-001-output-loading.txt)
- [Waveform simulation log](../tests/DAC-001-sampled-waveform.txt)