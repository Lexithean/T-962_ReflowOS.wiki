# Calibration

The firmware includes both manual and automatic calibration options. Automatic calibration is recommended for most users.

## Auto-Calibration (Recommended)

Three auto-calibration features are available from the **Settings menu** (press S on the relevant rows) or via **serial commands**.

### TC Offset Auto-Calibration

Automatically zeros both thermocouples using the cold junction sensor (DS18B20) as a reference.

**Requirements:**
- Cold junction sensor must be installed
- Oven must be cold (below 40°C) and not recently used

**How to run:**
1. **Settings menu:** Navigate to the "Left TC offs." or "Right TC offs." row and press **S**
2. **Serial:** Send `tccal`

The screen shows live CJ reference and TC readings. Press **CAL** (F1) to calibrate. The firmware compares both TC readings to the cold junction reference and stores the offset corrections.

### Two-Point TC Calibration (Manual)

For better accuracy across the full temperature range, you can set a **high-temperature offset** in addition to the ambient offset. The firmware linearly interpolates between the two offsets based on current temperature.

**Settings:**
- `L TC hi-off` / `R TC hi-off` — High-temp offset at 200°C (±12.70°C range)

**How to calibrate:**
1. Run TC offset auto-calibration (or set `Left TC offs.` / `Right TC offs.` manually) at ambient temperature
2. Place a reference thermometer on the PCB
3. Run a reflow to ~200°C and note the difference between the reference and TC readings
4. Set `L TC hi-off` / `R TC hi-off` to correct the error at high temperature

The firmware interpolates: at 25°C the ambient offset is used, at 200°C the high-temp offset is used, and temperatures in between are linearly blended.

### Bang-Bang Auto-Tune

Automatically measures thermal overshoot and undershoot to calibrate anticipatory offsets for bang-bang heater mode.

**Requirements:**
- Bang-bang mode must be enabled
- Insert a PCB (or representative thermal mass) for best results

**How to run:**
1. **Settings menu:** Navigate to any bang-bang row (BB heat offset, BB cool offset) and press **S**
2. **Serial:** Send `bbtune`

The firmware runs 3 heat/cool cycles (heating to 200°C, cooling to 150°C), measuring peak overshoot and trough undershoot. A live temperature graph shows progress. Results are stored as offsets that cut the heater and fan early to reduce overshoot.

### PID Auto-Tune (Ziegler-Nichols)

Automatically calculates optimal PID gains (Kp, Ki, Kd) using the Ziegler-Nichols relay method.

**Requirements:**
- Bang-bang mode must be **OFF** (PID mode)
- Insert a PCB (or representative thermal mass) for best results

**How to run:**
1. **Settings menu:** Navigate to any PID row (PID Kp, PID Ki, PID Kd) and press **S**
2. **Serial:** Send `pidtune`

The firmware applies relay feedback (full heat on/off) around 200°C, measures 3 oscillation cycles (period and amplitude), then uses the Ziegler-Nichols formulas to compute optimal gains. A live temperature graph shows the oscillations. Results are stored and loaded on every boot.

---

## Post-Reflow Analytics (v2.2.0+)

At the end of every reflow cycle, the oven displays a summary of the measured performance on the LCD:

- **Peak Temperature**: The highest temperature reached (average of both TCs).
- **Time Above Liquidus (TAL)**: Total seconds spent above 217°C (standard lead-free liquidus).
- **Max Ramp Rate**: The steepest temperature rise measured over any 10-second window during the ramp phases.

This information is critical for verifying that your calibration and profiles are meeting the solder paste manufacturer's specifications.

---

## Manual Calibration

There are 4 manual calibration settings in the Settings menu:

* Left TC gain (0.10–1.90×)
* Left TC offset (±12.7°C in 0.10°C steps)
* Right TC gain (0.10–1.90×)
* Right TC offset (±12.7°C in 0.10°C steps)

The formula used in code:

    left  = (left  * leftgain)  + leftoffset
    right = (right * rightgain) + rightoffset
    act   = (left + right) / 2

For manual calibration, run a profile while dumping values via serial port and comparing with a known-good temperature sensor taped to the PCB.

Here's some code that does that with a Uni-T UT181A:

 https://gist.github.com/aep/03db148e01796316018ca241f6825d88

Remember to set gains to 1 and offsets to zero before calibrating, so you can match the curves in MATLAB/Octave using the above formula.

### Additional Manual Settings (v1.1.0+)

- **BB heat offset** (0–25°C): How early to cut heaters before reaching setpoint
- **BB cool offset** (0–25°C): How early to cut fan before reaching setpoint
- **PID Kp** (0–127.0 in 0.5 steps): Proportional gain
- **PID Ki** (0–0.508 in 0.002 steps): Integral gain
- **PID Kd** (0–127.0 in 0.5 steps): Derivative gain

Setting PID values to 0 restores the firmware defaults (Kp=20, Ki=0.016, Kd=62.5).

---

## Serial Commands Reference

| Command | Description |
|---------|-------------|
| `tccal` | Auto-calibrate TC offsets using cold junction sensor |
| `bbtune` | Run bang-bang auto-tune (3 heat/cool cycles) |
| `pidtune` | Run PID auto-tune (Ziegler-Nichols, 3 cycles) |
| `json` | Toggle JSON serial output (machine-readable) |
| `import profile N t1,t2,...` | Import text profile into CUSTOM#N (1 or 2) |
| `export profile N` | Export profile in import-compatible format |
| `name profile N <name>` | Rename CUSTOM#N profile (max 18 chars) |
| `dump profile N` | Dump profile N temperature data |
| `list profiles` | List available profiles |
| `list settings` | Show all current settings |
| `setting N value` | Set setting N to value |
