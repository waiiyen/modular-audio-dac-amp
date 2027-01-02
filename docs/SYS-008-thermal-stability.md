# SYS-008 - Thermal and Stability Verification

## Objective

Evaluate thermal dissipation, temperature derating,
capacitive load stability and output isolation.

## SYS-008.1 - Thermal dissipation

Status: THERMAL RISK IDENTIFIED

Conditions:

- Supply rails: +/-5 V
- Ambient temperature: 40 C
- Quiescent current: 12 mA per amplifier
- Two amplifiers per IC package
- Thermal resistance: 47.2 and 100 C/W
- Class-B output-stage approximation

Results:

- Maximum SE package dissipation: 0.557 W
- Maximum BAL package dissipation: 1.506 W
- Maximum SE junction at 47.2 C/W: 66.27 C
- Maximum BAL junction at 47.2 C/W: 111.08 C
- Worst-case BAL junction at 100 C/W: 190.60 C

Peak dissipation occurs at 75 percent signal level,
high gain, balanced output and a 16-ohm load.

The unrestricted model excludes USB power and
amplifier output current limitations.

Three measurement windows ended slightly early.

## SYS-008.2 - Combined thermal and power derating

Status: MARGINAL PASS

- Maximum average USB current: 450.00463 mA
- Maximum junction temperature: 90.00065 C

Small numerical exceedances occur at the target
boundaries.

## SYS-008.2B - Thermal guard band

Status: PASS against original model limits

- Internal current target: 440 mA
- Internal temperature target: 85 C
- Maximum average USB current: 440.00384 mA
- Maximum junction temperature: 85.00045 C
- Passing configurations: 32/32

Original acceptance limits: 450 mA and 90 C.

## SYS-008.3 - Capacitive load stability

Status: FAIL against proposed stress-test criteria

- Configurations evaluated: 16
- Overshoot failures: 16/16
- Late oscillation failures: 3/16
- Maximum overshoot: 484.77 percent
- Maximum late output excursion: 1568.37 mVpp

This direct-input stress test excludes the
analogue input filter.

## SYS-008.4 - Output isolation optimisation

Status: PARTIAL PASS

Evaluated isolation resistors:

- 0.001 ohm
- 1 ohm
- 2.2 ohms
- 4.7 ohms

Load capacitance:

- 100 pF
- 1 nF
- 10 nF

A 1-ohm isolation resistor suppresses late oscillation
in all six corresponding low-gain test cases.

Direct-input overshoot remains above the proposed
limit in some cases.

Higher isolation resistance reduces load voltage
and increases output impedance.

## SYS-008.5 - Filtered input stability

Status: PASS with 1-ohm isolation resistor

24 configurations evaluated.

Without isolation resistance:

- Passing cases: 9/12
- Maximum overshoot: 490.676 percent
- Maximum late output excursion: 1563.779 mVpp

With 1-ohm isolation resistance:

- Passing cases: 12/12
- Maximum overshoot: approximately 0.02632 percent
- Maximum late output excursion: 0.028 mVpp

Proposed criteria:

- Overshoot <= 10 percent
- Late output excursion <= 1 mVpp

Both internal amplifier outputs were also monitored.

## Engineering decision

Candidate output isolation resistance:
1 ohm per amplifier output, outside the feedback loop.

Expected additional series output resistance:

- SE: 1 ohm
- BAL: 2 ohms

The existing schematic remains unchanged pending
the next engineering design revision.

## Model limitations

- AD8397 manufacturer macromodel revision 2012.
- Gmin stepping required for operating-point convergence.
- Analytical thermal model, not electrothermal simulation.
- Actual PCB thermal resistance is unverified.
- Capacitive loads are illustrative stress conditions.
- Phase margin and PCB parasitics remain unverified.
- Power and thermal derating firmware is not implemented.

## Overall status

Thermal and stability simulations completed.

Candidate mitigations identified.
Physical hardware validation remains outstanding.
