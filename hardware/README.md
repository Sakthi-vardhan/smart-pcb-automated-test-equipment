# Hardware overview

Generalized hardware architecture for an ESP32-based automated test station. The component examples are illustrative and do not constitute a released production BOM or verified wiring design.

| Component example | Role |
|---|---|
| ESP32 | Test control and acquisition |
| Voltage dividers | Analog signal scaling |
| ACS712 | Current sensing |
| MCP4725 | Programmable analog stimulus |
| Relay module | Reversible fault simulation |
| CP2102 | Serial interface; programming compatibility depends on target |
| Pogo pins | Repeatable fixture contacts |
| LEDs and buzzer | Operator feedback |

See [block diagram](block-diagram.md) and [calibration and safety](calibration-and-safety.md). Exact ratings, quantities, pinouts and employer-specific details are excluded.
