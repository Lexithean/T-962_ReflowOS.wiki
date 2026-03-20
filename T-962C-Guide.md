# T-962C Guide

The T-962C is the largest model in the T-962 series. It uses the same controller board and firmware as the T-962/T-962A, but has a much larger cavity with 6 IR heater elements. Unfortunately, the thermal power density (W/cm²) is significantly lower than the smaller ovens, making it unable to follow standard reflow profiles with the default firmware settings.

This page documents firmware and hardware fixes specific to the T-962C.

## Firmware Settings

Two new settings are available in the Settings menu:

### Bang-bang heat (0/1, default: 0)

Set to `1` to enable bang-bang heater control. This drives the IR heaters at **100% or 0%** instead of using PID-based PWM.

**Why this helps:** IR quartz heaters are highly non-linear — their radiant output drops dramatically at partial PWM duty cycles. Running at 100% produces far more effective heating power than proportional PWM control. The oven's thermal mass smooths the on/off cycling, resulting in profile tracking that is significantly better than PID on the T-962C.

This setting is **not needed** for the smaller T-962 or T-962A, which have sufficient power density for PID control to work.

### Preheat temp (30-80°C, default: 50°C)

The oven heats to this temperature **before the reflow profile clock starts**. The serial log shows `PREHEAT` mode until the target is reached, then transitions to `REFLOW`.

**Why this helps:** The T-962C's large thermal mass means starting from ambient temperature wastes profile time just warming the metalwork. Pre-heating eliminates this dead time and ensures the oven can begin tracking the profile immediately.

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

### 2-Plug Rewiring (UK 240V Single Phase)

Using two separate 13A circuits (different ring mains/MCBs), you can rewire for ~2.2× power:

```
  Circuit 1 (SSR 1):                    Circuit 2 (SSR 2):
  ├── Element A at 240V (7.5A)           ├── Element D at 240V (7.5A)
  └── Elem B+C series  (3.75A)          └── Elem E+F series  (3.75A)
      Total: 11.25A ✅                       Total: 11.25A ✅
```

**Total: ~5450W** (vs factory ~2500W). Both SSR control inputs wire in parallel from the same GPIO pin.

**Requirements:**
- 1× additional SSR (25A or 40A, DC control / AC switching)
- Second power cable with UK plug (2.5mm² minimum)
- Two plugs must be on **different circuits** (different MCBs in consumer unit), or on the same ring main if total load stays under 32A

### Delta Rewiring (3-Phase Supply Only)

If you have access to 3-phase 400V supply (common in Scandinavian homes, available by DNO request in the UK):

Rewire the series pairs in a **delta (Δ) configuration** across 3-phase. Each element sees ~210V, giving ~8300W total — proven by community member @KLEYNOD.

> ⚠️ **Warning:** Heater rewiring involves mains voltage. Only attempt if you are qualified to work with high-voltage electrical systems.

## References

- [Issue #106: T-962C heat profile issue](https://github.com/UnifiedEngineering/T-962-improvements/issues/106)
- [Issue #267: T962C issue](https://github.com/UnifiedEngineering/T-962-improvements/issues/267)
