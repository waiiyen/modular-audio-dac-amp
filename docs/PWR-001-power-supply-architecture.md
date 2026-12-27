# PWR-001 - Power Supply Architecture

## Objective

Investigate amplifier power consumption, dual-rail
requirements, negative voltage generation, feedback
regulation and supply ripple filtering.

## PWR-001A - Amplifier Power Consumption

At gain 1.4 and full-scale DAC input:

- 16 ohm output power: 539.214 mW per channel
- 32 ohm output power: 269.608 mW per channel
- 80 ohm output power: 107.844 mW per channel
- 300 ohm output power: 28.758 mW per channel

Estimated stereo amplifier USB current at 16 ohms:
431.69 mA, assuming 85 percent conversion efficiency.

## PWR-001B - Amplitude Sweep

- Quiescent rail current: approximately 9 mA per channel
- Stereo idle power: approximately 180.62 mW
- Highest sampled stereo analogue loss: 814.40 mW
- Highest sampled loss occurred at 75 percent amplitude
  with a 16 ohm load.

## PWR-001C - Power Rail Requirements

Preliminary amplifier-only requirements:

- Positive rail: +5 V
- Negative rail: -5 V
- Average stereo rail demand: approximately 184 mA
- Preliminary continuous current target: 250 mA per rail
- Coincident stereo peak demand: approximately 538 mA

Transient response and decoupling remain unverified.

## PWR-001D - Open-loop Inverting Converter

Output voltages at 27, 54 and 270 ohms:

- -5.103 V
- -5.187 V
- -8.154 V

Fixed-duty control did not maintain load regulation.

## PWR-001E - PI Closed-loop Converter

PI control regulated the 27 and 54 ohm loads.

At 270 ohms regulation failed and the controller
stopped switching during the measurement interval.

The reported efficiency for this condition is invalid
because the output capacitor was discharging.

Integrator windup is a possible contributing mechanism.

## PWR-001F - Hysteretic Regulation

Average output voltages:

- 27 ohms: -4.990518 V
- 54 ohms: -5.003078 V
- 270 ohms: -5.009980 V

All three average voltage errors were below 1 percent.

Output ripple remained substantial.

## PWR-001G - Damped LC Post-filter

Filter components:

- Series inductor: 10 uH
- Filter capacitor: 100 uF
- Damping resistor: 0.47 ohm
- Damping capacitor: 100 uF

| Load | Raw ripple (mVpp) | Filtered ripple (mVpp) | Reduction (dB) |
|------|-------------------|------------------------|----------------|
| 27   | 304.946           | 29.916                 | 20.166         |
| 54   | 1406.799          | 22.909                 | 35.765         |
| 270  | 185.730           | 43.006                 | 12.707         |

Filtered average output voltage:

- 27 ohms: -4.969758 V
- 54 ohms: -4.992265 V
- 270 ohms: -4.987354 V

## Design Decisions

- Dual-rail analogue amplifier architecture retained.
- Commercial regulated DC-DC converter preferred.
- LC filtering and post-regulation to be evaluated.
- Custom converter models retained for education only.

## Limitations

- Ideal USB source and behavioral converter models.
- No physical converter IC validated.
- No measured thermal or electromagnetic performance.
- No load transient or USB current negotiation testing.
- Complete stereo system power budget remains pending.
- Supply-to-audio noise rejection has not been validated.

## Conclusion

Power supply research is complete at the
architectural and educational simulation level.

A production-ready power supply has not yet
been designed or verified.
