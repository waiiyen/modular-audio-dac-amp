# SYS-002 - Integrated Power Supply and Stereo Amplifier

## Status

Simulation phase completed.
Preliminary hardware design approved for schematic development.
Physical hardware validation remains pending.

## Selected Architecture

- USB-C powered audio device
- XMOS XU316 candidate USB audio interface
- PCM5102A candidate stereo DAC
- ADP5071 dual-rail DC-DC converter
- LT3045 positive post-regulator
- LT3094 negative post-regulator
- Two dual AD8397 operational amplifiers
- 3.5 mm single-ended output
- 4.4 mm balanced output

## Power Supply Configuration

- Positive raw rail: approximately +5.66 V
- Negative raw rail: approximately -5.92 V
- Regulated analogue rails: +/-5 V
- Positive converter output capacitor: 10 uF
- Negative converter output capacitor: 22 uF
- Positive feedback resistors: 600k and 100k
- Negative feedback resistors: 850k and 100k

The original negative rail exhibited insufficient headroom
during load transients.

Increasing capacitance alone provided limited improvement.

Increasing the negative converter voltage substantially
improved LT3094 headroom and ripple rejection.

## Converter Optimisation

Original negative transient headroom: 220.17 mV
Optimised negative transient headroom: 637.50 mV

Negative feedback resistance selected: 850k
Negative converter output capacitance selected: 22 uF

## LDO Ripple Validation

Test frequency: 100 kHz
Injected input ripple: 10 mV peak-to-peak

Optimised worst-sag positive PSRR: 78.93 dB
Optimised worst-sag negative PSRR: 70.68 dB

Positive output ripple: 1.132 uV peak-to-peak
Negative output ripple: 2.924 uV peak-to-peak

These values represent simulated ripple rejection under
specific test conditions, not measured broadband noise.

## SYS-002G1 - Integrated Power Supply

USB input voltage: 4.75 V

High-load condition:
- Approximately 112 mA per rail
- Positive regulated rail: +4.9999 V
- Negative regulated rail: -4.9988 V
- Power supply efficiency: 76.30 percent
- Estimated total USB current: 458.94 mA

The initial high-load configuration exceeded the internal
450 mA design target.

## SYS-002G2 - Integrated Stereo Amplifier

Four operational amplifier sections were simulated with
the switching converter and both linear regulators.

Single-ended, 32 ohm:
- DAC scale: 0.82
- Output: 2.40957 Vrms
- Audio power: 181.44 mW/channel
- Estimated USB current: 438.87 mA

Balanced, 80 ohm:
- DAC scale: 0.72
- Output: 3.02243 Vrms
- Audio power: 114.19 mW/channel
- Estimated USB current: 438.41 mA

Both cases passed the internal 450 mA design target.

Integrated switching simulations used reduced SET
capacitance of 4.7 nF to accelerate simulation.

The intended hardware SET capacitance remains 4.7 uF.

## SYS-002H - Final Operating Profile

Test frequency: 1 kHz
Input supply assumption: 4.75 V
Simulation duration: 300 ms
Measurement interval: 280 to 300 ms

All eight operating cases passed the estimated current budget.

| Mode | Load | DAC scale | Vrms | mW/channel | Estimated USB mA |
|---|---:|---:|---:|---:|---:|
| SE | 16 | 0.40 | 1.1754 | 86.35 | 438.15 |
| SE | 32 | 0.82 | 2.4096 | 181.44 | 443.43 |
| SE | 80 | 1.00 | 2.9385 | 107.94 | 349.95 |
| SE | 300 | 1.00 | 2.9385 | 28.78 | 284.41 |
| BAL | 16 | 0.14 | 0.5877 | 21.59 | 437.59 |
| BAL | 32 | 0.28 | 1.1754 | 43.17 | 437.80 |
| BAL | 80 | 0.72 | 3.0224 | 114.19 | 443.58 |
| BAL | 300 | 0.97619 | 4.0979 | 55.98 | 326.60 |

USB estimation includes a 150 mA digital current allowance
and an additional 5 mA modelling allowance.

The estimate uses an affine power model calibrated from
SYS-002G1 and cross-checked against SYS-002G2.

Worst-case estimated USB current: 443.58 mA
Minimum internal design margin: 6.42 mA

The final profile used ideal regulated rails. Not all eight
cases were directly simulated with the switching supply.

## DC Offset and Signal Verification

Maximum simulated SE offset magnitude: 0.880 mV
Maximum simulated BAL offset magnitude: 5.839 mV

All eight crest factor measurements were close to sqrt(2).

No significant clipping was indicated by the measured
gain and crest factors.

## Thermal Considerations

Maximum simulated stereo amplifier dissipation: 979.03 mW.

Low-impedance balanced operation has lower efficiency
in the selected amplifier configuration.

Package selection, copper area, junction temperatures and
enclosure thermal behaviour require further validation.

## Limitations and Outstanding Requirements

- No physical prototype measurements.
- No verified USB compliance or inrush current compliance.
- Digital current consumption remains an assumption.
- XMOS firmware and hardware are not yet implemented.
- PCM5102A is represented by ideal analogue signal sources.
- Load-dependent DAC limits are not yet implemented.
- Output routing, jack detection and muting remain pending.
- Actual hardware startup with 4.7 uF SET capacitors remains pending.
- Final THD+N, SNR and EMI performance are not verified.
- Power compensation and component ratings require hardware review.
- Earlier unsuccessful ripple and regulation experiments are
  retained as development evidence, not acceptance results.
- Local LTspice model paths may require adaptation on other PCs.

## Next Phase

HW-001: KiCad project and hierarchical schematic development.
HW-002: USB audio interface and DAC schematic.
HW-003: Power supply schematic.
HW-004: Analogue filter and headphone amplifier schematic.
HW-005: Output protection and connector circuitry.
HW-006: ERC, component selection and preliminary PCB layout.

