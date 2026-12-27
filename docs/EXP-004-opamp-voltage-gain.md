# EXP-004 - Operational Amplifier and Voltage Gain

Date: 27 December 2026

## Objective

Investigate closed-loop voltage amplification using
a non-inverting operational amplifier configuration.

## Simulation Configuration

- Operational amplifier: UniversalOpamp2
- Feedback resistor: 10 kOhm
- Ground resistor: 10 kOhm
- Supply voltage: +/-5 V
- Input frequency: 1 kHz
- Input amplitude: 0.70710678 V peak
- Theoretical closed-loop gain: 2 V/V

## Engineering Calculation

Av = 1 + Rf/Rg

Av = 1 + 10000/10000 = 2 V/V

Theoretical voltage gain: 6.0206 dB.

## Verified Simulation Results

| Parameter | Simulated value |
| --- | ---: |
| Input peak-to-peak voltage | 1.414211 V |
| Output peak-to-peak voltage | 2.828445 V |
| Voltage gain | 2.000017 V/V |

The simulated gain agrees closely with the
theoretical closed-loop gain.

## Conclusion

The non-inverting amplifier configuration
successfully provides voltage amplification.

Load-driving capability requires separate evaluation
and is investigated in EXP-005.

## Limitations

UniversalOpamp2 is a generic simulation model.
The results do not establish the performance of
a selected physical operational amplifier.

## Supporting Files

- [Schematic](../simulation/04_opamp_noninverting.asc)
- [Measurements](../tests/EXP-004-noninverting.txt)