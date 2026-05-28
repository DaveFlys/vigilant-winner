# Project plan — Datalink 150 optical programmer

Companion to `PROTOCOL_RESEARCH.md`. This file proposes a layout, a wire
format between host and firmware, and a minimal first test. **No
implementation code yet** — that lands once you've signed off on the
shape.

## Goals (restated)

1. Cross-platform host (Python) that turns structured input into a valid
   Protocol-3 byte stream.
2. Microcontroller firmware that takes that stream over USB-serial and
   flashes an LED with tunable timing.
3. Zero dependency on Timex's original software or a Windows VM.
4. Timing parameters in **one obvious, easy-to-edit place** so they can
   be tuned against real hardware.

## Proposed directory layout

```
vigilant-winner/
├── README.md                       ← project README (replaces the HTML5UP one)
├── docs/
│   ├── PROTOCOL_RESEARCH.md        ← this branch
│   ├── PROJECT_PLAN.md             ← this file
│   └── prior_art.md                ← link dump + credits
├── host/                           ← Python host program
│   ├── pyproject.toml
│   ├── src/datalink150/
│   │   ├── __init__.py
│   │   ├── protocol3/              ← pure byte-stream builder, no I/O
│   │   │   ├── __init__.py
│   │   │   ├── crc.py              ← CRC-16/ARC
│   │   │   ├── framing.py          ← len + payload + crc wrapper
│   │   │   ├── sync.py             ← 0x78, 0x55×N, 0xAA×M
│   │   │   ├── start.py            ← 0x20 0x00 0x00 0x03
│   │   │   ├── end.py              ← 0x21
│   │   │   ├── time.py             ← 0x32 …
│   │   │   ├── alarm.py            ← 0x50 …
│   │   │   ├── eeprom.py           ← 0x90-family, appts/phone/anniv/list
│   │   │   ├── wrist_app.py        ← .ZAP framer (treats ZAP as opaque blob)
│   │   │   ├── sound_theme.py      ← .SPC framer (same blob path)
│   │   │   └── timexscii.py        ← 6-bit char packing
│   │   ├── serial_link.py          ← host ↔ firmware wire framing
│   │   └── cli.py                  ← `datalink150 sync-time`, etc.
│   └── tests/                      ← golden-vector tests against known byte streams
├── examples/
│   └── wristapps/                  ← example .ZSM sources + built .ZAP
│       └── hello.zsm               ← canonical first WristApp
└── firmware/
    └── datalink_blaster/
        ├── datalink_blaster.ino
        ├── config.h                ← TIMING CONSTANTS — single source of truth
        ├── led_blaster.h/.cpp
        └── host_link.h/.cpp        ← serial framing + control commands
```

A few intentional choices:

- **Pure byte-stream core.** Everything under `protocol3/` returns
  `bytes`. No serial I/O, no timing, no Click. Makes it trivially
  unit-testable against golden vectors borrowed from synthead's Ruby
  tests.
- **Single firmware config file** (`firmware/datalink_blaster/config.h`)
  for every tunable timing constant. Easy to edit, easy to diff.
- **No EEPROM / WristApp / sound code in v1.** Time + one appointment +
  one alarm is the v1 surface area. Everything else lands once the watch
  is provably accepting data.
- **WristApps are opaque blobs to the Python side.** We do not bundle
  an assembler. To build a custom `.ZAP`, the user invokes
  `synthead/timex-datalink-assembler` (Docker+Wine wrapper around the
  original `asm6805`) and hands the resulting file to our CLI. Same
  story for `.SPC` sound schemes. Our job stops at framing + transport.

## Host ↔ firmware wire format

Goal: the firmware stays dumb. It does not parse Protocol 3. It just
blasts the bytes the host hands it. That way protocol bugs are fixed by
editing Python, not by re-flashing.

Frames from host to firmware:

```
0xAA 0x55          preamble (sync, easy to find in a stream)
ver                1 byte, frame-format version (start at 0x01)
cmd                1 byte, command code (see below)
len_lo len_hi      payload length, little-endian uint16
<payload …>        len bytes
chk                1 byte, XOR of [ver, cmd, len_lo, len_hi, payload]
```

Firmware replies with one byte per frame: `0x06` ACK or `0x15` NAK,
optionally followed by a command-specific response.

Command codes:

