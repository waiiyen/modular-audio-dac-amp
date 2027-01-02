# SYS-007 - Noise, Distortion and DC Offset

## Objective

Evaluate amplifier thermal noise, estimated SNR,
harmonic distortion, estimated THD+N and DC offset.

## SYS-007.1 - Resistor thermal noise

Status: COMPLETED

Bandwidth: 20 Hz to 20 kHz
Temperature: 27 degrees Celsius

Integrated output noise:

- SE low gain: 1.216 uVrms
- SE high gain: 1.469 uVrms
- BAL low gain: 3.541 uVrms
- BAL high gain: 3.906 uVrms

## SYS-007.2 - Amplifier noise

Status: COMPLETED - APPROXIMATE MODEL

AD8397 white-noise assumptions:

- Voltage noise density: 4.5 nV/sqrt(Hz)
- Current noise density: 1.5 pA/sqrt(Hz)

Integrated output noise:

- SE low gain: 1.617 uVrms
- SE high gain: 1.921 uVrms
- BAL low gain: 4.816 uVrms
- BAL high gain: 5.244 uVrms

Estimated SNR at 100 mVrms output:

- SE low gain: 95.83 dB
- SE high gain: 94.33 dB
- BAL low gain: 86.35 dB
- BAL high gain: 85.61 dB

DAC noise, flicker noise and supply interference
are excluded.

## SYS-007.3 - Harmonic distortion

Status: COMPLETED - ISSUES IDENTIFIED

Manufacturer AD8397 SPICE macromodel.
Model header revision: August 2012.

Conditions:

- Supply rails: +/-5 V
- High gain: 1.4
- Loads: 32 and 300 ohms
- Input: 0.1, 1.0 and 2.1 Vrms
- Frequency: 1 kHz
- Configurations: SE and BAL
- Total cases: 12

Full-scale simulated THD:

- SE 32 ohms: 0.024759 percent
- SE 300 ohms: 0.024759 percent
- BAL 32 ohms: 0.335167 percent
- BAL 300 ohms: 0.024759 percent

Direct Newton iteration reported convergence warnings.
Transient measurements were obtained.

Very low reported THD values must not be interpreted
as proof of distortion-free hardware.

## SYS-007.4 - Estimated THD+N

Status: ANALYTICAL ESTIMATE

Worst tested configuration:

- Balanced output
- 32-ohm load
- High gain
- Full-scale input
- Partial harmonic distortion: 0.333460 percent
- Estimated THD+N: approximately 0.33346 percent

Estimate combines separate noise and harmonic
models and is not a direct hardware measurement.

## SYS-007.5 - DC offset investigation

Status: DESIGN ISSUE IDENTIFIED

All 12 operating points converged using Gmin stepping.

Existing 10-kohm input resistor:

- SE low gain: 9.773 mV absolute offset
- SE high gain: 15.722 mV
- BAL low gain: 30.295 mV
- BAL high gain: 42.194 mV

Alternative 2.2-kohm input resistor:

- SE low gain: 0.562 mV
- SE high gain: 1.253 mV
- BAL low gain: 9.625 mV
- BAL high gain: 13.256 mV

Inferred macromodel input bias current:
approximately 1.325 uA.

Reducing input resistance improves simulated
offset but does not eliminate the issue.

Proposed internal offset targets:

- Below 5 mV: preferred
- 5 to 10 mV: review
- Above 10 mV: investigate

Results:

- 3/12 cases below 5 mV
- 3/12 cases between 5 and 10 mV
- 6/12 cases above 10 mV

These are internal design targets, not universal
headphone safety limits.

## Engineering findings

1. SE low gain provides the lowest modelled noise.
2. BAL high gain exhibits increased distortion
   under low-impedance full-scale loading.
3. Simulated DC offset is sensitive to input resistance.
4. Feedback resistor optimisation and DC offset
   compensation require further investigation.
5. Changing the input resistor requires recalculation
   of the analogue high-pass filter.
6. Model convergence and accuracy require validation.

## Model dependency

Download the official AD8397 SPICE macromodel from:

https://www.analog.com/en/products/ad8397.html

After accepting the manufacturer's licence, place it at:

simulation/models/AD8397.cir

Normalise line endings to CRLF if required, and
comment the standalone pin-description header.
Do not modify the electrical model equations.

The third-party model is excluded from this repository.

## Overall status

Simulation investigation completed.
Design issues remain open.
Physical performance remains unverified.

Local model SHA256: 76723C6C7BFB8D12FE275032C7B76F87EFF8FEEA7B7A007861F25321469601D4
