# Changelog

All releases of **T-962 ReflowOS**, from the original Unified Engineering project through to this fork.

> Firmware downloads: [Releases page](https://github.com/Lexithean/T-962_ReflowOS/releases)

---

## v2.4.0 — Fault Detection, Flash Integrity, Run Grading (July 2026)

A feature release adding safety, reliability, and quality improvements on top of
the v2.3.0 stability release. Every change was verified in a host simulator that
runs the real firmware, and CI now runs native unit tests and static analysis.

### Safety
- **Thermocouple fault detection and stuck-low/dead-heater cutoff.** The
  heater-failure detector now cuts heat and aborts instead of only warning. Full
  heat for 30 s with under 5 C rise means either a dead heater/SSR or a control
  thermocouple reading low while the oven is really hot; both are caught. This
  closes the most dangerous failure mode, where a low-reading sensor let the PID
  drive an invisible runaway. A working oven ramps far faster than 5 C / 30 s, so
  it never false-trips.
- **Thermocouple disagreement cutoff.** A left/right disagreement over 60 C during
  a run aborts rather than regulating against a bad average.
- All safety cutoffs abort through one path that kills the heater first, and the
  abort screen shows the reason (THERMAL RUNAWAY, HEATER/SENSOR, TC DISAGREE).

### Reliability
- **Flash-profile checksums with write-verify.** Each stored block carries a
  checksum, so a corrupt block (for example from a power cut mid-write) is ignored
  on the next boot and the oven never runs a garbage profile. Writes are read back
  and verified. Backward compatible with earlier profiles.

### Usability
- **Post-reflow run grading.** The completion screen adds a verdict graded against
  the profile's intended peak: PROFILE MET, PEAK LOW, PEAK HIGH, or RAMP FAST. It
  also no longer draws the summary over the profile graph.

### Developer
- **CI regression testing.** Native unit tests for the hardware-independent logic
  and a cppcheck static-analysis pass run on every push and pull request.

---

## v2.3.0 — Flash Profile Storage + Stability (re-released July 2026)

This release keeps the flash-profile storage introduced earlier in the v2.3.0
line and adds roughly 30 bug fixes across safety, control, storage, serial, and
the UI, each verified in a host simulator that runs the real firmware. It
supersedes the earlier, unstable v2.3.0 build. Run `backup` over serial before
updating, since flash profiles are erased by a reflash.

### Flash profile storage (from the original v2.3.0)
- Store up to 32 custom reflow profiles in flash sector 10 (0x18000). Profiles persist across power cycles but are erased on firmware update.
- Serial commands: `save flash N t1,t2,...,Name`, `delete flash N`, `list flash`.
- `backup` dumps both EEPROM and flash profiles as restorable serial text.

### Safety fixes
- Added an absolute over-temperature cutoff at 280°C that is always on and fires even if the setpoint is corrupt, independent of the configurable runaway threshold.
- Fixed false thermal-runaway aborts during preheat, on warm or back-to-back starts, and when the setpoint was stale.
- Clamp corrupt or uninitialised profile setpoints so a blank profile can no longer command a runaway temperature.
- The `enter isp` bootloader jump now keeps interrupts disabled, as NXP requires.

### Control and reflow fixes
- The reflow profile now starts at its first point instead of skipping the opening ramp after preheat.
- Bake timers up to 36 hours now expire reliably (a counter wrap previously stopped bakes over about 4.5 hours from ending).
- Bang-bang and PID auto-tune now time out and abort cleanly instead of deadlocking if a phase stalls.
- The one-argument `bake <temp>` command is now deterministic.

### Flash, serial, and UI fixes
- Flash-profile selection persists across a reboot; `save flash` keeps the profile name; `delete flash` reports success correctly; overwriting the selected slot runs the new curve; `backup` includes both CUSTOM profiles.
- Short commands such as `?` are handled, an overlong serial line no longer wedges the console, and a line-buffer overrun and a binary-command stack overflow are fixed.
- Fahrenheit mode is now consistent and safe across every screen (setpoints are always commanded in Celsius underneath); the About screen and main-menu text render cleanly; the default thermocouple offset is 0.00°C; the screensaver wakes on any key.

### Build and documentation
- Resolved a flash-size overflow so the firmware links with headroom to spare.
- Complete documentation rewrite: a screenshot-illustrated user guide plus profile, calibration, settings, serial, safety, building, and troubleshooting references.

### Technical Notes
- IAP routines require MAM disabled, IRQs disabled, and the top 256 bytes of RAM reserved (per NXP UM10120).
- IAP command/result arrays are placed in BSS (not stack) to avoid corruption from IAP's internal stack usage.
- Firmware is limited to 96KB (sectors 0-9) to protect sector 10 profile data.

---

## v2.2.1 — Boot Crash Fix & Stability (March 2026)

Critical bug fix release. Resolves the Data Abort boot loop that prevented the oven from starting.

### Bug Fixes
- **Fixed DABT boot crash** — `Sensor_ValidateNV()` loaded the `OP_MODE` setting from EEPROM without bounds checking. On a freshly cleared EEPROM (value 255), `Sensor_printOpMode()` indexed out of bounds on a 3-element array, causing a Data Abort exception on the ARM7TDMI. Now clamps `OP_MODE` to valid range 0–2, defaulting to `AMBIENT`.
- **I2C bus timeout** — `I2C_Xfer()` had a bare busy-wait with no timeout. If the I2C bus stalled (e.g. missing SC18IS602B chip), the CPU would hang. Added a ~50ms timeout that forces a STOP condition and returns an error.
- **`MODE_THRESH` default** — Uninitialized EEPROM value (255) for mode threshold now defaults to 5°C.

---

## v2.2.0 — Analytics & Reliability (March 2026)

Professional-grade feedback and hardware reliability improvements.

### New Features
- **Post-Reflow Analytics** — The reflow completion screen now displays a detailed performance summary including Peak Temperature, Time Above Liquidus (TAL > 217°C), and Max Ramp Rate.
- **Enhanced Audio Feedback** — Added distinct, multi-note buzzer melodies for cycle success and safety alarms. Respects the `Buzzer alerts` setting.
- **Fan Kickstart** — New setting to pulse the cooling fan at 100% for 250ms upon activation, preventing low-speed stalls.
- **Improved Safety UI** — Explicitly displays "SAFETY ABORT" (instead of "REFLOW COMPLETE") when a thermal runaway event occurs.

### Bug Fixes
- **State Reset Logic** — Fixed a bug where analytics data and "Done" status could persist between reflow cycles.
- **Code Stability** — Resolved several syntax and logic inconsistencies in the core reflow module.

---

## v2.1.1 — Brand Launch & Legal Disclaimer (March 2026)

Finalizes the project transition to **T-962 ReflowOS**, including **Schemara** branding and formal liability documentation.

### New Features
- **Project Rebranding** — Successfully transitioned from the legacy "T-962-improvements" name to **T-962 ReflowOS**.
- **High-Impact Splash Screen** — New 128x64 boot logo featuring a 42x42 Schemara icon and optimized dual-font typography (Tahoma/Verdana).
- **Liability Disclaimer** — Added a prominent legal disclaimer to the README and Wiki clarifying no liability for damages and no professional support.

---

## v2.1.0 — Profile Backup & Restore (March 2026)

Added serial commands for profile management.

> [!NOTE]
> The Dynamic IAP Flash Profile Storage feature originally released in v2.1.0 was **removed in v2.2.0** because the LPC2134 has only 11 flash sectors (0–10). The feature also consumed ~4KB of the 16KB RAM. Profile storage is limited to the 2 CUSTOM EEPROM slots.

### Features Retained
- **Profile Backup & Restore** — `backup` serial command exports EEPROM profiles as restorable text.
- **Text-based profile import/export** — `import profile`, `export profile` for CUSTOM#1 and #2.

---

## v2.0.0 — Safety, Serial & UX (March 2026)

Comprehensive update with safety features, serial tools, and improved diagnostics.

### New Features
- **Thermal runaway protection** — If oven temperature exceeds setpoint by more than the configured threshold, reflow is immediately aborted. Shows "RUNAWAY" error screen with 2kHz alarm. Configurable 0–50°C threshold (0 = disabled)
- **Heater failure detection** — Serial warning if temperature doesn't rise 5°C in 30s of full heat (broken SSR/element detection)
- **Time remaining** — Countdown timer (`-mm:ss`) displayed on the reflow graph view alongside elapsed time
- **Audible stage alerts** — Buzzer beeps at temperature ramp start (>100°C), reflow peak (setpoint starts dropping), and cooldown entry (<100°C). Toggle on/off in settings
- **Cooling rate control** — Limits fan speed during cooldown to prevent thermal shock on sensitive PCBs. Configurable max rate 0–5.0°C/s (0 = unlimited)
- **Two-point TC calibration** — Separate ambient (25°C) and high-temp (200°C) offset per TC with linear interpolation across temperature range. Settings: `L TC hi-off`, `R TC hi-off`
- **Serial JSON output** — `json` command toggles machine-readable JSON output: `{"t":s,"tc0":C,...,"mode":"..."}`
- **Text-based profile import** — `import profile N t1,t2,...` loads comma-separated temperatures into CUSTOM#1 or #2
- **Profile export** — `export profile N` outputs in import-compatible format for round-trip editing
- **Profile naming** — `name profile N <name>` renames CUSTOM profile slots (max 18 chars)
- **Cold start detection** — Logs starting temperature and cold/warm status when entering reflow or bake mode
- **°C/°F temperature toggle** — Display temperatures in Celsius or Fahrenheit via settings menu
- **Updated serial help** — `help` / `?` now lists all commands

### Settings
- `Runaway thresh` — 0–50°C (0 = OFF)
- `Buzzer alerts` — ON/OFF
- `Max cool rate` — 0–5.0°C/s (0 = unlimited)
- `L TC hi-off` / `R TC hi-off` — ±12.70°C high-temp offset
- `Temp unit` — DEG C / DEG F

### Serial Commands
- `json` — Toggle JSON output
- `import profile N t1,t2,...` — Text profile import
- `export profile N` — Export profile in import-compatible format
- `name profile N <name>` — Rename CUSTOM profile

### Technical
- 6 new NV items (25/25 fully used): safety, alerts, cool rate, 2 hi-temp TC offsets, temp unit
- All safety features enabled by default (runaway 30°C, buzzer ON)
- RAM: 26.7% | Flash: 68.6%

---

## v1.1.0 — Auto-Calibration Suite (March 2026)

Three new self-calibration features with live LCD temperature graphs.

### New Features
- **Bang-bang auto-tune** — 3-cycle heat/cool measurement automatically calibrates anticipatory heater/fan offsets, reducing overshoot and undershoot in bang-bang mode
- **PID auto-tune** — Ziegler-Nichols relay method measures oscillation period and amplitude over 3 cycles, computes and stores optimal Kp/Ki/Kd gains
- **TC offset auto-calibration** — Uses cold junction sensor as reference at ambient temperature to auto-zero both thermocouple offsets
- **Live temperature graphs** — Rolling 110-sample temperature trace with bordered graph area and dashed target lines during BB and PID tuning
- **Serial calibration commands** — `bbtune`, `pidtune`, `tccal` for headless auto-calibration via UART

### Improvements
- **Dual-offset bang-bang control** — Separate heat and cool offsets with dead zone for smoother temperature regulation
- **Stored PID tuning** — Auto-tuned or manually adjusted Kp/Ki/Kd values persist across power cycles
- **Setup menu entries** — BB heat/cool offsets (0–25°C) and PID Kp/Ki/Kd all adjustable in setup
- **PCB prompt** — Tune screens remind users to insert a PCB for realistic thermal mass calibration

### Technical
- 5 new NV items (19/25 used): `REFLOW_BB_HEAT_OFFSET`, `REFLOW_BB_COOL_OFFSET`, `PID_TUNE_KP`, `PID_TUNE_KI`, `PID_TUNE_KD`
- TC offset cal reuses existing NV items — no additional storage needed
- RAM: 26.2% | Flash: 65.3%

---

## v1.0.0 — Lexithean Fork (March 2026)

First release of the Lexithean fork. Merges 9 unmerged upstream PRs plus new T-962C-specific features.

### New Features
- **SPLIT operational mode** — switches from ambient to PCB-surface TC control at a configurable threshold (radensb)
- **MAXTEMPOVERRIDE mode** — highest TC reading overrides average when above threshold (radensb)
- **Bang-bang heater control** — ON/OFF heater drive for T-962C, toggleable in settings (ImNoahDev)
- **Preheat phase** — configurable preheat temperature before profile clock starts (ImNoahDev)
- **Binary serial command interface** — CRC-validated protocol for uploading custom profiles (radensb)
- **Screensaver** — configurable idle timeout with animated display (Smashcat)
- **PlatformIO support** — build with `pio run` alongside existing Makefile (maxgerhardt)
- **DS18S20 support** — handles the older 1-wire temp sensor variant (ardiehl)

### Improvements
- **Finer TC offset steps** — 0.10°C instead of 0.25°C (CoryCharlton)
- **Wider TC offset range** — ±12.7°C (mcapdeville)
- **MAX31855 calibration** — gain/offset settings now apply to external TC boards (georgeharker)
- **Improved About screen** with version info display (Smashcat)
- **Setup menu min/max labels** — human-readable limits at range boundaries (Smashcat)
- **Shorter TC offset labels** — prevents LCD buffer overflow (nica-f)

### Bug Fixes
- **LCD buffer overflow fix** — prevents crashes from long strings (mcapdeville)
- **URL typo fix** in firmware version output (cinderblock)

### Build & CI
- GitHub Actions CI/CD with automatic firmware builds and release artifact upload
- Node.js 24 compatible action versions

### Credits
ImNoahDev, KLEYNOD, Smashcat, radensb, ardiehl, maxgerhardt, mcapdeville, georgeharker, CoryCharlton, nica-f, cinderblock

---

## Upstream Releases (Unified Engineering)

The following releases were made by the original [Unified Engineering](https://github.com/UnifiedEngineering/T-962_ReflowOS) project. Prebuilt `.hex` files for these versions are available on their [releases page](https://github.com/UnifiedEngineering/T-962_ReflowOS/releases).

---

### v0.5.2 (February 2018)

- Allow external TC channels 2/3 to replace channels 0/1
- Fix bake mode only checking for presence of TC_EXTRA1
- Added DS18S20 cold junction support (nlewis)
- Updated schematic to v0.2 (bankrasrg)
- Fix GCC "asm" macros with gnu99 mode
- Travis CI updates

### v0.5.1 (February 2015)

- Fix setup menu value adjustment — increase/decrease raw values, not scaled ones (jieter)

### v0.5.0 (February 2015)

- Factor out IO functions into `io.c`/`io.h` (jieter)
- Serial command interface — `select profile`, `bake`, `reflow`, `stop`, `list`, `setting` commands (jieter)
- `serial-control.py` script for automated profile testing
- Linux build target for `lpc21isp` flash tool
- Coloured Make output

### v0.4.1 (January 2015)

- DS1822 cold-junction temperature sensor support
- Code style cleanup across multiple modules (jieter)
- Leave About screen with any key press
- Factor out `EEPROM_Dump()`

### v0.4.0 (January 2015)

- IRQ integration — interrupt-safe 1-wire and serial communication
- Exception trap UART output for debugging
- Use of baud rate divisors up to 16 bits
- Code style fixes (jieter)

### v0.3.1 (December 2014)

- Temperature-controlled system fan speed (requires hardware mod — see `systemfan.c`)

### v0.3.0 (December 2014)

- MAX31855 + SC18IS602B thermocouple interface support
- SPI TC initialisation and timing fixes
- F1 key bootloader jump (colinoflynn)

### v0.2.1 (December 2014)

- PID regulator tuning for better profile tracking

### v0.2.0 (December 2014)

- Setup/calibration menu with TC gain and offset adjustment
- Silence buzzer on main menu keypress

### v0.1.1 (December 2014)

- Version info on boot screen and UART output
- EEPROM data dump cleanup

### v0.1.0 (December 2014)

- Newlib-nano support for smaller binary sizes
- Configurable minimum fan speed
- Improved S-key debouncing on cold boot
- Travis CI integration (jieter)

### beta (November 2014)

- Initial release
- Custom EE profile editing
- Accelerated key repeat
- Cold-junction compensation via DS18B20
- 1-wire bus search and device enumeration

---

## Credits

This project would not exist without the contributions of many people:

| Contributor | Contributions |
|---|---|
| [Werner Johansson / Unified Engineering](https://github.com/UnifiedEngineering) | Original improved firmware, PID control, 1-wire support |
| [ImNoahDev](https://github.com/ImNoahDev) | T-962C bang-bang heater control, preheat phase, fork maintenance |
| [KLEYNOD](https://github.com/UnifiedEngineering/T-962_ReflowOS/issues/267) | Bang-bang heating concept, delta rewiring research |
| [Smashcat](https://github.com/Smashcat) | UI improvements, screensaver, About screen |
| [radensb](https://github.com/radensb) | SPLIT/MAXTEMPOVERRIDE modes, binary command interface |
| [jieter](https://github.com/jieter) | Serial interface, setup menu, code cleanup, CI |
| [colinoflynn](https://github.com/colinoflynn) | Bootloader jump, IRQ integration |
| [ardiehl](https://github.com/ardiehl) | DS18S20 sensor support |
| [maxgerhardt](https://github.com/maxgerhardt) | PlatformIO build support |
| [mcapdeville](https://github.com/mcapdeville) | LCD buffer overflow fix, wider TC offset range |
| [georgeharker](https://github.com/georgeharker) | MAX31855 calibration |
| [CoryCharlton](https://github.com/CoryCharlton) | Finer TC offset steps |
| [nica-f](https://github.com/nica-f) | LCD text printing fixes |
| [cinderblock](https://github.com/cinderblock) | URL typo fix |
| [bankrasrg](https://github.com/bankrasrg) | Revised schematic |
| [nlewis](https://github.com/nlewis) | DS18S20 cold junction fix |
| [Brett (C PID Library)](https://github.com/mblythe86/C-PID-Library) | PID controller library (GPLv3) |
