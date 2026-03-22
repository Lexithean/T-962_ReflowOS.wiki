> ⚠️ **Back up your stock firmware first!** See [[Backing Up Stock Firmware]] before flashing. The factory firmware is not publicly available and cannot be recovered without a backup.
> 
> ⚠️ **v2.1.0+ Users:** If you have any custom profiles stored in **Flash** (slots 0–29), they will be **ERASED** when you flash new firmware. Use the `backup` serial command first! See [[Serial Protocol]] for details.
>
> ⚠️ **Upgrading from stock or pre-v2.0 firmware:** The original factory firmware and older versions of the upstream UnifiedEngineering firmware use a different EEPROM layout. ReflowOS will **misinterpret** existing values as incorrect settings (wrong TC offsets, fan speeds, profile data, etc.). After flashing, connect via serial (115200 baud) and run `factory reset` to clear all settings to safe defaults. You will need to reconfigure your TC offsets and other settings afterwards.

## Download Firmware

The latest prebuilt `.hex` file: https://github.com/Lexithean/T-962_ReflowOS/releases

## What You Need

- **USB-to-serial adapter** at 3.3V TTL level (**not** RS-232 voltage levels). Common options:
  - FTDI FT232RL breakout (~£5)
  - CP2102 USB-TTL module (~£2)
  - Any 3.3V USB-serial adapter
- **3 wires** minimum: TXD, RXD, GND
- A computer running **Windows**, **macOS**, or **Linux**

## ISP Header Pinout

Looking at the board with the ISP text readable, left to right:

![ISP header](images/ispheader.jpg)

| Pin | Function | Notes |
|-----|----------|-------|
| 1 | `n_ISP` | Ground during reset to enter ISP mode (GPIO0.14) |
| 2 | `n_RESET` | Active low reset input |
| 3 | `TXD0` | UART0 output from MCU → host (3.3V LVTTL) |
| 4 | `RXD0` | UART0 input to MCU from host (3.3V LVTTL) |
| 5 | `GND` | Floating w.r.t. mains earth |

**Wiring** (this is the standard serial crossover — 1:1 does NOT work):
1. Adapter `TXD` → Oven `RXD`
2. Adapter `RXD` → Oven `TXD`
3. Adapter `GND` → Oven `GND`

## Enter Bootloader Mode

### Method 1: F1 Button (recommended, requires firmware ≥ v0.2.1)

1. Turn oven **off** and wait a few seconds
2. Hold **F1** button down
3. Turn oven **on**
4. Display should be blank — you're in bootloader mode
5. Release F1

This method keeps the fan and heater **off** during flashing. The original factory firmware does **not** support this — use Method 2 for first-time flashing.

### Method 2: ISP Pin (hardware method)

1. Jumper `n_ISP` to `GND`
2. Briefly ground `n_RESET` (or power-cycle the oven)
3. Release `n_ISP`

> **Note:** Both green LEDs may turn on or flicker during ISP mode — this is normal. It's caused by floating GPIO pins driving the heater/fan optocouplers. Once custom firmware is loaded, use Method 1 to avoid this.

## Flash the Firmware

### macOS

Install `lpc21isp` via Homebrew:

```bash
brew install lpc21isp
```

Flash the firmware:

```bash
lpc21isp -hex T-962-controller.hex /dev/tty.usbserial-* 57600 11059
```

Replace `/dev/tty.usbserial-*` with your actual serial port. Find it with:

```bash
ls /dev/tty.usbserial*
```

### Linux

Install `lpc21isp`:

```bash
# Debian/Ubuntu
sudo apt-get install lpc21isp

# Or build from source
git clone https://github.com/capiman/lpc21isp.git
cd lpc21isp && make && sudo cp lpc21isp /usr/local/bin/
```

Flash the firmware:

```bash
lpc21isp -hex T-962-controller.hex /dev/ttyUSB0 57600 11059
```

Find your serial port with:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

