# Calibration and safety considerations

Proposed engineering checks for an independently shareable low-voltage demonstrator:

- Compare ADC readings against a calibrated reference over the intended measurement range; assess offset, gain and nonlinearity.
- Characterize DAC output against a reference instrument before applying stimulus.
- Check current sensor offset, noise and repeatability.
- Verify fixture contact integrity and safe relay states.
- Confirm signal levels, protection and programming interface compatibility.
- Record calibration conditions and measurement uncertainty.

These are proposed checks, not completed validation results. Do not connect a hobby sensor module directly to mains on the assumption that its sensing IC guarantees system-level isolation. Any hazardous-voltage implementation requires qualified engineering review, appropriate rated components, enclosure, protection and isolation. The public documentation is not a construction guide.
