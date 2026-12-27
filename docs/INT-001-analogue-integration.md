# INT-001 - Integrated Analogue Audio Circuit

Date: 27 December 2026

## 1. Objective

Integrate the previously evaluated RC filters and
AD8397 headphone amplifier into a single analogue
audio signal chain.

## 2. Circuit Architecture

Simulated DAC output
-> High-pass coupling filter
-> Low-pass filter
-> AD8397 non-inverting amplifier
-> Headphone load

## 3. Component Configuration

- Coupling capacitor C1: 4.7 uF
- High-pass resistor R3: 10 kOhm
- Low-pass resistor R4: 1 kOhm
- Low-pass capacitor C2: 3.3 nF
- Feedback resistor R2: 10 kOhm
- Ground resistor R1: 10 kOhm
- Amplifier: AD8397
- Supply voltage: +/-5 V
- Test loads: 16, 32, 80 and 300 Ohm

## 4. Test A - Integrated Frequency Response

Reference headphone load: 32 Ohm.

| Frequency | System gain (dB) | Relative to 1 kHz (dB) |
| --- | ---: | ---: |
| 20 Hz | 5.891872 | -0.120677 |
| 1 kHz | 6.012549 | 0 |
| 20 kHz | 5.325730 | -0.686820 |
| 100 kHz | -1.225004 | -7.237553 |

The integrated circuit satisfies the preliminary
frequency response target of +/-1 dB at the
sampled audio frequencies.

The individual amplifier retains a voltage gain
of approximately 6.020572 dB at 1 kHz.

## 5. Filter Loading Analysis

The integrated filters exhibit only minor
additional attenuation relative to the
individual filter simulations at 20 Hz and 20 kHz.

This indicates limited interstage loading under
the simulated conditions.

## 6. Test B - Integrated Transient Analysis

- Input frequency: 1 kHz
- Input amplitude: 0.70710678 V peak
- Simulation duration: 300 ms
- Maximum timestep: 2 us
- Measurement window: 280 to 300 ms

| Load (Ohm) | AC output RMS (V) | Peak current (mA) | Audio power (mW) |
| ---: | ---: | ---: | ---: |
| 16 | 0.999057 | 88.353 | 62.382 |
| 32 | 0.999060 | 44.177 | 31.191 |
| 80 | 0.999062 | 17.671 | 12.477 |
| 300 | 0.999063 | 4.712 | 3.327 |

## 7. Reference Load Performance

At 32 Ohm:

- Input voltage: 0.499993 Vrms
- Filter output voltage: 0.499537 Vrms
- AC output voltage: 0.999060 Vrms
- System voltage gain: 1.998147 V/V
- Audio output power: 31.191296 mW
- Peak load current: 44.176519 mA
- Output DC offset: -0.746488 mV

## 8. Engineering Findings

- The integrated analogue system maintains
  approximately the intended voltage gain.
- The audio-band response satisfies the preliminary
  requirement at the sampled frequencies.
- The target load-driving performance is
  substantially maintained after integration.
- DC offset magnitude remains below 10 mV.
- AC and transient results agree closely at 1 kHz.

## 9. Design Decision

Retain the integrated RC filter and AD8397
configuration as the preliminary analogue
audio subsystem.

Further optimisation is required after selection
of a physical DAC and power supply architecture.

## 10. Limitations

The DAC output is represented by an ideal
sinusoidal voltage source.

The circuit uses ideal power supplies and
purely resistive headphone loads.

The filters have not been validated as a complete
DAC reconstruction filter.

Noise, capacitive load stability, component
tolerances and physical PCB performance
remain unverified.

## 11. Supporting Files

- [AC schematic](../simulation/int01_analogue_ac.asc)
- [Transient schematic](../simulation/int01_analogue_transient.asc)
- [Frequency response measurements](../tests/INT-001-frequency-response.txt)
- [Transient response measurements](../tests/INT-001-transient-response.txt)