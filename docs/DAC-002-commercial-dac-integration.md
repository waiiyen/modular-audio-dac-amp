# DAC-002 - Commercial DAC Integration

## Objective

Evaluate the compatibility between a PCM5102A nominal
full-scale output and the AD8397 headphone amplifier.

## Simulation Configuration

- DAC reference: PCM5102A
- DAC model: ideal voltage source
- Full-scale output: 2.1 Vrms
- Amplifier: AD8397 LTspice macromodel
- Supply rails: +/-5 V
- Input frequency: 1 kHz
- Load resistance: 16, 32, 80 and 300 ohms
- Feedback resistor R1: 10 kohms

## DAC-002A - Output Compatibility

The original gain of 2 V/V required 4.2 Vrms output
at DAC full scale.

This exceeded the available voltage swing.

Measured full-scale output into 32 ohms:

- Output voltage: 3.76025 Vrms
- System gain: 1.79062
- DC offset: 24.005 mV

Clipping was observed.

## DAC-002B - Gain Optimisation

Gain values between 1.0 and 2.0 were investigated.

At 32 ohms, no clipping was identified by the
selected measurements up to gain 1.5.

Gain compression began at gain 1.6.

Gain 1.4 was selected as the preliminary design
candidate to provide additional voltage headroom.

## DAC-002C - Load Validation

Gain values of 1.0, 1.4 and 1.5 were tested with
16, 32, 80 and 300 ohm resistive loads.

Gain 1.5 showed compression at 16 ohms.

Gain 1.4 showed no clipping according to the
selected measurements across all four loads.

## DAC-002D - Harmonic Analysis

Fourier analysis was performed at 1 kHz,
using 20 harmonics and 10 periods.

Reported total THD:

- 16 ohms: 0.005345 percent
- 32 ohms: 0.000000 percent
- 80 ohms: 0.000000 percent
- 300 ohms: 0.000000 percent

Partial and total THD reports were inconsistent.

The numerical results should not be interpreted as
verified physical distortion specifications.
Additional convergence testing and hardware
measurements are required.

## Preliminary High Gain Performance

| Load (ohm) | Output (Vrms) | Peak current (mA) | AC power (mW) |
|------------|---------------|-------------------|---------------|
| 16         | 2.937276      | 259.686           | 539.224       |
| 32         | 2.937283      | 129.843           | 269.613       |
| 80         | 2.937287      | 51.937            | 107.846       |
| 300        | 2.937289      | 13.850            | 28.759        |

## Preliminary Design Decisions

- DAC reference: PCM5102A
- Headphone amplifier: AD8397
- Proposed low gain: 1.0 V/V
- Proposed high gain: 1.4 V/V
- High gain feedback network: 10k and 4k
- Nominal high gain output: approximately 2.937 Vrms
- PEQ and programmable DSP excluded from project scope

## Limitations

- The DAC is represented by an ideal signal source.
- Supply voltages are ideal.
- Loads are purely resistive.
- Stereo operation has not been evaluated.
- Power supply and thermal constraints remain unverified.
- Simulated THD is model and solver dependent.
- No physical prototype measurements are available.

## Conclusion

The preliminary gain configuration is suitable for
further system-level simulation.

USB audio interfacing, power supply design and
hardware integration remain future development stages.
