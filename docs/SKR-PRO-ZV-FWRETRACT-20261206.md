# SKR Pro standard ZV + firmware retraction: latest bugfix integration

## Source and preservation

- Official upstream: https://github.com/MarlinFirmware/Marlin, `bugfix-2.1.x`.
- Pinned upstream commit: `72e45373b00b637cd8d3b0357cbc96add08bc2b1`.
- Prior published standard-ZV baseline: `e7cb1b4b519e871b5c088909bdd2eee4589801c4`.
- Current local user settings snapshot: `eec9b335fb` (first parent of this merge).
- New branch: `printer/skr-pro-zv-fwretract-bugfix-20261206`.
- Original folder: `C:/Users/AndrewMaynard/Downloads/Marlin-SKR-Pro-standard-ZV`.
- New independent worktree: `C:/Users/AndrewMaynard/Downloads/Marlin-SKR-Pro-ZV-FWRetraction-20261206`.

The source folder contained user edits beyond the published baseline. Both headers
were copied byte-exact into the new worktree and snapshotted there, without staging,
committing, replacing or modifying the original working folder. Their initial hashes:

- Configuration.h: `862cda1a4465d276c6335aa598871f5bf14599cbc4aa15511a3dc12daea18b13`
- Configuration_adv.h: `f9ee80f0aebc6a4251b8a4bf986fdd68d3650a4d904e47dfb20feb2a65b9cbda`

Preserved user changes include JD 0.032; standard X/Y ZV 60/47 Hz, damping 0.10;
SHAPING_MIN_FREQ 10 Hz; S-curve acceleration enabled; probe X offset 23; reduced
probe clearances; runout enabled by default; XY sensorless backoff 10; X stall
sensitivity 85. These are inspected user source settings, not newly calibrated or
physically validated by this update. FT remains disabled. Bilinear leveling,
hardware, thermal values, steps, MMU3 protocol/geometry and optional EEPROM setup
remain preserved.

## Firmware retraction

- Enable FWRETRACT: G10/G11 and M207/M208 supported.
- Disable FWRETRACT_AUTORETRACT at compile time. M209 is deliberately absent;
  explicit MMU G1 E loading, cooling and unloading moves are not auto-converted.
- Starting normal retract length: 1.2 mm, retract and recover speed 45 mm/s.
- Starting swap retract length: 4 mm, swap recover speed 45 mm/s.
- Extra recovery and Z hop: zero.

These starting values match the last supplied 53m-v5 slicer export's retractions;
they are not a newly measured retraction calibration. Previously the source block
was inactive, containing dormant generic defaults (3 mm / 13 mm / 8 mm/s recover).
Those dormant values are not represented as the user's actual prior retractions.

Enabling support does not change existing G-code. To use firmware retraction,
enable the slicer's firmware-retraction option, reslice, and audit G10/G11 usage.
Keep tip formation and MMU loading geometry unchanged. To revert to explicit
slicer retraction, disable that slicer option and reslice; no reflash is required.
Do not send M209 S1: this build intentionally has no automatic-detection feature.

## Upstream changes and EEPROM

The upstream merge applied without conflicts. Configuration schema versions are
updated by upstream to 02010301. The new laser-cooler settings are inactive for
this printer, not a hotend/bed calibration change. Upstream also includes an MMU
no-progress timeout/retry/abort path and a cooldown timer fix; errors and recovery
need separately authorized hardware commissioning, not a claim of proven behavior.

**Known upstream MMU abort concern:** after 30 seconds without a progress-code
change, `mmu3.cpp:1035-1043` resets the MMU and returns true for Abort. Callers such
as `load_to_feeder()` treat that return as completion; `load_to_nozzle()` can still
reach its follow-up extrusion sequence. Do not assume this Abort cancels the print
or guarantees no further motion. This unmodified upstream behavior blocks calling
the recovery path safe/validated. Publish only as an explicitly warned prerelease;
retain the previous working firmware for rollback and do not recommend routine
flashing until this behavior is resolved or separately validated.

EEPROM_VERSION remains V91 versus the immediate source baseline, but EEPROM_INIT_NOW
and EEPROM_AUTO_INIT remain enabled. A new build can initialize saved calibration.
Before any separately authorized flash, capture M503 and M593 and restore desired
runtime settings explicitly after boot. Source current defaults and runtime values
may differ; the source Z default is not necessarily the current plate calibration.
Do not blindly M502/M500.

## Build and limitations

Environment: BTT_SKR_PRO. The isolated build reuses the pinned dependency cache at
`C:/Users/AndrewMaynard/Downloads/Marlin-SKR-Pro-upstream-merge/.pio/libdeps` via
PLATFORMIO_LIBDEPS_DIR; firmware inputs are not changed by that override.

Only build-verified artifacts may be published. A separate artifact manifest records
source SHA, actual build result, input hashes and binary checksums. Compilation,
preprocessor/symbol checks and source review do not prove physical operation.
No firmware flash, EEPROM write, heater command or printer motion was performed.
