# Razer HID Protocol Specification
## Basilisk V3 Pro 35K & Mouse Dock Pro

This document specifies the HID feature-report protocol used by the Razer
Basilisk V3 Pro 35K and the Mouse Dock Pro, derived from the OpenRazer kernel
driver source.

---

## 1. USB Identifiers

| Device | VID | PID |
|---|---|---|
| Razer Basilisk V3 Pro 35K (wired) | 0x1532 | 0x00CC |
| Razer Basilisk V3 Pro 35K (wireless standalone receiver) | 0x1532 | 0x00CD |
| Razer Mouse Dock Pro | 0x1532 | 0x00A4 |

The Mouse Dock Pro (0x00A4) acts as a USB wireless receiver when the mouse is
docked. Commands are routed by the `transaction_id` byte: `0xFF` targets the
dock itself; `0x1F` passes through to the connected mouse.

---

## 2. HID Feature Report Transport

Razer devices use **HID feature reports** for all command/response traffic.
Each transfer is exactly **90 bytes**.

### Sending a command

```
ioctl(fd, HIDIOCSFEATURE(91), buf);   // buf[0] = 0x00 (HID report ID), buf[1..90] = razer_report
```

The HID feature-report number for Razer devices is **0** (no explicit report
ID). When using `hidraw`, prepend a `0x00` byte, making the total buffer
length 91 bytes. The kernel strips the report-ID byte before sending the USB
control transfer.

The underlying USB control transfer is:
```
bmRequestType = 0x21   (Class | Interface | Host-to-Device)
bRequest      = 0x09   (SET_REPORT)
wValue        = 0x0300 (Feature report, ID 0)
wIndex        = 0x00   (Interface 0)
wLength       = 90
```

### Receiving a response

After sending, wait (see timing below), then:
```
ioctl(fd, HIDIOCGFEATURE(91), buf);   // buf[0] = 0x00 (report ID), buf[1..90] = razer_report
```

The underlying USB control transfer is:
```
bmRequestType = 0xA1   (Class | Interface | Device-to-Host)
bRequest      = 0x01   (GET_REPORT)
wValue        = 0x0300 (Feature report, ID 0)
wIndex        = 0x00   (Interface 0)
wLength       = 90
```

### Timing (delay between SET and GET)

| Command target | Minimum wait | Maximum wait |
|---|---|---|
| Mouse Dock Pro dock commands (`transaction_id = 0xFF`) | 600 µs | 1000 µs |
| Mouse passthrough commands (`transaction_id = 0x1F`) | 31000 µs | 31100 µs |
| Basilisk V3 Pro 35K wired (`transaction_id = 0x1F`) | 31000 µs | 31100 µs |

---

## 3. Report Structure

```
Offset  Size  Field               Notes
------  ----  ------------------  -------------------------------------------
  0       1   status              0x00 = new command (host→device)
  1       1   transaction_id      Routes to dock (0xFF) or mouse (0x1F)
  2       2   remaining_packets   Big-endian; always 0x0000 for single-packet
  4       1   protocol_type       Always 0x00
  5       1   data_size           Payload byte count (max 80)
  6       1   command_class       Command category
  7       1   command_id          Bit 7 = direction (0=set/write, 1=get/read)
  8      80   arguments[80]       Command-specific payload
 88       1   crc                 XOR of bytes 2–87 inclusive
 89       1   reserved            Always 0x00
```

**Total: 90 bytes.**

### CRC calculation

```c
uint8_t crc = 0;
for (int i = 2; i < 88; i++)
    crc ^= buf[i];
buf[88] = crc;
```

### Response status values (byte 0 of response)

| Value | Meaning |
|---|---|
| 0x01 | Command busy |
| 0x02 | Command successful |
| 0x03 | Command failure |
| 0x04 | Command timeout / no response |
| 0x05 | Command not supported |

Validate the response by checking:
- `status == 0x02` (success)
- `command_class` matches the request
- `command_id` matches the request
- `remaining_packets` matches the request

---

## 4. Constants

### Storage modes (`arguments[0]` for most LED/config commands)

