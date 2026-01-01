### 1. Select Your Property (or Multiple Properties)
Choose any numeric keyframeable property in the timeline.

Examples include:
- **Transform properties**: Position, Scale, Rotation, Opacity, Anchor Point
- **Effect controls**: Gaussian Blur Blurriness, Color Balance RGB, Lens Distortion Amount
- **Shape layers**: Rectangle Size, Ellipse Position, Stroke Width
- **Masks**: Mask Feather, Mask Expansion
- **Text animators**: Position, Scale, Rotation, Tracking, Character Offset
- **Puppet Tool**: Pin positions, Mesh deformations
- **3rd-party plugins**: Any numeric parameter that accepts keyframes

Notes:
- As long as the property accepts numeric values (not colors, text strings, or paths), Loop This! Wiggle can animate it.
- Multiple properties across layers can be selected and processed in a single pass.

### 2. Open the Loop This! Wiggle Dockable Panel
Fully ScriptUI-based and dockable inside the AE interface.

### 3. Set Start / End Times
Loop This! Wiggle offers multiple ways to define your animation's time range:

#### Manual Input
Type times directly into the Start and End fields:
- **Decimal seconds:** `4.5` (4.5 seconds)
- **Timecode:** `00:00:04:12` (4 seconds + 12 frames)

See "Timecode Support" chapter for detailed format information.

Additional behavior:
- Timecode is validated against the comp's frame rate
- Ambiguous formats (e.g., `04:12`) trigger a clarification dialog
- Times can be set beyond composition bounds
---

#### Quick Buttons

**Composition-Based Buttons:**
- **Comp In:** Sets Start time to composition start (usually 0s)
- **Comp Out:** Sets End time to composition end
- **Full Comp:** Sets both Start and End to span entire composition
- **Refresh Comp:** Updates time range if composition settings changed

**Playhead-Based Buttons:**
- **Set In:** Sets Start time to **current playhead position**
- **Set Out:** Sets End time to **current playhead position**

---

#### Using Playhead Buttons

**Workflow:**

1. **Move playhead** to desired start position in timeline
2. Click **"Set In"** button
3. Start field updates to current playhead time

4. **Move playhead** to desired end position
5. Click **"Set Out"** button
6. End field updates to current playhead time

**Use Cases:**
- **Precise timing:** Scrub to exact frame, then set
- **Visual reference:** See animation context while setting times
- **Quick adjustments:** Fine-tune range by moving playhead

**Example:**

You want wiggle from frame 100 to frame 200:
1. Scrub timeline to frame 100
2. Click "Set In" (Start = 4.00s at 25fps)
3. Scrub timeline to frame 200
4. Click "Set Out" (End = 8.00s at 25fps)

---

#### Button Comparison

| **Button** | **Source** | **When to Use** |
|------------|------------|-----------------|
| Comp In | Composition start | Quick full-comp setup |
| Comp Out | Composition end | Quick full-comp setup |
| Full Comp | Both boundaries | Fastest full-comp setup |
| **Set In** | **Playhead position** | **Precise visual timing** |
| **Set Out** | **Playhead position** | **Precise visual timing** |
| Refresh Comp | Updated comp info | After changing comp settings |

---

#### Validation

All buttons respect the same validation rules:
- Times can extend beyond composition boundaries (with confirmation)
- Start must be less than End
- Timecode validated against composition frame rate

**Tip:** Use "Set In/Out" for precision, "Comp In/Out" for speed.

---

### 4. Enter Frequency and Amplitude for X, Y, Z
- Independent control per axis
- Any axis can be disabled entirely
- Frequency controls wiggles per second (higher = faster motion)

### 5. Apply Clamps (Optional)
- Define min/max values per axis
- Prevents unwanted drift

Common use cases:
- Keep Scale within safe bounds
- Rotation within a natural range
- Position inside the frame

### 6. Choose Your Noise Type
- **Multi-Frequency (Perlin)**: Organic, layered motion
- **AE-Style (Random Walk)**: Clean, single-frequency wiggle
- **Octaves slider (1–8)**: Controls motion complexity (Perlin only)

### 7. Input a Seed Value
- Same seed = same animation every time
- Guarantees identical results between baked keyframes and live expressions

### 8. Choose Loop Mode

#### Chain
Wiggle fades in from the base animation at the start and fades back to the base animation at the end.  
Ideal for adding temporary wiggle segments that connect smoothly to existing motion.

#### Self-Loop (Default)
The wiggle loops back to its own starting value.  
Creates a perfectly repeating wiggle segment that can sit on top of ongoing base animation.

#### Comp Loop
The wiggle returns to the property value at composition start.  
Designed for animations that must loop seamlessly when the entire composition repeats.

### 9. Choose Expression or Bake Mode
- **Expression**: Real-time calculation inside AE
- **Bake**: Keyframes generated via the same engine, guaranteeing identical results

Bake Mode is ideal for creating seamless animation chains across multiple time segments.

### 10. Choose Additive or Clean Baking (Bake Mode Only)
- **Additive**: Wiggle layered on top of existing keyframes
- **Clean**: Applies wiggle to a cleared property timeline

### 11. Generate Loopable Animation
Click the button and Loop This! Wiggle outputs a seamless, deterministic loop.