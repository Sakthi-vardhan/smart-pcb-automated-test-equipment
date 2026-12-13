# Testing methodology

## Stage 1 — Voltage and line verification
Acquire voltage readings using appropriately conditioned inputs. Compare calibrated readings with approved acceptance windows and record individual outcomes.

## Stage 2 — Functional behavior
Apply controlled fault conditions and verify the expected response. Restore normal operation, sweep a programmable stimulus and observe load transitions. Record switching thresholds and hysteresis where applicable.

## Stage 3 — Firmware verification
Use an authorized programming interface and approved firmware. Check programming status and verify expected startup behavior through serial communication. Serial output alone does not prove binary identity.

## Proposed execution rules
Perform fixture self-checks before energizing a device. Abort on unsafe conditions or communication failure. Record failures and restore a safe state. Exact sequences and acceptance limits are excluded.