| Symbol | Value | Meaning |
|---|---|---|
| NOSTORE | 0x00 | Apply immediately, don't persist across power cycle |
| VARSTORE | 0x01 | Apply and persist across power cycle |

### LED zone IDs

| Symbol | Value | Zone |
|---|---|---|
| ZERO_LED | 0x00 | Main backlight / all zones |
| SCROLL_WHEEL_LED | 0x01 | Scroll wheel |
| LOGO_LED | 0x04 | Logo |

---

## 5. Device Mode

Several dock LED effects require switching the dock between **normal mode**
(hardware effects run autonomously) and **driver mode** (host controls
the LED directly). The mouse does not require mode switching.

```
Set device mode
  class:     0x00
  command:   0x04
  data_size: 0x02
  arguments[0]: mode  (0x00 = normal/hardware, 0x03 = driver)
  arguments[1]: 0x00
```

For dock LED effects: switch to **normal mode (0x00)** before sending any
hardware effect (static, wave, spectrum, breathing). Switch to **driver mode
(0x03)** before sending custom-frame data.

---

## 6. Mouse Commands

These commands target the Basilisk V3 Pro 35K. Use:
- `transaction_id = 0x1F` for both the wired mouse and the wireless mouse
  via dock.
- Wired: send to the mouse's own hidraw node (PID 0x00CC).
- Via dock: send to the dock's hidraw node (PID 0x00A4) with
  `transaction_id = 0x1F`.

### 6.1 Identification

#### Get serial number
```
class:     0x00
command:   0x82   (direction=get)
data_size: 0x16   (22)
arguments: (all zero)

Response:
  arguments[0..21]: ASCII serial string (null-terminated or space-padded)
```

#### Get firmware version
```
class:     0x00
command:   0x81   (direction=get)
data_size: 0x02

Response:
  arguments[0]: major version
  arguments[1]: minor version
```

### 6.2 Poll Rate

#### Get poll rate
```
class:     0x00
command:   0x85   (direction=get)
data_size: 0x01

Response:
  arguments[0]: 0x01 = 1000 Hz
                0x02 =  500 Hz
                0x08 =  125 Hz
```

#### Set poll rate
```
class:     0x00
command:   0x05
data_size: 0x01
arguments[0]: 0x01 = 1000 Hz
              0x02 =  500 Hz
              0x08 =  125 Hz
```

### 6.3 DPI

#### Get DPI
```
class:     0x04
command:   0x85   (direction=get)
data_size: 0x07
arguments[0]: NOSTORE (0x00)

Response:
  arguments[1]: DPI X high byte
  arguments[2]: DPI X low byte
  arguments[3]: DPI Y high byte
  arguments[4]: DPI Y low byte
  (big-endian: DPI_X = (args[1] << 8) | args[2])
```

#### Set DPI
```
class:     0x04
command:   0x05
data_size: 0x07
arguments[0]: VARSTORE (0x01)
arguments[1]: DPI X high byte
arguments[2]: DPI X low byte
arguments[3]: DPI Y high byte
arguments[4]: DPI Y low byte
arguments[5]: 0x00
arguments[6]: 0x00
```

Valid DPI range: 100–45000. Max for Basilisk V3 Pro 35K: 35000.

### 6.4 DPI Stages

#### Get DPI stages
```
class:     0x04
command:   0x86   (direction=get)
data_size: 0x26   (38)
arguments[0]: VARSTORE (0x01)

Response:
  arguments[1]: active stage number (1-based)
  arguments[2]: number of stages (1–5)
  For each stage i (0-based), at offset 3 + i*7:
    arguments[3+i*7+0]: stage index (0-based)
    arguments[3+i*7+1]: DPI X high byte
    arguments[3+i*7+2]: DPI X low byte
    arguments[3+i*7+3]: DPI Y high byte
    arguments[3+i*7+4]: DPI Y low byte
    arguments[3+i*7+5]: 0x00 (reserved)
    arguments[3+i*7+6]: 0x00 (reserved)
```

