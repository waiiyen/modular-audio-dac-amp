# AMP-002 - Balanced Headphone Amplifier

## 1. Objective

Investigate a bridge-tied-load (BTL) headphone amplifier
using AD8397 operational amplifiers.

The objectives are to:

- Produce approximately 4.1 Vrms differential output.
- Investigate output power across headphone impedances.
- Estimate stereo amplifier power consumption.
- Evaluate operation within a preliminary USB power budget.
- Investigate harmonic distortion using the SPICE macromodel.

## 2. Circuit Architecture

Each audio channel uses two amplifier stages:

- Non-inverting unity-gain amplifier.
- Inverting unity-gain amplifier.

The headphone load is connected between the two active
outputs instead of between an output and ground.

Differential output:

Vdiff = Vout_positive - Vout_negative

For ideal opposite-phase signals:

Vdiff = 2 * Vin

The amplifier operates from ideal +/-5 V supply rails.

A complete stereo balanced implementation requires four
amplifier channels.

## 3. AMP-002A - Balanced Output Investigation

Simulation:

simulation/amp02_balanced_output.cir

Test conditions:

- Nominal DAC output: 2.1 Vrms
- Signal frequency: 1 kHz
- Load impedances: 16, 32, 80 and 300 ohms
- DAC amplitude: 50% and 100%

Full-scale simulation results:

| Load | Output RMS | Audio power | Peak load current |
|------|------------|-------------|-------------------|
| 16 ohm | 4.196 V | 1100.4 mW | 371.3 mA |
| 32 ohm | 4.196 V | 550.2 mW | 185.6 mA |
| 80 ohm | 4.196 V | 220.1 mW | 74.3 mA |
| 300 ohm | 4.196 V | 58.7 mW | 19.8 mA |

These results demonstrate the differential voltage gain
but do not establish safe hardware operating limits.

## 4. AMP-002B - USB Power Budget

Simulation:

simulation/amp02_balanced_power_budget.cir

Preliminary design assumptions:

- USB input voltage: 5 V
- USB current budget: 500 mA
- Digital subsystem allowance: 100 mA
- Power conversion efficiency: 85%

The USB current budget is a design assumption and is not
a guaranteed capability of every USB host.

Estimated USB current at full DAC amplitude reaches
approximately 1.197 A for the amplifier alone at 16 ohms.

Therefore, unrestricted balanced output is unsuitable
for the assumed USB power budget.

At idle, estimated stereo amplifier consumption is
approximately 360-368 mW.

## 5. AMP-002C - Harmonic Distortion Investigation

Simulation:

simulation/amp02_balanced_thd.cir

Selected operating points:

| Load | DAC scale | Output RMS | Power/channel | Total USB current |
|------|-----------|------------|---------------|-------------------|
| 16 ohm | 0.25 | 1.049 V | 68.776 mW | 462.708 mA |
| 32 ohm | 0.50 | 2.098 V | 137.554 mW | 462.930 mA |
| 80 ohm | 0.97619 | 4.096 V | 209.733 mW | 402.507 mA |
| 300 ohm | 0.97619 | 4.096 V | 55.929 mW | 243.423 mA |

All selected operating points remain within the assumed
500 mA USB current budget.

The simulated differential gain is approximately 1.998.

Differential DC offset is approximately -6.05 mV.

Fourier analysis:

- Fundamental frequency: 1 kHz
- Number of harmonics: 20
- Number of analysed periods: 10
- Maximum transient timestep: 1 us
- Relative tolerance: 1e-5

LTspice reported partial harmonic distortion of
approximately 0.000003 percent.

The reported total harmonic distortion was 0.000000
percent. The partial and total results are inconsistent.

These results must not be interpreted as measured
hardware distortion or commercial THD+N performance.

## 6. Engineering Trade-offs

Balanced topology provides a higher differential output
voltage but requires additional amplifier channels.

Consequences include:

- Increased quiescent power consumption.
- Increased power supply requirements.
- Increased heat dissipation.
- Increased circuit complexity.

Under the selected USB power budget, the existing
single-ended topology provides more audio power at some
low-impedance operating points.

Balanced operation provides a voltage advantage for
higher-impedance headphones.

## 7. Design Decisions

- Retain both output architectures for system evaluation.
- Retain approximately 4.1 Vrms as a balanced voltage target.
- Do not assume unrestricted full-scale output at low impedances.
- Treat load-dependent amplitude settings as simulation profiles.
- Do not assume automatic headphone impedance detection.
- Evaluate realistic power conversion and thermal constraints.
- Exclude PEQ and DSP processing from the current project scope.

## 8. Limitations

- The DAC output is represented by an ideal voltage source.
- Supply rails are ideal voltage sources.
- Headphone loads are purely resistive.
- Stereo consumption is estimated by scaling one channel.
- USB power conversion efficiency is assumed.
- Digital subsystem consumption has not been measured.
- Real output current capability has not been verified.
- Thermal behaviour has not been validated.
- Noise and hardware THD+N have not been validated.
- Local AD8397 SPICE model paths may require adjustment
  when running the simulations on another computer.

## 9. Verification Status

- Balanced topology: PASS (simulation)
- Differential voltage gain: PASS (simulation)
- Load sweep: COMPLETED
- USB power budget investigation: COMPLETED
- Fourier analysis: COMPLETED
- Hardware distortion validation: PENDING
- Hardware thermal validation: PENDING

Status: Completed at preliminary simulation level.
