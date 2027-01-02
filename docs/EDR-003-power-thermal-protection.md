# EDR-003 - USB Power and Thermal Protection

## Verification scope

- Single-ended and balanced output modes
- Headphone resistive loads: 16, 32, 80 and 300 ohms
- Low gain: 1.0
- High gain: 1.4
- Baseline current: 200 and 350mA
- Conversion efficiency: 75% and 85%
- USB voltage: 4.5V and 5V

## Design guard bands

- USB steady-state current target: 440mA
- Junction temperature target: 85C
- Ambient temperature: 40C
- Assumed thermal resistance: 100C/W
- Assumed peak amplifier current limit: 150mA
- Additional digital attenuation guard band: 1dB

## Verification results

- Operating conditions evaluated: 128
- Firmware protection profiles: 16
- Passing policy profiles: 16
- Policy violations: 0

## Default candidate policy

For an assumed minimum resistive load of 16 ohms:

- SE low gain: -13dB
- SE high gain: -16dB
- BAL low gain: -25dB
- BAL high gain: -28dB

## Proposed firmware behaviour

1. Keep the DAC muted during startup.
2. Wait for the configured USB power state.
3. Apply conservative output attenuation limits.
4. Mute before changing gain or output routing.
5. Monitor the USB power fault signal.
6. Enter a muted fault state on detected power failure.

## Limitations

The verified policy is based on analytical electrical
and thermal models, not hardware measurements.

The design does not currently measure headphone impedance
or actual amplifier junction temperature.

USB enumeration compliance, transient behaviour, reactive
loads and implementation timing remain unverified.

Runtime firmware protection has not yet been implemented.

## Disposition

Candidate static protection policy: PASS within model scope.

Hardware and firmware integration: OPEN.
