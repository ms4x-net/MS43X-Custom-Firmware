# MS43X002
Release date: **24th Dec 2026**

## Downloads
- [Siemens_MS43_MS43X002_M54B22.bin](https://github.com/ms4x-net/MS43X-Custom-Firmware/raw/refs/heads/main/MS43X002/firmware/Siemens_MS43_MS43X002_M54B22.bin)
- [Siemens_MS43_MS43X002_M54B25.bin](https://github.com/ms4x-net/MS43X-Custom-Firmware/raw/refs/heads/main/MS43X002/firmware/Siemens_MS43_MS43X002_M54B25.bin)
- [Siemens_MS43_MS43X002_M54B30.bin](https://github.com/ms4x-net/MS43X-Custom-Firmware/raw/refs/heads/main/MS43X002/firmware/Siemens_MS43_MS43X002_M54B30.bin)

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
