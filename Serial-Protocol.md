# Serial Protocol Reference

Developer documentation for controlling the T-962 reflow oven via the serial (UART) interface. Settings: **115200 baud, 8N1**.

---

## Text Commands

Text commands are newline-terminated ASCII strings. The oven echoes responses to the same serial port. Send `help` or `?` for a built-in command list.

### General

| Command | Description | Example |
|---------|-------------|---------|
| `help` or `?` | Print command list | |
| `about` | Firmware version, part info, EEPROM dump, sensor values | |
| `values` | Dump all current temperature sensor readings | |
| `quiet` | Toggle standby-mode CSV logging on/off | |

### Reflow Control

| Command | Description | Example |
|---------|-------------|---------|
| `reflow` | Start reflow with currently selected profile | |
| `bake <temp>` | Start bake mode at `<temp>`°C (30–300) | `bake 150` |
| `bake <temp> <secs>` | Bake for `<secs>` seconds after reaching setpoint | `bake 200 3600` |
| `stop` | Abort current reflow or bake, return to standby | |

### Profile Management

| Command | Description | Notes |
|---------|-------------|-------|
| `list profiles` | List all profiles with index numbers | 8 profiles (0–7) |
| `select profile <id>` | Select profile by index | `select profile 0` |
| `dump profile <id>` | Dump raw temperature data (formatted table) | |
| `export profile <id>` | Output in import-compatible format | Copy-paste round-trip |
| `import profile N t,t,...` | Import comma-separated temps into CUSTOM#N | N = 1 or 2, max 48 values |
| `name profile N <name>` | Rename CUSTOM#N (max 18 chars, RAM only) | `name profile 1 Lead-Free 245` |
| `backup` | Dump all profiles (EEPROM + flash) as restorable text | Paste output back after reflash |

#### Flash Profile Storage (v2.3.0+)

Up to 32 additional profiles stored in MCU flash (sector 10). Persist across power cycles but are **erased on firmware update**.

| Command | Description | Notes |
|---------|-------------|-------|
| `save flash N t,t,...,Name` | Save profile to flash slot N (0–31) | Name is after last comma |
| `delete flash N` | Delete profile from flash slot N | |
| `list flash` | List all valid flash profiles | Shows slot numbers and names |

#### Profile Format

Each profile has **48 temperature points** at **10-second intervals** (0–470s total).

**Text import example (SAC305-like):**
```
import profile 1 50,65,80,90,92,94,96,97,98,99,100,100,105,115,125,135,140,145,150,155,160,165,170,175,180,195,210,235,245,225,205,185,165,155,145,140,135,130,125,120,115,110,105,100,0,0,0,0
```

**Round-trip workflow:**
1. `export profile 5` → outputs `import profile 1 50,65,...`
2. Copy output, edit temperatures
3. Paste modified `import profile 1 ...` back

Values beyond 48 are ignored. Missing values are zero-filled.

### Settings

| Command | Description | Example |
|---------|-------------|---------|
| `list settings` | List all settings with their IDs and current values | |
| `setting <id> <value>` | Set setting by numeric ID | `setting 0 10` |
| `set OpMode <0-2>` | 0=AMBIENT, 1=MAXTEMPOVERRIDE, 2=SPLIT | `set OpMode 1` |
| `set OpThresh <0-255>` | Mode threshold in °C | `set OpThresh 10` |
| `get OpMode` | Print current operational mode | |
| `get OpThresh` | Print current mode threshold | |
| `factory reset` | Clear all settings to defaults and rewrite EEPROM | **Recommended** after upgrading from stock or pre-v2.0 firmware |

### Calibration

| Command | Description | Requirements |
|---------|-------------|-------------|
| `tccal` | Auto-calibrate TC offsets using cold junction sensor | Oven must be cold (<40°C), CJ sensor required |
| `bbtune` | Bang-bang auto-tune (3 heat/cool cycles) | Bang-bang mode must be enabled |
| `pidtune` | PID auto-tune (Ziegler-Nichols relay, 3 cycles) | PID mode (bang-bang OFF) |

