Welcome to the **T-962 ReflowOS** wiki!

This project is professionally maintained and funded by **[Schemara.com](https://schemara.com)** (the AI-powered PCB & Schematic tools software by **Lexithean**).

### ⚠️ Disclaimer
**Use at your own risk.** This project is provided without warranty of any kind. We take **no liability** for damage to equipment or property. Professional support is not offered, though we will do our best to help via GitHub Issues.

(Some discussions started in the Hackaday thread here: http://hackaday.com/2014/11/27/improving-the-t-962-reflow-oven/ )

### Getting Started
- [[Backing Up Stock Firmware]] — **do this before flashing**
- [[Flashing the LPC21xx controller]] — how to flash the firmware
- [[Prebuilt firmware]] — download prebuilt `.hex` files
- [[Calibration]] — TC calibration, auto-tune, and settings reference
- [[Serial Protocol]] — **developer reference**: all serial/binary commands, output formats, NV settings
- [[Changelog]] — full release history and credits

### Latest Release: v2.4.0 (Fault Detection & Flash Integrity, July 2026)
- **Thermocouple fault detection** — cuts heat and aborts on a dead heater or a low-reading (loose/broken) control thermocouple, closing the most dangerous failure mode; plus a thermocouple-disagreement cutoff.
- **Flash-profile checksums** — corrupt profile blocks are rejected on boot and writes are verified, so the oven never runs a garbage profile.
- **Run grading** — the completion screen grades the run against the profile (PROFILE MET / PEAK LOW / PEAK HIGH / RAMP FAST).
- **CI regression testing** — native unit tests and cppcheck run on every push and pull request.

### Previous Milestones
- **v2.3.0: Stability** — ~30 verified bug fixes across safety, control, flash storage, serial, and the UI, plus a complete documentation rewrite.
- **v2.2.1: Boot Fix** — Resolved DABT Data Abort boot crash, added I2C bus timeout.
- **v2.2.0: Analytics** — Post-reflow analytics, fan kickstart, enhanced audio feedback.
- **v2.1.1: Brand Launch** — Official project name change to **T-962 ReflowOS** by Schemara.com.
- **v2.0.0: Safety & UX** — Thermal runaway protection, heater failure detection, and F/C unit toggle.

> ⚠️ **Compatibility:** This firmware requires a T-962 with the **NXP LPC2134** MCU. Some 2024+ models ship with a different processor (V2.0 board) and are **not compatible**. Check your board before flashing — see [[Troubleshooting]] for details.

### T-962C Users
This fork adds support for the T-962C (largest oven). See the [[T-962C Guide]] for firmware settings and hardware fixes to address the T-962C's insufficient heating power.

Image of the modification of the internal controller board to be able to do cold-junction compensation (large image if downloaded):
![DS18B20 temperature sensor for cold-junction compensation in the T-962 reflow oven](wiki/images/tempsensor-mod.jpg)

The white ISP connector closest to the red LED is not the standard one as I wanted a sixth pin (to the far right) that is hooked up to 3.3V so I have a target voltage reference for my UART interface. Never a good thing to drive UARTs on SoCs if the SoC itself is not powered.

Screenshots from v0.2.1:

Main menu:
![Main menu](wiki/images/v0.2.1-mainmenu.jpg)

Setup menu:
![Setup menu UI](wiki/images/v0.2.1-setupmenu.jpg)

Bake/manual setpoint mode:
![Bake mode/manual UI](wiki/images/v0.2.1-bakemode.jpg)

Select profile UI:
![Select profile UI](wiki/images/v0.2.1-selectprofile.jpg)

Edit Custom profile mode:
![Edit Custom profile UI](wiki/images/v0.2.1-editprofile.jpg)

Reflow UI running low-temp lead-free profile:
![Reflow UI running low-temp lead-free profile](wiki/images/v0.2.1-low-temp-reflow.jpg)

Reflow UI running standard lead-free profile:
![Reflow UI running standard lead-free profile](wiki/images/v0.2.1-lf-reflow.jpg)
