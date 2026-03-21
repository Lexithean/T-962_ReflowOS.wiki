# T-962C Guide

The T-962C is the largest model in the T-962 series. It uses the same controller board and firmware as the T-962/T-962A, but has a much larger cavity with 6 IR heater elements. Unfortunately, the thermal power density (W/cm²) is significantly lower than the smaller ovens, making it unable to follow standard reflow profiles with the default firmware settings.

This page documents firmware and hardware fixes specific to the T-962C.

## Firmware Settings

The following settings are available in the Settings menu. All settings are stored in non-volatile EEPROM and persist across power cycles.

### Bang-bang heat (0/1, default: 0)

Set to `1` to enable bang-bang heater control. This drives the IR heaters at **100% or 0%** instead of using PID-based PWM.

**Why this helps:** IR quartz heaters are highly non-linear — their radiant output drops dramatically at partial PWM duty cycles. Running at 100% produces far more effective heating power than proportional PWM control. The oven's thermal mass smooths the on/off cycling, resulting in profile tracking that is significantly better than PID on the T-962C.

This setting is **not needed** for the smaller T-962 or T-962A, which have sufficient power density for PID control to work.

### Preheat temp (30-80°C, default: 50°C)

The oven heats to this temperature **before the reflow profile clock starts**. The serial log shows `PREHEAT` mode until the target is reached, then transitions to `REFLOW`.

**Why this helps:** The T-962C's large thermal mass means starting from ambient temperature wastes profile time just warming the metalwork. Pre-heating eliminates this dead time and ensures the oven can begin tracking the profile immediately.

### SPLIT Operational Mode (via serial interface)

The SPLIT mode is extremely useful for the T-962C. It uses the **ambient TC average** for control until a configurable threshold temperature (e.g. 65°C), then **switches to PCB-surface thermocouple control** using the extra TC channels (TC3/TC4).

To enable via serial console:
```
mode split
threshold 65
```

**Why this helps:** The ambient TCs inside the oven respond slowly to heater changes due to the large cavity. By switching to a TC placed directly on the PCB surface once temperatures are high enough, the controller tracks the actual board temperature — resulting in dramatically better profile accuracy. Community tests show the PCB surface follows the profile very closely with only the expected thermal lag.

Three modes are available:
- **AMBIENT** (default) — standard control from the average of the left/right TCs
- **MAXTEMPOVERRIDE** — if any TC reads more than the threshold above the average, it overrides as the control input (good for sensitive components)
- **SPLIT** — ambient control below threshold, then PCB-surface TC control above it

### TC Calibration

- **TC offset**: adjustable in **0.10°C steps** (finer than the upstream 0.25°C steps), range ±12.7°C
- **TC gain**: adjustable 0.10–1.90×
- Calibration settings now apply to both the built-in ADC and **external MAX31855 thermocouple boards**

**Auto-calibration (v1.1.0+):** Navigate to a TC offset row in Settings and press **S** to launch TC offset auto-calibration. The cold junction sensor is used as the reference to automatically zero both TCs. The oven must be cold (below 40°C). Also available via serial: `tccal`.

**Two-point calibration (v2.0.0+):** For better high-temp accuracy, set `L TC hi-off` / `R TC hi-off` to correct offset at 200°C. The firmware interpolates between ambient and high-temp offsets automatically. See [Calibration](calibration) wiki for procedure.

### Flash Profile Storage (v2.1.0+)

The T-962C often requires many different profiles for various board sizes and thermal masses. v2.1.0+ adds support for up to **30 additional "Flash" profiles** stored in the microcontroller's internal memory (Sector 19, 8KB).

> [!WARNING]
> **Flash profiles are erased when you update the firmware.** Always use the `backup` serial command to dump your library before flashing a new version. See the [[Serial Protocol]] wiki for the restoration workflow.

### Auto-Tune (v1.1.0+)

Two auto-tune modes are available to automatically calibrate temperature control. Insert a PCB for best results.

| Mode | When to Use | Serial Command | How to Access in Settings |
|------|------------|----------------|---------------------------|
| **BB Auto-Tune** | Bang-bang mode ON | `bbtune` | Press S on BB offset rows |
| **PID Auto-Tune** | Bang-bang mode OFF | `pidtune` | Press S on PID Kp/Ki/Kd rows |