### Output Control

| Command | Description |
|---------|-------------|
| `json` | Toggle JSON output mode (replaces CSV) |

---

## Serial Output Formats

### CSV Output (Default)

During reflow/bake, the oven outputs one line per sample (~4Hz):

```
# Time,  Temp0, Temp1, Temp2, Temp3,  Set,Actual, Heat, Fan,  ColdJ, Mode
   0.5,  25.4,  26.1,   0.0,   0.0,  150, 25.7,    0, 0.0,  24.8, REFLOW
```

| Field | Type | Unit | Description |
|-------|------|------|-------------|
| Time | float | seconds | Elapsed time |
| Temp0–3 | float | °C | Individual TC readings (0.0 if not present) |
| Set | int | °C | Current setpoint |
| Actual | float | °C | Average temperature (control input) |
| Heat | int | 0–255 | Heater PWM duty (255 = 100%) |
| Fan | float | % | Fan speed percentage |
| ColdJ | float | °C | Cold junction temperature |
| Mode | string | — | STANDBY, PREHEAT, REFLOW, BAKE, BBTUNE, PIDTUNE |

### JSON Output (Toggle with `json` command)

```json
{"t":0.5,"tc0":25.4,"tc1":26.1,"tc2":0.0,"tc3":0.0,"set":150,"act":25.7,"heat":0,"fan":0,"cj":24.8,"mode":"REFLOW"}
```

One JSON object per line, same fields as CSV. Ideal for PC graphing tools, data loggers, and automation scripts.

### Diagnostic Messages

Serial-only notifications (not shown on LCD):

| Prefix | Meaning |
|--------|---------|
| `[INFO] Starting at X.XC (cold/warm start)` | Logged when entering reflow/bake mode. "Cold" = below 40°C |
| `[WARNING] HEATER FAILURE?` | Temperature hasn't risen 5°C in 30s of continuous full heat |

---

## Binary Protocol

For programmatic profile upload without text parsing. Used by automation tools.

### Frame Format

```
[SYNC1] [SYNC2] [SIZE] [CMD] [DATA...] [CHECKSUM]
```

| Byte | Value | Description |
|------|-------|-------------|
| SYNC1 | `0x55` | Sync byte 1 |
| SYNC2 | `0xAA` | Sync byte 2 |
| SIZE | `uint8` | Number of data bytes + 1 (includes CMD byte) |
| CMD | `uint8` | Command ID (see below) |
| DATA | `uint8[]` | Command-specific payload |
| CHECKSUM | `uint8` | XOR of all bytes from SIZE through last DATA byte |

### Response

On successful reception: **`0x85`** (ACK)

### Commands

#### `0xEE` — SetEEProfile

Upload a complete temperature profile to CUSTOM#1 or #2.

**Payload (97 bytes):**

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0 | 1 | `uint8` | Profile number (1 or 2) |
| 1–96 | 96 | `uint16[48]` | Temperature values, little-endian, 48 × 2 bytes |

**Total frame:** 4 (overhead) + 97 (data) + 1 (checksum) = **102 bytes**

