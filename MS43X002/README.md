## Changelog
### Behavior Changes
- Expanded flex fuel functionality to include the following injection functions:
  - Acceleration Enrichment
  - Temperature Correction
  - Warm-up Correction
  - Wall Film Replenishment
- Corrected closed-loop boost controller operation.
- Reverted to PVS based full-load detection for AC, IVVT, and VIM.
- Removed CAT_VAR injection enleanment logic.
- Removed development hardware functionality to reduce execution time and free up memory.

### New Features
- Configurable base PWM frequency for the boost controller.
