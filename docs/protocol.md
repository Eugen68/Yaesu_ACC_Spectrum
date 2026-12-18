# The protocol

How to read the board's data in any language, without the library. Everything
here comes from my own captures from my FTdx101MP (step 5 of [plan.md](plan.md)).
The library in [library/](../library/README.md) does all of this in C#.

## The port

The board sends its data on the ESP32-S3's own USB port, the socket marked USB.
It shows up as a serial port with USB ID 303A:1001. The baud rate is ignored.

- **Open it with DTR and RTS low.** A DTR/RTS sequence on that port resets the
  ESP32-S3.
- **Don't write to it** unless you mean to. The board takes one-byte commands:
  `2` or `3` sets the SPI mode, saved in flash, and restarts the board. Mode 2 is
  right for the FTdx101. `i` asks for a status text.

## Packets

Every packet is an 8-byte header and a payload:

| Byte | What |
|---|---|
| 0-1 | `Y` `A` (0x59 0x41) |
| 2 | Type: `F` (0x46) a frame, `T` (0x54) a status text |
| 3 | Flags: bit 0 set when the frame filled the board's buffer and may be cut short |
| 4-5 | Payload length, little-endian |
| 6-7 | Sequence number, little-endian. It counts every packet the board makes, including any it couldn't send, so a gap means lost packets |

The board sends a packet whole or not at all. To find your place in the stream,
look for `Y` `A` followed by a known type and a length no more than a few
thousand. After that, each packet starts where the last one ended.

### Status text

ASCII, every 5 seconds and when asked with `i`. Version 2 firmware sends, on
one line:

```
ACC pipe: version 2.0.1, SPI mode 2, frames 1234, bytes 5054464, cut short 0, not sent 0, DATA1 0, up 49 s, edges/s CS 25 CLOCK 819261 DATA2 147000 DATA1 0
```

"not sent" counts packets the board dropped because the PC wasn't reading. The
edge counts are rising edges in the last second on each input. With the radio
streaming, expect CS 25 and CLOCK about 819,200. All zeros means the radio isn't
sending. Version 1 firmware has no version and no edge counts.

### Frames

25 a second, 4096 bytes each: exactly the bytes the radio clocked out while CS
was low. Bytes 3102 to 4095 are always zero.

## The frame

All frequencies are in Hz. "BE" means 4 bytes, big-endian.

### The scope rows

| Bytes | What |
|---|---|
| 0-849 | Main's scope row, 850 points, low frequency first |
| 850-1699 | Sub's, the same |

Each byte is inverted: subtract it from 255 to get a level where higher is
stronger. Each step is about 0.42 dB, measured with the radio's attenuator
(within about 10%; see [comparison.md](comparison.md)). There's no absolute
zero: the radio's scope LEVEL shifts the rows by about 2.2 steps per dB, and
at LEVEL 0 or below the floor starts to sit on 0 or 1.

### Where each row sits

| Main | Sub | What |
|---|---|---|
| 3068-3071 | 3094-3097 | VFO (VFO A for Main, VFO B for Sub), BE |
| 3062 | 3084 | Span and placement: see below |
| 3076-3079 | 3098-3101 | Left edge of the span, BE. Right in Cursor and Fix; not kept up to date in Center |
| 3036-3039 | 3040-3043 | The passband marker: VFO + 1500 Hz + IF shift, BE. Also at 3064-3067 and 3086-3089 |
| 2961-2964 | 3009-3012 | The VFO again, BCD in 10 Hz steps: `14 07 50 00` is 14.075.00 MHz |
| 2917 | 2918 | Scope mode, the radio's SS P3 character: 0-2 are 3DSS, 3 Center, 6 Cursor, 9 Fix. Sub has shown 5 in Center too |

The span byte:

- **Low 4 bits:** the span. 0 = 1k, 1 = 2k, 2 = 5k, 3 = 10k, 4 = 20k, 5 = 50k,
  6 = 100k, 7 = 200k, 8 = 500k, 9 = 1M.
- **Top 2 bits:** the placement. 1 = Center, 0 = Cursor, 2 = Fix.

The radio keeps a separate span for Fix.

**The centre** is the VFO in Center, and the left edge plus half the span in
Cursor and Fix.

**The 850 points cover more than the span.** The span is the middle 791 points,
with about 30 beyond each edge. The centre is on point 425. So point `p` is at

```
centre + (p - 425) * span / 791
```

I measured this at every span from 1k to 1M by tuning a known distance and
seeing how far the trace moved: 788 to 795 points, 791 on average.

**3DSS** changes only the scope mode byte. The rows are the same; it's only how
the radio draws them.

### The audio scope

The AF-FFT and oscilloscope the radio can show for each receiver. Each
receiver has 600 bytes: 200 for the AF-FFT, then 400 for the oscilloscope.

| Bytes | What |
|---|---|
| 1700-1899 | Main's AF-FFT: 200 points, 0 to 3,980 Hz, 20 Hz a point. Inverted like the scope rows. Point 0 (byte 1700) is DC and always reads `01`. A 1 kHz tone shows on point 50, 2 kHz on 100 |
| 1900-2299 | Main's oscilloscope: 200 columns, each a max byte then a min byte, centred on 128 |
| 2300-2499 | Sub's AF-FFT, the same as Main's, except that point 0 isn't pinned to `01`. A 1 kHz tone shows on point 50, 1.5 kHz on 75 |
| 2500-2899 | Sub's oscilloscope, the same as Main's. Its swing follows a tone in Sub's passband |
| 3056 | The audio scope settings, shared by both receivers. Bits 0-2: oscilloscope time, t0 to t5. Bits 3-4: oscilloscope attenuator, 0 to 2. Bits 5-6: AF-FFT attenuator, 0 to 2 |