#### Set DPI stages
```
class:     0x04
command:   0x06
data_size: 0x26   (38)
arguments[0]: VARSTORE (0x01)
arguments[1]: active stage number (1-based)
arguments[2]: number of stages (1–5)
For each stage i (0-based), at offset 3 + i*7:
  arguments[3+i*7+0]: stage index (0-based, i.e. 0, 1, 2, ...)
  arguments[3+i*7+1]: DPI X high byte
  arguments[3+i*7+2]: DPI X low byte
  arguments[3+i*7+3]: DPI Y high byte
  arguments[3+i*7+4]: DPI Y low byte
  arguments[3+i*7+5]: 0x00
  arguments[3+i*7+6]: 0x00
```

### 6.5 Battery

#### Get battery level
```
class:     0x07
command:   0x80   (direction=get)
data_size: 0x02

Response:
  arguments[1]: battery level 0–255 (255 = 100%)
```

#### Get charging status
```
class:     0x07
command:   0x84   (direction=get)
data_size: 0x02

Response:
  arguments[1]: 0 = not charging, 1 = charging
```

#### Get idle timeout
```
class:     0x07
command:   0x83   (direction=get)
data_size: 0x02

Response:
  arguments[0]: timeout high byte
  arguments[1]: timeout low byte (seconds; valid range 60–900)
```

#### Set idle timeout
```
class:     0x07
command:   0x03
data_size: 0x02
arguments[0]: timeout high byte
arguments[1]: timeout low byte (seconds; clamped to 60–900)
```

#### Get low battery threshold
```
class:     0x07
command:   0x81   (direction=get)
data_size: 0x01

Response:
  arguments[0]: threshold byte
                0x0C ≈  5%
                0x26 ≈ 15%
                0x3F ≈ 25%
```

#### Set low battery threshold
```
class:     0x07
command:   0x01
data_size: 0x01
arguments[0]: threshold byte (clamped to 0x0C–0x3F)
```

### 6.6 Scroll Wheel

#### Get scroll mode
```
class:     0x02
command:   0x94   (direction=get)
data_size: 0x02
arguments[0]: VARSTORE (0x01)

Response:
  arguments[1]: 0 = tactile (stepped), 1 = free-spin
```

#### Set scroll mode
```
class:     0x02
command:   0x14
data_size: 0x02
arguments[0]: VARSTORE (0x01)
arguments[1]: 0 = tactile, 1 = free-spin
```

#### Get scroll acceleration
```
class:     0x02
command:   0x96   (direction=get)
data_size: 0x02
arguments[0]: VARSTORE (0x01)

Response:
  arguments[1]: 0 = off, 1 = on
```

#### Set scroll acceleration
```
class:     0x02
command:   0x16
data_size: 0x02
arguments[0]: VARSTORE (0x01)
arguments[1]: 0 = off, 1 = on
```

#### Get smart reel (auto-switch tactile↔free-spin)
```
class:     0x02
command:   0x97   (direction=get)
data_size: 0x02
arguments[0]: VARSTORE (0x01)

Response:
  arguments[1]: 0 = off, 1 = on
```

#### Set smart reel
```
class:     0x02
command:   0x17
data_size: 0x02
arguments[0]: VARSTORE (0x01)
arguments[1]: 0 = off, 1 = on
```

### 6.7 LED Effects (Extended Matrix)

All LED effects use command class `0x0F`, command `0x02` (set) or `0x82`
(get), with `arguments[0..2]` always being `[storage, led_id, effect_id]`.

Valid LED IDs for the Basilisk V3 Pro 35K: `0x00` (main zone), `0x01`
(scroll wheel), `0x04` (logo).

#### Effect: None (off)
```
class:     0x0F
command:   0x02
data_size: 0x06
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x00   (effect = none)
arguments[3..5]: 0x00
```

#### Effect: Static colour
```
class:     0x0F
command:   0x02
data_size: 0x09
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x01   (effect = static)
arguments[3]: 0x00
arguments[4]: 0x00
arguments[5]: 0x01   (1 colour)
arguments[6]: R
arguments[7]: G
arguments[8]: B
```

