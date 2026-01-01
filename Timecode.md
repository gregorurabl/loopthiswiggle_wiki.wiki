Loop This! Wiggle accepts both **decimal seconds** and **professional SMPTE timecode** for precise timing control.

### Input Formats

#### Decimal Seconds
4.5 → 4.5 seconds
10 → 10 seconds
0.25 → 0.25 seconds

#### Full Timecode (HH:MM:SS:FF)
00:00:04:12 → 4 seconds + 12 frames
00:02:30:00 → 2 minutes 30 seconds
01:15:20:08 → 1 hour 15 minutes 20 seconds + 8 frames

---

### Ambiguous Formats

Short formats like `04:12` or `2:30` are ambiguous and trigger a confirmation dialog.

#### Two Segments (SS:FF or MM:SS?)
04:12
Could mean:
- Seconds : Frames (4.48s at 25fps)
- Minutes : Seconds (252s)

#### Three Segments (MM:SS:FF or HH:MM:SS?)
02:30:15
Could mean:
- Minutes : Seconds : Frames
- Hours : Minutes : Seconds

The script uses intelligent heuristics:
- If the last segment exceeds the frame rate, it is interpreted as time units
- Otherwise, a clarification dialog is shown

**Best practice:** Always use full timecode format (`HH:MM:SS:FF`).

---

### Frame Rate Validation

Frame numbers are validated against the composition’s frame rate:
- 25fps comp → valid frames: 0–24
- 30fps comp → valid frames: 0–29

Invalid frame numbers:
- Trigger an error
- Revert to the last valid input

---

### Display Behavior

After entering timecode, the field converts to decimal seconds internally.

Example:
Input: 00:00:04:12
Display: 4.48

This ensures precision while remaining compatible with After Effects’ time system.

---

### Out-of-Bounds Times

Loop This! Wiggle allows time ranges beyond composition boundaries.

Example:
- Comp duration: `0s–10s`
- Allowed input: `-5s–15s`

Use cases:
- Pre-rendering loops with pre-roll
- Animations extending beyond visible timeline
- Modular loops for nested compositions

The script confirms out-of-bounds values and lets you keep them or clamp to comp range.