> **Permissions:** If you get a permission error, add yourself to the `dialout` group: `sudo usermod -aG dialout $USER` (then log out and back in).

### Windows

**Option A: lpc21isp** (command-line, same as Linux/macOS)

Download from http://sourceforge.net/projects/lpc21isp/ and compile with Visual Studio, or use a prebuilt binary.

```
lpc21isp.exe -hex T-962-controller.hex COM3 57600 11059
```

Replace `COM3` with your serial port (check Device Manager → Ports).

**Option B: Flash Magic** (GUI)

Download: http://www.flashmagictool.com

Settings:
- Device: **LPC2134**
- COM port: your serial port
- Baud rate: **57600** (try **14400** if 57600 fails)
- Oscillator: **11.0592 MHz**

![Flash Magic Utility screenshot](images/flashmagic.png)

**Option C: LPC2000 Flash Utility** (legacy GUI)

Download: http://www.lpctools.com/downloads/LPC2000%20Flash%20ISP%20Utility%20v2.2.3.zip

If you get an `mscomctl.ocx` error, install [Microsoft Visual Basic 6.0 Common Controls](https://www.microsoft.com/en-us/download/details.aspx?id=10019).

![LPC Flash Utility screenshot](images/lpcflash.png)

Settings:
- XTAL frequency: **11059** kHz
- Baud rate: **57600**

## After Flashing

1. Power-cycle the oven
2. The new firmware should boot with a version string on screen
3. Debug serial output is available at **115200 baud, 8N1** on the same serial port
4. **If upgrading from stock or pre-v2.0 firmware:** run `factory reset` via serial (115200 baud), or scroll to the last item in the **Setup** menu on the LCD and press **S**. Then reconfigure your TC offsets and other settings.

## Troubleshooting

### Connection parameters

| Parameter | Value |
|-----------|-------|
| XTAL frequency | 11.0592 MHz (enter as `11059` kHz or `11.0592` MHz depending on tool) |
| Baud rate | **57600** (try **14400** or **9600** if it fails) |
| Data format | 8N1 |

### Verify bootloader mode

The oven screen should be blank or garbage (not showing any menu). To test the connection manually:

1. Open a serial terminal (minicom, PuTTY, screen, etc.)
2. Send `?` (single character)
3. The MCU should respond with `Synchronized`
4. Reply with `Synchronized` to complete the handshake

**macOS/Linux terminal test:**
```bash
# Quick test with screen
screen /dev/ttyUSB0 57600

# Or with minicom
minicom -D /dev/ttyUSB0 -b 57600
```

### Common issues

- **No response:** Check wiring, verify TXD↔RXD crossover, confirm you're in bootloader mode
- **Garbage characters:** Wrong baud rate — try 14400 or 9600
- **Permission denied (Linux):** Run `sudo usermod -aG dialout $USER` and re-login
- **Can't find serial port (macOS):** Install the driver for your USB-serial chip (FTDI/CP210x/CH340)
- **3.3V reference needed:** Some USB-serial adapters need a voltage reference. Solder a wire to the resistor to the immediate right of the ISP header on the PCB for 3.3V

## FlashMagic Screenshots (updated version)

![FlashMagic1](https://user-images.githubusercontent.com/3272058/212522114-83901083-8802-489a-800f-5ede87a6cccc.JPG)

![FlashMagic2](https://user-images.githubusercontent.com/3272058/212522122-0de4b01f-a168-44b7-bbf4-ad52d635f573.JPG)

![FlashMagic3](https://user-images.githubusercontent.com/3272058/212522124-a46335a4-429c-45a5-a09e-5809a6a82aa2.JPG)

![FlashMagic4](https://user-images.githubusercontent.com/3272058/212522128-b56e5845-5173-4faa-9f56-3a1d127a702b.JPG)

![FlashMagic5](https://user-images.githubusercontent.com/3272058/212522145-eacc2851-7007-402a-8a6c-44f34c2c4c72.JPG)