#### Effect: Wave
```
class:     0x0F
command:   0x02
data_size: 0x06
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x04   (effect = wave)
arguments[3]: direction  (0x00 = left, 0x01 = right)
arguments[4]: 0x28       (speed; lower = faster; 0x28 is the default)
arguments[5]: 0x00
```

#### Effect: Spectrum cycle
```
class:     0x0F
command:   0x02
data_size: 0x06
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x03   (effect = spectrum)
arguments[3..5]: 0x00
```

#### Effect: Breathing (random colour)
```
class:     0x0F
command:   0x02
data_size: 0x06
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x02   (effect = breathing)
arguments[3..5]: 0x00
```

#### Effect: Breathing (single colour)
```
class:     0x0F
command:   0x02
data_size: 0x09
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x02   (effect = breathing)
arguments[3]: 0x01   (1 colour)
arguments[4]: 0x00
arguments[5]: 0x01
arguments[6]: R
arguments[7]: G
arguments[8]: B
```

#### Effect: Breathing (dual colour)
```
class:     0x0F
command:   0x02
data_size: 0x0C
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x02   (effect = breathing)
arguments[3]: 0x02   (2 colours)
arguments[4]: 0x00
arguments[5]: 0x02
arguments[6]: R1
arguments[7]: G1
arguments[8]: B1
arguments[9]: R2
arguments[10]: G2
arguments[11]: B2
```

#### Effect: Reactive (colour on click)
```
class:     0x0F
command:   0x02
data_size: 0x09
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x05   (effect = reactive)
arguments[3]: 0x00
arguments[4]: speed  (0x01=fast … 0x04=slow)
arguments[5]: 0x01   (1 colour)
arguments[6]: R
arguments[7]: G
arguments[8]: B
```

#### Effect: Starlight (random)
```
class:     0x0F
command:   0x02
data_size: 0x06
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x07   (effect = starlight)
arguments[3]: 0x00
arguments[4]: speed  (0x01=fast, 0x02=medium, 0x03=slow)
arguments[5]: 0x00
```

#### Effect: Starlight (single colour)
```
class:     0x0F
command:   0x02
data_size: 0x09
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x07
arguments[3]: 0x00
arguments[4]: speed  (0x01–0x03)
arguments[5]: 0x01   (1 colour)
arguments[6]: R
arguments[7]: G
arguments[8]: B
```

#### Effect: Starlight (dual colour)
```
class:     0x0F
command:   0x02
data_size: 0x0C
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: 0x07
arguments[3]: 0x00
arguments[4]: speed  (0x01–0x03)
arguments[5]: 0x02   (2 colours)
arguments[6]: R1
arguments[7]: G1
arguments[8]: B1
arguments[9]: R2
arguments[10]: G2
arguments[11]: B2
```

#### Effect: Custom frame (activate)

Switches the LED zone to display the custom frame buffer. Send this after
uploading all frame rows with the "Set custom frame row" command.
```
class:     0x0F
command:   0x02
data_size: 0x0C
arguments[0]: 0x00
arguments[1]: 0x00
arguments[2]: 0x08   (effect = custom)
arguments[3..11]: 0x00
```

### 6.8 Brightness

#### Get LED brightness
```
class:     0x0F
command:   0x84   (direction=get)
data_size: 0x03
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id

Response:
  arguments[2]: brightness 0–255
```

#### Set LED brightness
```
class:     0x0F
command:   0x04
data_size: 0x03
arguments[0]: VARSTORE (0x01)
arguments[1]: led_id
arguments[2]: brightness 0–255
```

### 6.9 Custom Frame Upload

Used to push per-LED RGB data for custom lighting effects.

#### Set custom frame row
```
class:     0x0F
command:   0x03
data_size: 0x47   (71; fixed packet size for mouse)
arguments[0]: 0x00
arguments[1]: 0x00
arguments[2]: row_index    (0-based row number)
arguments[3]: start_col    (first column, 0-based, inclusive)
arguments[4]: stop_col     (last column, 0-based, inclusive)
arguments[5..N]: RGB data  ((stop_col - start_col + 1) × 3 bytes)
```

The Basilisk V3 Pro 35K has a 1×13 LED matrix (1 row, 13 columns for the
main backlight zone). Row index is 0, columns 0–12.

