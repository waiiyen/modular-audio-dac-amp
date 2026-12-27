# USB-001 - Digital Audio Interface and I2S

## Objective

Investigate USB audio architecture and verify
digital audio transmission using I2S timing simulation.

## Component Research

- PCM2706C: basic USB audio interface candidate.
- CP2615: configurable USB-to-I2S bridge candidate.
- XMOS XU316: preliminary USB Audio Class 2.0 candidate.
- PCM5102A: selected DAC reference.

## Simulation Configuration

- Sample rate: 48000 Hz
- Sample width: 16 bits
- Slot width: 16 bits
- Channels: 2
- Logic voltage: 3.3 V
- Expected BCLK: 1536000 Hz
- Expected LRCLK: 48000 Hz

## Measurement Results

- BCLK period: 651.041667 ns
- LRCLK period: 20.833333 us
- BCLK frequency: 1535999.99994 Hz
- LRCLK frequency: 48000 Hz
- Left channel: 0101101000111100 (0x5A3C)
- Right channel: 1100000100100011 (0xC123)
- Data verification: PASS

## Design Decision

XMOS XU316 is the preliminary candidate for
high-resolution USB audio interfacing.

The final device configuration and pin assignments
remain to be evaluated.

## Limitations

This experiment validates ideal I2S signal timing
and data reconstruction.

USB enumeration, firmware, clock jitter, physical
signal integrity and real DAC communication have
not been validated.

## References

- https://github.com/xmos/sw_usb_audio
- https://github.com/xmos/lib_xua
- https://www.nxp.com/docs/en/user-manual/UM11732.pdf
- https://www.ti.com/lit/ds/symlink/pcm5102a.pdf

## Status

I2S timing and test data verification completed.
USB hardware and firmware integration remain pending.
