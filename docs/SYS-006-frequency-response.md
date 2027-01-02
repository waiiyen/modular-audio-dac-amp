# SYS-006 - Analogue Frequency Response

## Objective

Evaluate analogue filter frequency response,
component tolerance and impedance sensitivity.

## Nominal filter design

- Input coupling capacitor: 4.7 uF
- High-pass resistor: 10 kohm
- Low-pass resistor: 470 ohm
- Low-pass capacitor: 2.2 nF
- Audio bandwidth: 20 Hz to 20 kHz
- Proposed passband flatness: +/-0.2 dB relative to 1 kHz

## SYS-006.1 - Nominal frequency response

Status: PASS

Results:

- High-pass cutoff: 3.388 Hz
- Low-pass cutoff: 153.850 kHz
- Magnitude at 20 Hz: -0.12670 dB
- Magnitude at 1 kHz: -0.00430 dB
- Magnitude at 20 kHz: -0.07671 dB

Phase response:

- 20 Hz: +9.598 degrees
- 1 kHz: -0.178 degrees
- 20 kHz: -7.390 degrees

The nominal passive filter satisfies the
proposed passband flatness requirement.

## SYS-006.2 - Component tolerance analysis

Status: PASS

16 component tolerance corners evaluated.

Assumed tolerances:

- Input capacitor: +/-20 percent
- Resistors: +/-1 percent
- Low-pass capacitor: +/-10 percent

Results:

- Passing corners: 16/16
- Worst relative attenuation: -0.193658 dB
- Remaining flatness margin: 0.006342 dB
- High-pass cutoff range: 2.795 to 4.278 Hz
- Low-pass cutoff range: 138.454 to 172.691 kHz

The nominal design passes but has limited
tolerance margin.

## SYS-006.3 - Filter robustness and optimisation

Two coupling capacitor designs compared:

- Design A: 4.7 uF
- Design B: 6.8 uF

Each design evaluated under eight impedance
combinations at one adverse tolerance corner.

Assumed source impedance:
0.001, 50, 100 and 200 ohms.

Assumed amplifier input resistance:
100 kohm and 1 Mohm.

Design A:

- Passing cases: 4/8
- Worst relative attenuation: -0.232545 dB
- Status: PARTIAL PASS

Design B:

- Passing cases: 8/8
- Worst relative attenuation: -0.176169 dB
- Status: PASS under tested assumptions

## Engineering decision

The 6.8 uF coupling capacitor is a candidate
for improved low-frequency robustness.

The existing 4.7 uF schematic is retained
pending further verification.

If the capacitor is changed, affected system
simulations must be updated and repeated.

## Open verification items

- Actual DAC output impedance.
- Actual amplifier input impedance.
- Capacitor effective capacitance and bias.
- Start-up settling and audible transients.
- Component selection and BOM validation.
- DAC and amplifier intrinsic frequency response.
- Physical frequency-response verification.

## Overall status

Passive filter behavioural analysis completed.
Candidate component optimisation identified.
Hardware performance remains unverified.
