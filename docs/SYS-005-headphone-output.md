# SYS-005 - Headphone Output Performance

## Objective

Evaluate single-ended and balanced headphone output
performance under different loads, gain settings and
USB power constraints.

## Test configuration

- DAC input: 2.1 Vrms, 1 kHz
- Supply rails: +/-5 V
- Loads: 16, 32, 80 and 300 ohms
- Gain settings: 1.0 and 1.4
- Simulation environment: LTspice 26.2.1
- Single-ended and balanced configurations evaluated separately

## SYS-005.1 - Ideal output sweep

Status: PASS - theoretical model

All eight parameter combinations completed.

Ideal output voltage:

- SE low gain: 2.099 Vrms
- SE high gain: 2.938 Vrms
- BAL low gain: 4.198 Vrms
- BAL high gain: 5.877 Vrms

Maximum theoretical balanced power:
2158.44 mW per channel at 16 ohms, high gain.

Maximum theoretical balanced peak load current:
519.47 mA.

These values are theoretical and are not hardware ratings.

## SYS-005.2 - Amplifier power budget

Status: PARTIAL PASS

Ideal Class-B stereo output-stage approximation.

- SE: 8/8 cases within the modelled 475 mA limit.
- BAL: 5/8 cases within the modelled 475 mA limit.
- BAL: 3/8 cases exceed the limit.
- Maximum BAL current demand: 1322.71 mA.
- BAL 32 ohms, low gain: 472.46 mA.

Results exclude auxiliary consumption, amplifier
quiescent current and converter losses.

Full-scale operation cannot be guaranteed within
the specified USB power budget.

## SYS-005.3 - Output power derating

Status: PASS - behavioural model only

Assumptions:

- Average USB current target: 450 mA
- Reference current limit: 475 mA
- Converter efficiency: 85 percent
- Baseline current: 100, 200 and 350 mA

Results:

- 24 SE cases and 24 BAL cases evaluated.
- All 48 cases meet the average current target.
- Maximum average current: 449.953 mA.
- Minimum margin against 475 mA: 25.047 mA.
- Maximum attenuation: -23.846 dB.

Example: 32-ohm load, high gain, 200 mA baseline:

- SE: 269.81 mW per channel.
- BAL: 111.29 mW per channel.

## Engineering findings

1. USB power limits achievable headphone output power.
2. Balanced output does not necessarily provide more
   power under a constrained supply budget.
3. High gain does not guarantee higher usable power.
4. Load-dependent digital attenuation is a candidate
   firmware mitigation, not an implemented feature.
5. Load impedance detection or a conservative
   fixed attenuation policy requires further design.

## Open verification items

- Actual baseline USB current.
- Converter efficiency and transient behaviour.
- AD8397 output current and voltage swing.
- Amplifier clipping, thermal behaviour and stability.
- Instantaneous current versus average current.
- USB enumeration and compliance.
- Physical validation of output power and distortion.

## Overall status

Behavioural simulation completed.

Hardware performance remains unverified.