Full custom lighting sequence:
1. Send "Effect: Custom frame (activate)" to switch the zone to custom mode.
2. For each row, send "Set custom frame row" with the RGB data.
3. Repeat from step 2 to animate.

---

## 7. Mouse Dock Pro — Dock Commands

These commands control the dock's own LED strip. Use `transaction_id = 0xFF`,
sent to the dock's hidraw node (PID 0x00A4).

**Important:** Hardware effects (static, wave, spectrum, breathing) require
the dock to be in **normal mode** first. Custom frame requires **driver mode**.
Always send a "Set device mode" command before the effect command.

### 7.1 Identification

#### Get dock serial number
```
transaction_id: 0xFF
class:     0x00
command:   0x82   (direction=get)
data_size: 0x16

Response:
  arguments[0..21]: ASCII serial string
```

#### Get dock firmware version
```
transaction_id: 0xFF
class:     0x00
command:   0x81
data_size: 0x02

Response:
  arguments[0]: major, arguments[1]: minor
```

### 7.2 Dock LED Brightness

#### Set dock brightness
```
transaction_id: 0xFF
class:     0x0F
command:   0x04
data_size: 0x03
arguments[0]: VARSTORE (0x01)
arguments[1]: ZERO_LED (0x00)
arguments[2]: brightness 0–255
```

There is no useful get-brightness command for the dock; the driver caches the
last written value.

### 7.3 Dock LED Effects

All dock effects use the same extended-matrix format as the mouse (class
`0x0F`, command `0x02`), but with `transaction_id = 0xFF` and led_id =
`ZERO_LED (0x00)`. The argument layout is identical to the mouse effect
commands in section 6.7.

**Wave direction encoding for the dock is inverted** relative to the mouse.
The dock uses `direction = original_direction XOR 0x03`:
- Logical "left" → send `0x03`
- Logical "right" → send `0x02`

#### Dock effect sequence (hardware effects)

```
1. Set device mode to normal:  transaction_id=0xFF, class=0x00, cmd=0x04, args=[0x00, 0x00]
2. Send the effect command:    transaction_id=0xFF, class=0x0F, cmd=0x02, args=[VARSTORE, 0x00, effect_id, ...]
```

#### Dock custom frame sequence

```
1. Set device mode to driver:  transaction_id=0xFF, class=0x00, cmd=0x04, args=[0x03, 0x00]
2. Send "custom frame activate": transaction_id=0xFF, class=0x0F, cmd=0x02,
                                  data_size=0x0C, args=[0x00, 0x00, 0x08, ...]
3. Send "set custom frame row":  transaction_id=0xFF, class=0x0F, cmd=0x03,
                                  args=[0x00, 0x00, row, start, stop, RGB...]
   (data_size is row_length+5, not the fixed 0x47 used for the mouse)
```

### 7.4 Mouse Passthrough via Dock

When the Basilisk V3 Pro 35K is wirelessly connected through the Mouse Dock
Pro, all commands from section 6 can be sent to the **dock's hidraw node**
(PID 0x00A4) with `transaction_id = 0x1F`. The dock firmware routes these
transparently to the mouse.

There is no mode-switching required for passthrough commands.

---

## 8. Command Quick Reference

| Function | Class | Cmd (set) | Cmd (get) | data_size |
|---|---|---|---|---|
| Serial | 0x00 | — | 0x82 | 0x16 |
| Firmware | 0x00 | — | 0x81 | 0x02 |
| Device mode | 0x00 | 0x04 | 0x84 | 0x02 |
| Poll rate | 0x00 | 0x05 | 0x85 | 0x01 |
| DPI XY | 0x04 | 0x05 | 0x85 | 0x07 |
| DPI stages | 0x04 | 0x06 | 0x86 | 0x26 |
| Battery level | 0x07 | — | 0x80 | 0x02 |
| Charging status | 0x07 | — | 0x84 | 0x02 |
| Low batt threshold | 0x07 | 0x01 | 0x81 | 0x01 |
| Idle timeout | 0x07 | 0x03 | 0x83 | 0x02 |
| Scroll mode | 0x02 | 0x14 | 0x94 | 0x02 |
| Scroll acceleration | 0x02 | 0x16 | 0x96 | 0x02 |
| Scroll smart reel | 0x02 | 0x17 | 0x97 | 0x02 |
| LED effect | 0x0F | 0x02 | — | varies |
| LED brightness | 0x0F | 0x04 | 0x84 | 0x03 |
| Custom frame row | 0x0F | 0x03 | — | 0x47 (mouse) |

