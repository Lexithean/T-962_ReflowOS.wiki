# Troubleshooting

Common issues encountered when upgrading and using the T-962 reflow oven.

---

## ⚠️ Hardware Compatibility

### T-962 V2.0 Board (2024+) — NOT COMPATIBLE

Some T-962 ovens manufactured from late 2024 onward ship with a **completely different motherboard** using an ATS/AMD MCU instead of the NXP LPC2134. This firmware is **not compatible** with V2.0 boards.

**How to identify your board:**
- Open the oven and check the main IC on the control board
- If it says **LPC2134** — you're good, this firmware works
- If you see a different chip (ATS, STM32, etc.) — this firmware will **not** work

**✅ Compatible board (LPC2134):**

![Compatible T-962 board with LPC2134 MCU](images/tempsensor-mod.jpg)

The LPC2134 is the large IC near the centre of the board. Look for "LPC2134" printed on the chip.

**❌ Incompatible V2.0 board (different MCU):**

![Incompatible V2.0 motherboard — different processor](https://github.com/user-attachments/assets/1d532c57-9ce8-48e8-9524-d9156d5d3d8a)

This V2.0 board has a completely different layout and processor. ([Source: issue #258](https://github.com/UnifiedEngineering/T-962-improvements/issues/258))

**❌ Incompatible STM32-based board (close-up):**

![Close-up of STM32F103R chip — NOT compatible](images/stm32-incompatible-board.png)

If you see the **ST logo** and **STM32F103R** marking on the main chip, your board is **not compatible**. This is a completely different MCU family (ARM Cortex-M3) from the LPC2134 (ARM7TDMI).

Another V2.0 variant:

![Another V2.0 board variant](https://github.com/user-attachments/assets/f434d823-8e77-494b-92ca-0fdea3a2b54f)

([Source: issue #255](https://github.com/UnifiedEngineering/T-962-improvements/issues/255))

### T-962A+ (STM32-based) — NOT COMPATIBLE

The T-962A+ uses an STM32F103RBT6 MCU and is a completely different platform. This firmware only targets the LPC2134.

### 3-Button T-962 Variants

Some ovens ship with only 3 front-panel buttons instead of 5. Compatibility with this firmware is **unconfirmed**. If you have a 3-button variant with an LPC2134 MCU, it may work but the button mapping could be wrong.

---

## Blank Screen After Flashing

Several users have reported a blank screen after flashing, especially on newer hardware revisions (2021+). Try the following:

1. **Check your serial output** — connect a terminal at 115200 baud. If you see boot messages, the firmware is running but the display may not be initialising. Repeated reboots and power cycles have resolved this for some users.
2. **Verify the ISP connections are disconnected** after flashing, then power-cycle
3. **Try older firmware versions** — if v1.0.0 doesn't work, try v0.5.2 or v0.5.1 to narrow down the issue
4. **Check for a pull-up on the reset line** — some boards benefit from a 10kΩ pull-up on `n_RESET`

See upstream issues [#218](https://github.com/UnifiedEngineering/T-962-improvements/issues/218), [#227](https://github.com/UnifiedEngineering/T-962-improvements/issues/227).

---

## Reflow Timer Doesn't Start

If the reflow profile timer stays at `000` and the profile never runs (but bake mode works fine):

- **Check the RTC VBAT pin:** On some boards, pin 49 (VBAT) of the LPC2134 may be unconnected. The RTC requires VBAT to be tied to a power source. Solder a thin wire from pin 49 to the 3.3V rail. See [#220](https://github.com/UnifiedEngineering/T-962-improvements/issues/220).
- **Check cold junction sensor:** If the DS18B20/DS18S20 is not detected, this can affect temperature readings enough to prevent the reflow profile from starting.

---

## Cold Junction Sensor Not Detected

If you see "COLD JUNCTION NOT PRESENT" after installing a temperature sensor:

### Compatible Sensors

| Sensor | Family Code | Notes |
|--------|------------|-------|
| **DS18B20** | 0x28 | ✅ **Recommended** — widely available, 12-bit resolution |
| **DS18S20** | 0x10 | ✅ Supported — now hard to source, being discontinued |
| **DS1822** | 0x22 | ✅ Supported — similar to DS18B20, slightly lower accuracy |

> ⚠️ **DS18S20+PAR does NOT work.** The parasitic-power variant requires a different signalling scheme. Use the standard (externally powered) version only. See [#231](https://github.com/UnifiedEngineering/T-962-improvements/issues/231).

For the **better thermocouple interface** (replacing the built-in thermocouples entirely), the firmware also supports the **MAX31850K** 1-wire thermocouple-to-digital converter. See [[Better thermocouple interface 2]] for details.

### Wiring Checklist
- **4.7kΩ pull-up resistor** between data line and 3.3V — required
- **VCC** connected to 3.3V (not 5V)
- **GND** connected to board ground
- **Data** connected to the 1-wire bus pin on the PCB

---

## FlashMagic "Failed to Autobaud"

If FlashMagic can't connect:

1. Try a **different baud rate** — 14400 often works when 57600 doesn't
2. Try a **modified ISP entry sequence**:
   - Power off the oven
   - Ground `n_ISP`
   - Ground `n_RESET`
   - Power on the oven
   - Release `n_RESET`
   - Release `n_ISP`
3. See the full [[Flashing the LPC21xx controller]] guide

---

## Heater and Fan Run Together

This is **normal behaviour**. The firmware's PID controller uses the fan for cooling during the profile. The fan also runs at low speed during heating to distribute air in the chamber. You can adjust the minimum fan speed in the Setup menu.

---

## Slow Heating / Can't Reach Target Temperature

If your oven heats slowly (< 1.5°C/sec) or can't reach 245°C:

- **Replace the masking tape** inside the oven with kapton tape — this is the single biggest improvement
- **Check your IR heating tubes** — ensure all are glowing red during operation
- **Reduce minimum fan speed** to 0–8 in the Setup menu
- **For T-962C**: Enable bang-bang heater mode in the Setup menu (see [[T-962C Guide]])
- **Consider the preheat feature**: Set a preheat temperature so the oven warms up before the profile timer starts
- **Consider carbon fiber IR tubes** as a replacement — they provide better wavelength characteristics for soldering. See [#263](https://github.com/UnifiedEngineering/T-962-improvements/issues/263).

---

## Flash Profile Storage (v2.1.0+)

### My flash profiles disappeared after I updated the firmware!

This is **expected behavior**. Unlike EEPROM settings (which are in a separate chip), Flash profiles are stored in the LPC2134's internal program memory. When you flash new firmware, the entire 128KB flash is erased, including your profiles.

**Solution:** Always run the `backup` serial command before updating. You can then paste the backup text back into the serial terminal after the update to restore your profiles.

### Serial command "save flash" returns an error

- Ensure you are using **Firmware v2.1.0 or later**.
- Ensure the **slot number** is between 0 and 29.
- Ensure the **profile data** is in the correct comma-separated format (48 temperatures).
- If the error persists, the flash sector (Sector 10) may be non-functional, or the firmware binary may have grown too large (check your build logs for linker errors).
