# Smart PCB Automated Test Equipment (ATE)

ESP32 and Python-based Automated Test Equipment for PCB validation, functional testing and firmware verification.

## Overview
An internship-inspired engineering project addressing manual PCB testing through programmable measurement, stimulus generation and automated reporting. This repository is a sanitized portfolio description, not a release of employer-owned implementation materials.

## Objectives
- Reduce repetitive manual measurements.
- Automate pass/fail decisions using configurable acceptance criteria.
- Validate functional behavior and firmware startup.
- Improve traceability and repeatability.

## Architecture
```mermaid
flowchart TD
 PC[Python test host] <--> MCU[ESP32 test controller]
 MCU --> ADC[Voltage measurement]
 MCU --> ST[Programmable stimulus and fault simulation]
 MCU --> CS[Load current sensing]
 ADC --- DUT[Device under test]
 ST --- DUT
 CS --- DUT
 PC <--> DUT
 PC --> LOG[Digital test report]
```
Conceptual architecture only; not a wiring diagram.

## Testing workflow
1. Voltage and line verification.
2. Functional behavior, fault response and threshold testing.
3. Firmware programming and serial verification.

## Technology
ESP32, ADC measurement, DAC stimulus, relay control, current sensing, Python and serial communication.

## Reported outcome
The author's internship project report describes a reduction from 5–10 minutes per board to under 60 seconds. Raw timing logs and independent validation are not included. This is a reported prototype outcome, not a production performance guarantee.

## Documentation
- [Hardware overview](hardware/README.md)
- [Architecture](docs/architecture.md)
- [Testing methodology](docs/testing-methodology.md)
- [Validation plan](docs/validation.md)
- [Development roadmap](docs/roadmap.md)
- [Confidentiality](docs/confidentiality.md)

## Status and reproduction
Prototype implementation is reported by the author. This public repository currently contains documentation only. Source code, schematics, calibration data and executable instructions are not released; the system cannot be reproduced from this repository alone.

## Author
Sakthivardhan S — Mechatronics Engineering student.

## License
No open-source license is granted at this stage. Employer-owned materials are excluded.
