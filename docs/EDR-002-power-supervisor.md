# EDR-002 - Power Supervisor Revision

## Motivation

System verification identified insufficient brownout detection
and narrow supervisor threshold margins.

## Design revision

- Replaced the TPS3808 supervisor arrangement with LTC2962IUD.
- Implemented monitoring of 1.8 V, 3.3 V, 0.9 V and USB input.
- Added precision adjustable voltage dividers.
- Added configurable reset timeout and local decoupling.
- Assigned QFN-16 footprint with 1.45 mm exposed pad.

## Verification results

- ERC: zero errors.
- Existing ERC warnings remain documented.
- Netlist: all 17 supervisor pins connected.
- Dual TPS3808 static screening: 0 of 8 candidates passed.
- LTC2962 static screening: positive margins for three digital rails.
- Behavioural regression: fault detection in 36 of 36 cases.
- Zero active exposure in 30 of 36 modelled cases.
- Maximum modelled active exposure: 83 us.

## Remaining engineering risks

Power-down sequencing remains OPEN.

Reset assertion does not eliminate invalid supply relationships.
Independent rail fault simulations do not reproduce the complete
regulator power-good cascade, actual supervisor propagation behaviour,
reset release timing or physical discharge characteristics.

Hardware measurements and PCB footprint pad mapping review
remain outstanding.

## Disposition

LTC2962 retained as the preferred supervisor design.

Schematic verification completed with documented limitations.
Production hardware readiness has not been established.
