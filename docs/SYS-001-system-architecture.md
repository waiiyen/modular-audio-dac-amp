# SYS-001 - System Architecture and Component Selection

Date: 29 December 2026
Revision: V1 Preliminary Design

## 1. Objectives

Integrate the previously investigated digital, analogue,
amplifier and power supply subsystems into a coherent
modular USB DAC and headphone amplifier architecture.

Reference product: MOONDROP DAWN PRO 2.

The current project remains software-based, with no
physical manufacturing or hardware validation.

## 2. Preliminary System Requirements

- USB-C digital audio input and power.
- Stereo USB Audio Class implementation.
- Initial PCM verification format: 16-bit / 48 kHz.
- Extended PCM target: 24-bit / 96 kHz or higher.
- I2S digital audio interface.
- 3.5 mm single-ended headphone output.
- 4.4 mm balanced headphone output.
- Approximately 4.1 Vrms balanced output into suitable loads.
- Audio frequency range: 20 Hz to 20 kHz.
- Preliminary frequency response target: +/-0.2 dB.
- Evaluation loads: 16, 32, 80 and 300 ohms.
- Final output impedance target below 1 ohm.
- Preliminary USB current budget: 500 mA.
- PEQ excluded from the current project scope.

## 3. System Architecture

USB-C
  -> XMOS XU316
  -> I2S
  -> PCM5102A
  -> Analogue Filter V2
  -> Shared AD8397 Amplifier
  -> 3.5 mm / 4.4 mm Output

A separate power management subsystem provides digital
supply voltages and bipolar analogue supply rails.

## 4. SYS-001A - DAC Filter Optimisation

Original low-pass filter:

- Resistance: 1 kohm
- Capacitance: 3.3 nF
- Nominal cutoff: 48.23 kHz

Revised low-pass filter:

- Resistance: 470 ohm
- Capacitance: 2.2 nF
- Nominal cutoff: 153.91 kHz

Simulated attenuation at 20 kHz:

- Original: -0.69438 dB
- Revised: -0.07671 dB

The revised filter improves audio-band flatness but
provides less attenuation at higher frequencies.

The revised filter retains the original 4.7 uF
coupling capacitor and 10 kohm bias resistor.

Decision: Select Analogue Filter V2 for subsequent
system simulations.

Actual DAC loading and out-of-band noise remain
subject to further verification.

## 5. SYS-001B - Shared Amplifier Architecture

Two AD8397 dual operational amplifiers provide four
amplifier channels for stereo operation.

Single-ended mode:

- Positive amplifier gain: 1.4
- Headphone return connected to ground.

Balanced mode:

- Positive amplifier gain: 1
- Negative amplifier gain: -1 relative to positive output
- Floating differential headphone load.

The negative amplifier remains powered in
single-ended mode in the simulation.

Maximum selected output voltages:

- Single-ended: approximately 2.939 Vrms
- Balanced: approximately 4.098 Vrms

Both output modes operate within the assumed nominal
USB power budget at the selected amplitudes.

Output selection is represented by ideal switches.

Physical connector isolation, switching transients,
muting and fault protection remain unverified.

## 6. SYS-001C - System Power Budget

Nominal assumptions:

- USB voltage: 5.00 V
- Conversion efficiency: 85 percent
- Digital subsystem allowance: 100 mA

Stress assumptions:

- USB voltage: 4.75 V
- Conversion efficiency: 80 percent
- Digital subsystem allowance: 150 mA
- Design current target: 450 mA

Profile 0:

- Maximum nominal USB estimate: 477.75 mA
- Maximum stress USB estimate: 572.48 mA
- Fails the stress condition objective.

Profile 1:

- Maximum stress USB estimate: 444.84 mA
- Minimum margin against 500 mA: 55.16 mA
- All eight operating points meet the assumed
  450 mA stress condition target.

Profile 1 output power per channel:

Single-ended:

- 16 ohm: 109.27 mW
- 32 ohm: 218.56 mW
- 80 ohm: 107.93 mW
- 300 ohm: 28.78 mW

Balanced:

- 16 ohm: 24.78 mW
- 32 ohm: 49.56 mW
- 80 ohm: 140.97 mW
- 300 ohm: 55.98 mW

The derating profiles are simulation configurations,
not implemented automatic impedance detection
or hardware protection mechanisms.

## 7. Power Supply Design Requirements

Nominal amplifier supply rails: +5 V and -5 V.

Profile 0 maximum estimated stereo rail currents:

- Average: 160.60 mA per rail
- Peak: 426.75 mA per rail

Profile 1 maximum estimated stereo rail currents:

- Average: 112.04 mA per rail
- Peak: 271.09 mA per rail

Preliminary power converter design targets:

- 250 mA continuous capability per rail
- 450 mA transient load capability per rail

These targets include engineering margin and do not
represent permitted simultaneous continuous loading
within the assumed USB power budget.

## 8. Preliminary Component Selection

USB Audio Controller: XMOS XU316
DAC: PCM5102A
Headphone Amplifier: 2 x AD8397

Primary power converter candidate: ADP5071
Alternative power converter candidate: TPS65131

Optional post-regulators:

- LT3045 positive LDO
- LT3094 negative LDO

Post-regulation will be evaluated against additional
power loss, dropout voltage, noise and thermal limits.

## 9. Preliminary Bill of Materials

hardware/BOM-v0.1.csv

The BOM is provisional and is not a manufacturing
or purchasing-ready component list.

## 10. Model Availability

The local LTspice installation contains example
schematics, symbols and models for:

- ADP5070
- ADP5071
- LT3045
- LT3045-1
- LT3094

These models are available for future verification.

No manufacturer power converter model has yet
been validated in this project.

## 11. Limitations

- Ideal DAC signal source.
- Ideal amplifier supply rails.
- Purely resistive headphone loads.
- Ideal output selection switches.
- Estimated stereo power consumption.
- Unverified digital subsystem consumption.
- Unverified power conversion efficiency.
- Unverified converter transient response.
- Unverified hardware noise and thermal performance.
- USB current availability remains host-dependent.

## 12. References

https://moondroplab.com/en-products/dawn-pro-2

https://github.com/xmos/sw_usb_audio

https://www.ti.com/lit/ds/symlink/pcm5102a.pdf

https://www.analog.com/en/products/ad8397.html

https://www.analog.com/en/products/adp5071.html

https://www.ti.com/product/TPS65131

https://www.analog.com/en/products/lt3045.html

https://www.analog.com/en/products/lt3094.html

## 13. Status

SYS-001A: Completed.
SYS-001B: Completed at static simulation level.
SYS-001C: Completed under assumed power conditions.
SYS-001D: Preliminary BOM completed.

Next module: SYS-002 - Realistic Power Supply Design.
