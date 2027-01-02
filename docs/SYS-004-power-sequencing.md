# SYS-004 - Power Sequencing Validation

## Environment
LTspice 26.2.1 for Windows

## Startup Sequencing

| PG threshold | 1.8V valid (ms) | 3.3V valid (ms) | 0.9V valid (ms) | Reset release (ms) |
|---|---:|---:|---:|---:|
| 92% | 5.450 | 10.099 | 15.000 | 35.042 |
| 95% | 5.450 | 10.249 | 15.299 | 35.342 |
| 98% | 5.450 | 10.399 | 15.599 | 35.642 |

Result: 3/3 PASS
Minimum reset margin: 20.0425 ms

## Power-down Safety

| 1.8V discharge constant | Unsafe duration | Result |
|---|---:|---|
| 0.5 ms | 204 us | FAIL |
| 2 ms | 46 us | FAIL |
| 10 ms | 0 us | PASS |

## Brownout Detection

| Fault rail | Reset asserted | Unsafe duration | Result |
|---|---|---:|---|
| 1.8V | No | 1.004 ms | FAIL |
| 3.3V | Yes | 0 | PASS |
| 0.9V | Yes | 0 | PASS |

## Open Engineering Findings
- Direct 1.8V supervision should be evaluated.
- Power-down rail discharge ordering requires verification.
- Supervisor operation during USB power removal requires verification.
- Reset alone cannot guarantee valid power rail relationships.

## Limitations
Behavioural models only.
Converter dynamics, component tolerances and hardware
fault responses have not been validated.

## Conclusion
Six of nine simulated test cases passed.
Startup sequencing meets the model assumptions.
Power-down and brownout risks remain open.
System validation is incomplete.