| `cmd` | Name | Payload | Reply |
|---|---|---|---|
| `0x10` | `PING` | empty | ACK + ASCII version string |
| `0x11` | `SET_TIMING` | `on_us:u16 le`, `off_us:u16 le` | ACK |
| `0x12` | `SET_PIN` | `pin:u8` | ACK |
| `0x20` | `BLAST` | raw Protocol-3 byte stream (incl. sync) | ACK on accept, second ACK on completion |
| `0x21` | `GET_TIMING` | empty | ACK + `on_us:u16`, `off_us:u16`, `pin:u8` |

`SET_TIMING` is the crucial knob: it lets the host sweep on/off
durations in a tuning loop without re-flashing the firmware. Defaults
live in `config.h` so a fresh board boots with sane numbers.

USB-serial baud: **115200 8N1**, host-side. (The 2048-baud bit rate is
the *optical* rate; USB is unrelated.)

## Minimal first test — "does the watch beep?"

Before any real data, prove three things in this order:

### Test 0 — bench check

Hardware only. No watch yet.
1. Wire white LED + 22 Ω resistor between an Arduino pin and ground.
2. Flash a sketch that just calls `emit_byte(0x55)` in a loop at the
   default 465 µs bit period.
3. Verify on a phone camera (or scope, if you have one) that the LED
   actually flickers — phone cameras pick up the flashing clearly. If it
   looks solid-on or solid-off, the timing or the GPIO is wrong before
   we involve the watch at all.

### Test 1 — sync field only ("the beep test")

Goal: prove the watch *sees* the LED and enters download mode. No real
data yet.

1. Put the watch into **COMM MODE** (Mode button → "COMM").
2. From the host, send a `BLAST` frame whose payload is just:
   ```
   0x78
   0x55 × 300
   0xAA × 40
   ```
3. **Expected:** the watch beeps once and shows a "DOWNLOAD" / progress
   indicator while the 0x55 field is streaming. It will then time out or
   show an error because we sent no real packets — that's fine. The
   *beep* is the win.

If the watch never beeps: the LED isn't being seen. Vary in this order:
LED color, distance, ambient light, bit period (try 488 µs and 600 µs).

### Test 2 — minimum valid sync

Goal: a complete, CRC-valid stream that just sets the time.

Payload, in order:
```
sync_prelude            (0x78, 300×0x55, 40×0xAA)
framed(start_packet)    (len, 0x20 0x00 0x00 0x03, crc_hi, crc_lo)
framed(time_packet)     (len, 0x32, zone, ss, hh, mm, MM, DD, YY,
                         'T','Z','1', wday, 24h, dateFmt, crc_hi, crc_lo)
framed(end_packet)      (len, 0x21, crc_hi, crc_lo)
```

**Expected:** watch beeps, downloads, exits COMM mode showing the new
time. If it beeps and then errors, the framing is reaching it but the
CRC or a field is wrong — narrow down by golden-vector-comparing our
bytes against synthead's Ruby output for the same inputs.

### Test 3 — add one appointment

Same flow, plus one EEPROM block containing a single appointment. This
exercises timexscii encoding and variable-length EEPROM packets — the
first real complexity.

## What I'd build first (for your sign-off)

In order, smallest reviewable steps:

1. `protocol3/crc.py` + `protocol3/framing.py` + tests against a few
   known-good vectors from synthead's Ruby specs.
2. `protocol3/sync.py`, `start.py`, `end.py`, `time.py` — enough to
   produce the Test-2 byte stream from Python.
3. `firmware/datalink_blaster/` — minimal `BLAST` + `SET_TIMING`
   firmware, defaults from `PROTOCOL_RESEARCH.md`.
4. `cli.py sync-time` — one command, runs Test 2 end-to-end.
5. EEPROM packet family + timexscii. Unlocks appointments, anniversaries,
   phone book, lists, and alarms all at once (they share the EEPROM
   transport).
6. `cli.py load-wristapp PATH.zap` — frame a prebuilt `.ZAP` and ship it.
   Add `examples/wristapps/hello.zsm` + a one-line build note pointing
   at `asm6805`.
7. Sound schemes (`.SPC`) via the same path.

## Open questions for you

1. **Microcontroller target.** Arduino Uno/Nano (5 V, easy LED drive) or
   Pi Pico / Teensy LC (USB-native, 3.3 V — synthead's preference)? Pick
   one and I'll write the firmware for it specifically rather than
   abstract over both.
2. **CLI vs config file for v1.** Pure-CLI flags for time and one
   appointment, or read a YAML/TOML file? CLI is faster to iterate on
   during hardware bring-up.
3. **Keep the existing HTML5UP template files** (`index.html`,
   `elements.html`, `assets/`, `images/`) in the repo, or delete them?
   They're unrelated boilerplate from the repo's previous life.