---

## 9. Worked Example: Set Mouse DPI to 800×800

```python
import fcntl, struct, time

HIDIOCSFEATURE = lambda n: (0xC0000000 | (n << 16) | (ord('H') << 8) | 0x06)
HIDIOCGFEATURE = lambda n: (0xC0000000 | (n << 16) | (ord('H') << 8) | 0x07)

def make_report(transaction_id, command_class, command_id, data_size, arguments):
    report = bytearray(90)
    report[0] = 0x00          # status: new command
    report[1] = transaction_id
    report[2] = 0x00          # remaining_packets hi
    report[3] = 0x00          # remaining_packets lo
    report[4] = 0x00          # protocol_type
    report[5] = data_size
    report[6] = command_class
    report[7] = command_id
    for i, b in enumerate(arguments):
        report[8 + i] = b
    crc = 0
    for i in range(2, 88):
        crc ^= report[i]
    report[88] = crc
    report[89] = 0x00         # reserved
    return report

def send_command(fd, report, wait_us=31000):
    buf = bytes([0x00]) + bytes(report)  # prepend HID report ID
    fcntl.ioctl(fd, HIDIOCSFEATURE(len(buf)), buf)
    time.sleep(wait_us / 1_000_000)
    fcntl.ioctl(fd, HIDIOCGFEATURE(len(buf)), buf)
    return buf[1:]  # strip report ID, return razer_report

# Set DPI to 800x800 on wired Basilisk V3 Pro 35K
dpi_x, dpi_y = 800, 800
arguments = [
    0x01,                        # VARSTORE
    (dpi_x >> 8) & 0xFF,
    dpi_x & 0xFF,
    (dpi_y >> 8) & 0xFF,
    dpi_y & 0xFF,
    0x00, 0x00,
]
report = make_report(
    transaction_id=0x1F,
    command_class=0x04,
    command_id=0x05,             # set DPI
    data_size=0x07,
    arguments=arguments,
)

with open('/dev/hidraw0', 'rb+', buffering=0) as f:
    response = send_command(f.fileno(), report)
    assert response[0] == 0x02, f"Command failed: status=0x{response[0]:02X}"
```

---

## 10. Notes and Caveats

- **hidraw device selection**: A mouse or dock may expose multiple hidraw
  nodes (one per HID interface). Feature reports must go to interface 0
  (the primary HID interface). Identify the right node by checking
  `/sys/class/hidraw/hidrawN/device/uevent` for matching VID/PID and
  `bInterfaceNumber == 0`.

- **Permissions**: `/dev/hidraw*` nodes are typically root-only. Install udev
  rules (see `/lib/udev/rules.d/99-razer.rules` from OpenRazer) to grant
  group access.

- **Response validation**: Always check `response[0] == 0x02`. A status of
  `0x05` means the command is not supported (wrong device or wrong firmware).
  A status of `0x00` usually means no mouse is docked (passthrough failed).

- **Dock wave direction quirk**: The dock LED strip direction encoding is
  inverted compared to the mouse. XOR the direction byte with `0x03` when
  targeting the dock.

- **Dock brightness caching**: The dock does not respond to GET_BRIGHTNESS
  queries; the OpenRazer driver caches the last written brightness in RAM.
  On first connection, the brightness is unknown; write a SET_BRIGHTNESS to
  establish a known state.

- **Wireless mouse detection**: To determine whether a mouse is connected to
  the dock wirelessly, send a GET_SERIAL with `transaction_id = 0x1F`. A
  successful response (status `0x02`) with a non-empty serial string confirms
  a mouse is docked. An all-zero arguments array or status `0x00` means no
  mouse is present.
