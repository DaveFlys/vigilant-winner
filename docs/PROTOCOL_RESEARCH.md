# Datalink 150 / Protocol 3 — research findings

Status: **research only**. Every number below is a working hypothesis pulled
from open-source prior art, not a measurement against a physical Datalink
150. Items that *must* be confirmed on real hardware are flagged
**[VERIFY]**.

## Prior art surveyed

| Project | Lang | What it gives us |
|---|---|---|
| [synthead/timex_datalink_client](https://github.com/synthead/timex_datalink_client) | Ruby | Most complete reverse-engineering. All protocols (1, 3, 4, 6, 7, 9), all packet types. Authoritative for byte layouts. |
| [synthead/timex_datalink_crt](https://github.com/synthead/timex_datalink_crt) | Ruby | CRT-graphics sync. Useful as a sanity check on bit→pixel mapping. |
| [synthead/timex-datalink-arduino](https://github.com/synthead/timex-datalink-arduino) | C++ | "Notebook Adapter" emulator. **Authoritative reference for our LED bit timing** — we use its constants as our starting point. |
| [Snigelson/pytimex](https://github.com/Snigelson/pytimex) | Python | Closest existing Python implementation. Protocol 3 is partial. Ships a `timex_transcoder` Arduino sketch. Includes a `PROTOCOL.md` doc that is currently our best summary of the wire format. |
| [HuidaeCho/libdlusb](https://github.com/HuidaeCho/libdlusb) | C | Targets the *USB* Datalink, not the 150 — different transport, but useful for cross-checking packet layouts. |
| [famiclone6502/DIY_Datalink_Adapter](https://github.com/famiclone6502/DIY_Datalink_Adapter) | C++ | Pi Pico / Arduino adapter that still talks to the original Timex software. Not what we want, but confirms the LED hardware works. |

**Note on the "Andrew Kingdom" library:** I could not find one under that
name. The most-cited Python project in this space is `Snigelson/pytimex`;
the most-cited reverse-engineering of all is `synthead`'s Ruby suite. If
you have a different reference in mind, point me at it.

## Wire-level encoding (LED ↔ watch)

Source: pytimex `PROTOCOL.md` + synthead `led_blaster.cpp`.

- **Bit rate:** ~2048 baud → **bit period ≈ 488 µs** (pytimex) / **465 µs**
  (synthead's measured Arduino constant). We will treat **465 µs** as the
  default and **expose it as a config knob**. **[VERIFY]**
- **Bit encoding (inverted-RZ):**
  - `0` bit → short LED **ON** pulse, then **OFF** for the remainder of the
    bit period.
  - `1` bit → LED **OFF** for the full bit period (no pulse).
- **synthead's measured pulse widths:**
  - Normal mode: ON 15 µs, OFF 450 µs (period 465 µs).
  - Fast mode:   ON 6 µs,  OFF 408 µs (period 414 µs).
  These are the numbers a real watch is known to lock onto via the
  Arduino blaster, so they are our **gold defaults**. **[VERIFY]** on our
  own LED / driver / distance.
- **Byte framing:** start bit (always `0` → always a pulse), then **8 data
  bits LSB-first**, **no stop bit**.
- **Inter-byte gap:** ~2 ms (pytimex). synthead's blaster does not add an
  explicit gap; the next start bit follows immediately. **[VERIFY]** —
  this is one of the most likely sources of misreads.
- **Relationship to CRT timing:** the original software drew the bit
  stream as horizontal bars on a 50–72 Hz CRT, so a single bit was wider
  than one scan line. The watch's optical front-end is therefore
  **slow** — anything in the kHz range, not MHz. Our 465 µs bit period
  is well within that envelope. We do **not** need to emulate scanline
  structure; we only need to reproduce the bit cadence the watch actually
  decodes.

## Packet structure (the layer above bits)

Every framed packet looks like:

```
[ len ] [ type ] [ payload … ] [ crc_hi ] [ crc_lo ]
```

- `len` = `payload_length + 3` (covers the length byte itself + 2 CRC
  bytes). One byte, so a single framed packet is at most 255 bytes.
- `type` = one-byte packet identifier (see table below).
- **CRC** = **CRC-16/ARC** (poly 0x8005 reflected, init 0x0000,
  reflected input/output, no final XOR) over `[len, type, payload…]`,
  emitted **high byte first** then low byte. **[VERIFY]** byte order on
  real hardware; sources are consistent but it's the single most common
  thing to get wrong.

### Sync prelude (not a framed packet)

Emitted raw, before any framed packets, with the same bit encoding:

```
0x78                  ← "ping"
0x55  × 300           ← long sync field. The watch beeps during this.
0xAA  × 40            ← short sync field
```

synthead's defaults are 300 / 40. pytimex documents 200 / 50. The watch
tolerates a range here; longer 0x55 = more time to position the watch.
**[VERIFY]** how short we can make the 0x55 field for a snappier sync.

### Protocol 3 packet types

From synthead's `lib/timex_datalink_client/protocol_3/`:

| Type byte | Packet | Notes |
|---|---|---|
| `0x20 0x00 0x00 0x03` | **Start** | 4-byte payload literal; declares Protocol 3. |
| `0x32` | **Time** | One per zone. See layout below. |
| `0x50` | **Alarm** | Up to 5. Audible flag + 8-char message. |
| `0x90 / 0x91 / 0x92 / 0x93` | **EEPROM block** | Variable-length EEPROM writes (appointments, phone numbers, anniversaries, lists, WristApps, sound themes). |
| `0x70` | **Sound options** | Hourly chime, button beep. |
| `0x60` | **Sound theme** | `.SPC` blob. |
| `0x76` | **WristApp** | `.ZAP` blob. Goes through the EEPROM path. |
| `0x21` | **End** | Final framed packet. |

Type bytes for sound/WristApp/EEPROM above are educated guesses from
synthead's file names; **confirm exact constants from each `.rb` file
when we implement that packet**.

### Time packet layout (type `0x32`)

Source: `protocol_3/time.rb`. Bytes after framing wrapper:

| Offset | Field | Encoding |
|---|---|---|
| 0 | type | `0x32` |
| 1 | zone | 1 = "TZ1", 2 = "TZ2" |
| 2 | seconds | binary 0–59 |
| 3 | hour | binary 0–23 |
| 4 | minute | binary 0–59 |
| 5 | month | binary 1–12 |
| 6 | day | binary 1–31 |
| 7 | year mod 100 | binary 0–99 |
| 8–10 | zone name | 3 bytes, **timexscii** (see below) |
| 11 | weekday | `(wday + 6) mod 7`, Mon = 0 |
| 12 | 12/24 flag | 1 = 12 h, 2 = 24 h |
| 13 | date format | enum, e.g. MM-DD-YY / DD-MM-YY / YY-MM-DD |

### "timexscii" character set

6-bit packed character set used in appointment text, alarm messages,
phone names, etc. Four 6-bit chars pack into three bytes. Terminator =
`0x3F` (all-ones). Character map is published in pytimex's `PROTOCOL.md`
and in synthead's `char_encoders.rb`; **transcribe verbatim, do not
re-derive**.

### Appointment encoding

Time-of-day is stored as `hour * 4 + (minute / 15)` — 15-minute
resolution from midnight. Date is `month, day` binary. Body is
timexscii. Lives inside an EEPROM block (`0x90`-family).

## LED hardware

Datalink-era optical front-ends are designed for **CRT phosphor light**,
which is broadband visible. Empirically the community has found:

- **Best:** high-brightness **white** 5 mm LED, ~14000 mcd, drawing close
  to its 20 mA rating. synthead's reference design: white LED + 22 Ω
  current-limit resistor on a 5 V Arduino pin.
- **Also works:** red / green / blue; the photosensor is broadband. Avoid
  **IR-only** LEDs — at least one historical Python adapter used IR on
  pin 12, but multiple later reports say visible light is more reliable
  on the 150.
- **Driver:** the LED can be driven directly from a GPIO pin on a 5 V
  board (Arduino Uno/Nano) with a current-limit resistor sized for ~20
  mA. On 3.3 V boards (Pico, Teensy LC) a small transistor + 5 V supply
  is safer for peak brightness, since pulses are only ~15 µs wide and
  you want as much luminous flux during that window as possible.
- **Positioning:** ~1–10 cm, LED aimed at the sensor in the 12-o'clock
  area of the watch face. Ambient light hurts: dim room, no direct sun.

**[VERIFY]:** wavelength sensitivity. If a white LED fails to sync but a
red one works, the sensor may have a narrower visible-light response than
expected.

## Things flagged for hardware verification

1. **Bit period.** Default 465 µs. Real margin is unknown until tested.
2. **Inter-byte gap.** 0 µs vs 2 ms. Try 0 first (matches synthead).
3. **CRC byte order.** High-first is the consensus; double-check.
4. **Sync field lengths.** 300 × `0x55`, 40 × `0xAA` as defaults.
5. **LED color / current.** White first, fall back to red if no lock.
6. **Distance & ambient light.** Document the working range we find.
7. **Whether the watch sends *any* response.** The Datalink 150 is
   **one-way optical** — the watch never talks back over light. The only
   feedback is the watch's own audible "Download" beep and on-screen
   status. Build the test rig accordingly.
