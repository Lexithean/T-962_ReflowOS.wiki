# Changelog

All releases of the T-962 improved firmware, from the original Unified Engineering project through to this fork.

> Firmware downloads: [Releases page](https://github.com/Lexithean/T-962-upgraded/releases)

---

## v2.1.0 — Dynamic Flash Profile Storage (March 2026)

Introduces large-scale profile storage using the microcontroller's internal flash memory, along with backup tools.

### New Features
- **Dynamic IAP Flash Profile Storage** — Store up to 30 additional reflow profiles in the LPC2134's internal flash memory (Sector 19, 8KB). These profiles scale dynamically with firmware size.
- **Profile Backup & Restore** — New serial commands to dump all stored profiles (EEPROM and Flash) as text, allowing them to be restored after a firmware update.
- **Linker-enforced Flash Reservation** — The firmware now reserves Sector 10 specifically for profiles; the build will fail if the firmware code grows too large, ensuring data safety.

### Serial Commands
- `save flash <N> <T1,T2,...>,<Name>` — Save current working profile to flash slot N (0-29).
- `delete flash <N>` — Erase the profile at flash slot N.
- `list flash` — List all valid profiles stored in flash memory.
- `backup` — Export every stored profile (both EEPROM and Flash) in a format that can be pasted back into the terminal to restore them.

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

The following releases were made by the original [Unified Engineering](https://github.com/UnifiedEngineering/T-962-improvements) project. Prebuilt `.hex` files for these versions are available on their [releases page](https://github.com/UnifiedEngineering/T-962-improvements/releases).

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
| [KLEYNOD](https://github.com/UnifiedEngineering/T-962-improvements/issues/267) | Bang-bang heating concept, delta rewiring research |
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