**BB Auto-Tune** runs 3 heat/cool cycles, measures overshoot/undershoot, and stores anticipatory offsets. **PID Auto-Tune** uses the Ziegler-Nichols relay method to calculate optimal Kp/Ki/Kd gains over 3 oscillation cycles. Both show a live temperature graph during operation.

After tuning, values are stored in non-volatile memory and used automatically on every boot. See the [Calibration](calibration) wiki page for details.

### Safety & Control (v2.0.0+)

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **Runaway thresh** | 0–50°C | OFF (0) | Aborts reflow if temp exceeds setpoint by this amount. Shows alarm screen |
| **Buzzer alerts** | ON/OFF | OFF | Beeps at ramp start, peak, and cooldown transitions |
| **Max cool rate** | 0–5.0°C/s | Unlimited (0) | Limits fan to prevent thermal shock during cooldown |

These features are disabled by default. **Thermal runaway protection** is strongly recommended for unattended operation — set to 20–30°C for typical use.

### Screensaver (0-60 mins, default: 0 = off)

Configurable screensaver activates after the set number of minutes of inactivity on the main menu. Press any key to wake.

## Hardware Fixes

These physical modifications significantly improve T-962C performance. Listed in order of effort vs. impact.

### 1. Op-Amp Replacement (~£1-4)

The factory thermocouple amplifier uses a **TLC27L2C** op-amp with a 12mV input offset voltage. K-type thermocouples produce ~41µV per °C, so a 12mV offset introduces significant temperature reading errors and left/right channel discrepancy.

**Fix:** Replace the TLC27L2C (SOIC-8 package, near the TC inputs on the main PCB) with:

| Part | Offset Voltage | Cost |
|------|---------------|------|
| TLC27L7C | 500µV | ~£1 |
| OPA2333 | 10µV (zero-drift) | ~£4 |

Both are the same SOIC-8 pinout — direct drop-in replacement. No firmware changes needed.

### 2. Thermocouple Wire Matching (~£5)

The factory ships the T-962C with **unequal-length** TC wires for the left and right sensors. Because TC voltage is generated along the _entire_ wire length, this causes different readings at the same temperature.

**Fix:**
- Replace both TC wires with new wires of **equal length**
- Use proper K-type thermocouple wire
- **Do NOT cut** existing wire to shorten — this creates additional junctions
- Keep the sensing tip in a **"V" shape** — do **not** twist the wires together (twisted tips read ~10°C lower)

### 3. Tray Insulation with Sheet Mica

The bare metal tray absorbs IR radiation and acts as a heat sink.

**Fix:**
- Line the tray bottom with **sheet mica** (transparent to IR, thermally insulating)
- Support PCBs **above the mica** on thin wires strung across the tray (like a wire rack)
- This allows PCBs to absorb IR directly instead of via conducted heat from the tray

### 4. Power Cord Upgrade

The factory power cord may be **14 AWG (1.6mm²)**, which is marginal at peak current.

**Fix:** Replace with **12 AWG (2.5mm²)** or thicker power cord. At high currents, even a small voltage drop in the cord reduces heater power (P = V²/R).

### 5. Disable Buzzer

- **Option A:** Desolder one transistor on the buzzer driver ([video guide](https://www.youtube.com/watch?v=EgQAnwqE44g&t=348s))
- **Option B:** Cover the buzzer output hole with several layers of Kapton tape

## Advanced: Heater Rewiring for More Power

The factory wires the 6 heater elements as **3 parallel groups of 2 in series** for 230V operation. Each element sees ~120V (half of mains). This is the correct dual-voltage wiring but limits total power.


### Delta Rewiring (3-Phase Supply Only)

If you have access to 3-phase 400V supply (common in Scandinavian homes, available by DNO request in the UK):

Rewire the series pairs in a **delta (Δ) configuration** across 3-phase. Each element sees ~210V, giving ~8300W total — proven by community member @KLEYNOD.

> ⚠️ **Warning:** Heater rewiring involves mains voltage. Only attempt if you are qualified to work with high-voltage electrical systems.

## References

- [Issue #106: T-962C heat profile issue](https://github.com/UnifiedEngineering/T-962-improvements/issues/106)
- [Issue #267: T962C issue](https://github.com/UnifiedEngineering/T-962-improvements/issues/267)
