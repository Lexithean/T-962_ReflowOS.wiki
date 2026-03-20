# Backing Up Stock Firmware

> ⚠️ **Do this before flashing custom firmware.** The stock firmware is not publicly available and cannot be recovered if overwritten without a backup.

The LPC2134 microcontroller in the T-962 supports reading back the flash contents via ISP (In-System Programming). This lets you save the factory firmware so you can restore it later if needed.

## What You Need

- USB-to-serial adapter (3.3V TTL level, **not** RS-232)
- `lpc21isp` tool ([download](http://sourceforge.net/projects/lpc21isp/)) or Flash Magic ([download](http://www.flashmagictool.com))
- Serial wiring to the ISP header (see [[Flashing the LPC21xx controller]])

## Using lpc21isp (Linux / macOS / Windows-Cygwin)

### 1. Enter bootloader mode

Either use the hardware method (ground `n_ISP`, reset, release) or the F1 button method:

1. Turn oven off, wait a few seconds
2. Hold **F1** button down
3. Turn oven on
4. Display should be blank — you're in bootloader mode

### 2. Read the flash

```bash
lpc21isp -bin -read backup_stock_firmware.bin /dev/ttyUSB0 57600 11059
```

| Argument | Meaning |
|---|---|
| `-bin` | Output in raw binary format |
| `-read` | Read from device instead of writing |
| `backup_stock_firmware.bin` | Output filename (choose any name) |
| `/dev/ttyUSB0` | Your serial port (`COM3` on Windows, `/dev/tty.usbserial-*` on macOS) |
| `57600` | Baud rate (try `14400` if `57600` fails) |
| `11059` | XTAL frequency in kHz |

The LPC2134 has 128kB of flash, so the dump should be exactly **131,072 bytes**. Verify the file size after reading.

### 3. Verify the backup

```bash
ls -la backup_stock_firmware.bin
# Should show 131072 bytes

# Optionally create a checksum for future verification
sha256sum backup_stock_firmware.bin > backup_stock_firmware.sha256
```

### 4. Store safely

Keep `backup_stock_firmware.bin` somewhere you won't lose it. Consider:
- Saving to cloud storage
- Keeping a copy on a USB drive
- Noting which oven model/serial number it came from

## Using Flash Magic (Windows)

1. Enter bootloader mode (F1 method above)
2. Open Flash Magic and configure:
   - Device: **LPC2134**
   - COM port: your serial port
   - Baud rate: **57600** (or **14400** if 57600 fails)
   - Oscillator: **11.0592 MHz**
3. Go to **ISP → Read** (or use the "Read" option in the toolbar)
4. Select output file and format (Intel HEX or Binary)
5. Click Start — wait for the full 128kB to be read

## Restoring Stock Firmware

To flash the backup back onto the oven:

```bash
lpc21isp -hex backup_stock_firmware.bin /dev/ttyUSB0 57600 11059
```

Or use Flash Magic's normal flashing procedure with your backup file.

## Important Notes

- **Code Read Protection (CRP):** Some T-962 units may have CRP enabled on the factory firmware, which prevents reading the flash. If `lpc21isp` reports an error about read protection, the factory firmware cannot be backed up. You can still flash custom firmware — it will erase everything first — but you won't be able to restore the original.
- **The stock firmware is specific to your oven model** (T-962, T-962A, T-962C). Don't use a backup from a different model.
- **This custom firmware is a one-way improvement** for most users. The stock firmware has significant issues (no cold-junction compensation, poor PID tuning, masking tape smell). Most people never want to go back.
