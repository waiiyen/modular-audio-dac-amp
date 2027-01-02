# SYS-003 - USB Power Budget and Inrush Current

## Objective
Evaluate USB inrush current, load transients and relay switching
under a nominal 5 V / 500 mA power budget.

## Simulation Environment
- LTspice 26.2.1
- USB voltage: 5 V
- Load capacitance: 46.2 uF
- Current limits: 475, 525 and 582 mA
- Estimated normal system load: 443.58 mA
- Target load during muting: 350 mA

## Tests
- SYS-003.1: Capacitive inrush simulation
- SYS-003.2: Unoptimised relay switching
- SYS-003.3: Optimised relay switching

## Measured Simulation Results

| Current limit | Minimum Vout | Maximum relay current | Result |
|---:|---:|---:|---|
| 475 mA | 4.957064 V | 429.362595 mA | PASS |
| 525 mA | 4.957064 V | 429.362595 mA | PASS |
| 582 mA | 4.957064 V | 429.362595 mA | PASS |

## Design Decision
Mute audio and reduce system load before switching relays.
Allow relay settling before restoring audio output.
Retain the existing current-limit resistor provisionally.

## Limitations
The switch and system loads are simplified behavioural models.
The assumed muted load has not been physically verified.
USB enumeration, inrush compliance and hardware performance
remain unvalidated.

## Conclusion
The optimised relay switching strategy passes all three simulated
current-limit cases under the stated assumptions.