**Example (Python):**
```python
import serial, struct

def upload_profile(port, profile_num, temps):
    """Upload a temperature profile via binary protocol.
    
    Args:
        port: Serial port path (e.g. '/dev/ttyUSB0')
        profile_num: 1 or 2 (CUSTOM slot)
        temps: List of up to 48 temperature values (int, °C)
    """
    # Pad to 48 values
    temps = (temps + [0] * 48)[:48]
    
    # Build payload: profile_num + 48 uint16_le values
    payload = struct.pack('<B', profile_num)
    for t in temps:
        payload += struct.pack('<H', t)
    
    # Frame: SYNC1 + SYNC2 + SIZE + CMD + DATA + CHECKSUM
    cmd = 0xEE
    size = len(payload) + 1  # +1 for CMD byte
    
    frame = bytes([0x55, 0xAA, size, cmd]) + payload
    
    # Checksum: XOR from SIZE through end of DATA
    checksum = 0
    for b in frame[2:]:
        checksum ^= b
    frame += bytes([checksum])
    
    ser = serial.Serial(port, 115200, timeout=2)
    ser.write(frame)
    
    # Wait for ACK (0x85)
    ack = ser.read(1)
    if ack == b'\x85':
        print(f"Profile {profile_num} uploaded successfully")
    else:
        print(f"Upload failed: {ack.hex() if ack else 'timeout'}")
    ser.close()

# Example: upload a SAC305-like profile to CUSTOM#1
upload_profile('/dev/ttyUSB0', 1, [
    50, 65, 80, 90, 92, 94, 96, 97, 98, 99, 100, 100,
    105, 115, 125, 135, 140, 145, 150, 155, 160, 165, 170, 175, 180,
    195, 210, 235, 245, 225, 205, 185, 165, 155, 145, 140, 135, 130,
    125, 120, 115, 110, 105, 100, 0, 0, 0, 0
])
```

---



## NV Settings Reference

Settings are stored in EEPROM and persist across power cycles. Access via `list settings` and `setting <id> <value>`.

| ID | Name | Range | Default | Description |
|----|------|-------|---------|-------------|
| 0 | Reflow beep length | 0–254 | — | Done-beep duration |
| 1 | Reflow profile | 0–7 | 0 | Active profile index |
| 2 | Left TC gain | 0–254 | 100 | Left TC gain × 100 (100 = 1.00×) |
| 3 | Left TC offset | 0–254 | 100 | Left TC ambient offset (val-127)×0.5°C |
| 4 | Right TC gain | 0–254 | 100 | Right TC gain × 100 |
| 5 | Right TC offset | 0–254 | 100 | Right TC ambient offset (val-127)×0.5°C |
| 6 | Min fan speed | 0–254 | — | Minimum fan PWM |
| 7–8 | Bake setpoint | H/L bytes | — | Bake temperature (high + low byte) |
| 9 | Preheat temp | 0–254 | 0 | Preheat target (value + 30°C, 0 = off) |
| 10 | Bang-bang mode | 0/1 | 0 | 0=PID, 1=bang-bang heater |
| 11 | BB heat offset | 0–254 | — | Bang-bang heat anticipation |
| 12 | BB cool offset | 0–254 | — | Bang-bang cool anticipation |
| 13 | PID Kp | 0–254 | 40 | Kp × 2 (40 = 20.0) |
| 14 | PID Ki | 0–254 | 8 | Ki × 500 (8 = 0.016) |
| 15 | PID Kd | 0–254 | 125 | Kd × 2 (125 = 62.5) |
| 16 | Screensaver | 0/1 | — | Screensaver enabled |
| 17 | Op mode | 0–2 | 0 | 0=AMBIENT, 1=MAXTEMPOVERRIDE, 2=SPLIT |
| 18 | Mode threshold | 0–255 | 5 | Mode switching threshold in °C |
| 19 | Runaway threshold | 0–50 | 30 | Max °C above setpoint (0 = disabled) |
| 20 | Buzzer alerts | 0/1 | 1 | Audible stage transition beeps |
| 21 | Max cool rate | 0–50 | 0 | Max cooling °C/10s (0 = unlimited) |
| 22 | Left TC hi-off | 0–254 | (=ID3) | High-temp offset at 200°C |
| 23 | Right TC hi-off | 0–254 | (=ID5) | High-temp offset at 200°C |
| 24 | Temp unit | 0/1 | 0 | 0=Celsius, 1=Fahrenheit (display only) |
| 25 | Fan kickstart | 0/1 | 0 | 100% PWM pulse for 250ms on fan start |

**Total: 26 NV items in 256 available bytes of EEPROM.**
