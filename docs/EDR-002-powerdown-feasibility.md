# EDR-002 - Power-down Feasibility

## PG cascade screening

- Total cases: 81
- Passed: 19
- Failed: 62
- Common shutdown maximum exposure: 235.75 us
- Complete 1.8V collapse maximum exposure: 465.75 us
- Partial brownout exposure: up to 29.54 ms within the observation window

## Early shutdown feasibility

- Total cases: 144
- Passed: 25
- Failed: 119

At an assumed 68uF core capacitance:

Candidate A:
- Trip threshold: 1.70V
- Combined delay: 2us
- Discharge resistance: 1 ohm
- Peak current: 0.945A
- Timing margin: 0.835us

Candidate B:
- Trip threshold: 1.70V
- Combined delay: 2us
- Discharge resistance: 0.47 ohm
- Peak current: 2.011A
- Timing margin: 4.442us

## Engineering disposition

Retain the LTC2962 supervisor architecture.

Active discharge is not implemented because the required
combined detection and regulator shutdown delays have not
been verified against physical component behaviour.

Input power hold-up and independent rail fault interlocking
remain potential mitigation approaches.

## Status

Power-down sequencing: OPEN - hardware design risk.

Results are behavioural and analytical feasibility estimates.
Physical validation and production readiness are not established.