Measured on 2026-11-16 with Radio Scotland's 810 kHz carrier, Main on 808 kHz
USB (a 2 kHz tone) and Sub on 809 kHz USB (1 kHz):

- **One setting for both receivers.** The radio keeps a single AF-FFT and
  oscilloscope setting: setting it with SS17 changes SS07 too, and the other
  way round. Byte 3056 follows both.
- **Before the AF gain.** Turning the AF gain makes no difference to either
  the AF-FFT or the oscilloscope. Sub's receive filter does: with a narrow
  filter that leaves the tone out, the tone goes from the AF-FFT too.
- **The time setting.** The CAT manual names t0 to t5 as 1, 3, 10, 30, 100 and
  300 ms. At t0 a 2 kHz tone repeats every 25.5 columns, so a column is about
  20 us and the 200 columns about 4 ms. Each column is the highest and lowest
  sample in its time, so slower settings show the envelope, not cycles.
- **Oscilloscope attenuator 0** clips a strong signal at about 2 and 250.

### Other bytes

| Bytes | What |
|---|---|
| 2916 | The Band button on the radio's scope: 0 MAIN, 1 SUB |
| 2926-2927 | Follows Main's span: about 4,740,000 / span, capped at 395. Not known |
| 2930-2931 | The same for Sub |

Bytes 2900-3101 not listed here stay the same frame to frame and haven't been
worked out.

## The FTDX10

Measured on 2026-11-20 by [Eugene YO9VA](https://github.com/Eugen68) on his FTDX10, from the captures in
[captures/ftdx10/](../captures/ftdx10/README.md). The same board, wiring,
firmware and SPI mode 2 work unchanged. The frames are 4096 bytes, 25 a second,
but the data ends at byte 3049, and the tuning sits in other bytes.

| Bytes | FTDX10 | FTdx101 |
|---|---|---|
| 0-849 | Main's scope row, the same | Main's scope row |
| 850-1699 | Zero: there's no Sub receiver | Sub's scope row |
| 1700-2299 | Main's AF-FFT and oscilloscope, the same. A 1 kHz tone shows on point 50 | The same |
| 2300-2899 | Zero | Sub's audio scope |
| 2917 | Scope mode: 0 3DSS, 4 Center, 7 Cursor, 10 Fix | 0-2 3DSS, 3 Center, 6 Cursor, 9 Fix |
| 3026 | The audio scope settings, the same bits | 3056 |
| 3030 | Span and placement | 3062 |
| 3034-3037 | The passband marker, VFO + 1500 Hz in USB, BE | 3036-3039 |
| 3038-3041 | The VFO, BE, and again at 3042-3045 | 3068-3071 |
| 3046-3049 | Left edge of the span, BE | 3076-3079 |
| 3050 on | Zero on Eugene's radio; SP3L's sends 8 more bytes at 3054-3061 | VFO B, Sub's tuning and more |

The span byte's low 4 bits are the same span list. **Its top 2 bits number the
placement differently:** 0 = Center, 1 = Cursor, 2 = Fix.

The library tells the two apart from the frame alone: an FTdx101 frame has a VFO
at 3068, and an FTDX10 frame has none there but the same VFO at 3038 and 3042.
(Up to 0.4.1 it looked for zeros from byte 3050, which SP3L's FTDX10 doesn't send.) `AccSerialReader` takes the first frame's
answer, then changes layout only after 5 frames in a row (a fifth of a second)
read as the other radio, so one garbled frame can't flip it. VFO B isn't sent. The scope LEVEL isn't sent
either: it only moves the levels.

The audio scope settings are in byte 3026, with the same bits as byte 3056 on
the FTdx101: bits 0-2 the oscilloscope time, bits 3-4 the oscilloscope
attenuator, bits 5-6 the AF-FFT attenuator. Found on 2026-11-21 by changing one
setting at a time (captures/ftdx10/ftdx10-audio-*.bin): FFT att 1 gave 0x20,
FFT att 2 0x40, oscilloscope att 1 0x08 and time t3 0x03, against 0x00.

In Cursor and Fix the left edge is right: on 2026-11-21 the viewer's frequency
scale matched the radio's own screen in both.

**No S-meter and no squelch state in the frame.** Checked on 2026-11-22 with
four captures (captures/ftdx10/ftdx10-meter-*.bin). Between S0 on a quiet band
and a strong, steady AM station, the only bytes from 2850 to 3049 that differ
are the tuning and a few in 2924-2967 that stay the same in all 125 frames of
each capture, so they follow the band or mode, not the signal. Between the
squelch closed and open on the same FM frequency, not one byte from 2850 to
3049 differs. In none of the 17 earlier captures does a byte in 2850-3049 move
the way a meter would. For the S-meter, CAT's `SM0;` remains the way.

Byte 2937 is the one byte there that changes frame to frame: 0 or 0x38, in
runs of two frames to nearly two seconds, and only in the five audio scope
captures. It was 0 in all four meter captures, so it isn't the squelch. What
it is isn't known.

## Not known

- What the frames do while the radio transmits. Nothing here transmits.
- The exact dB scale, and whether it is quite straight near the bottom: the
  floor moved a little less than a strong carrier when the attenuator was
  switched.
- Whether the FTdx101D sends the same. It should, but I've only got the MP.
