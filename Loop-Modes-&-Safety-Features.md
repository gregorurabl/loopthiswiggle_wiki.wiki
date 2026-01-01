Loop This! Wiggle offers three different ways to control how your animation loops.  
The default mode creates self-contained loops that can exist anywhere in your timeline.


<img width="879" height="301" alt="grafik" src="https://github.com/user-attachments/assets/93b391b4-381b-4d9d-a2ef-70c8fc3ae23c" />

Baseline curve used to illustrate the differences below.

## Timeline Reference: T0, T1, T2, T3

To understand Loop Modes, you need to know these timeline markers:

- **T0** = Composition Start (automatic reference, usually 0s)
- **T1** = Composition End (T0 + comp duration)
- **T2** = Wiggle Start (your **Start** input in the UI)
- **T3** = Wiggle End (your **End** input in the UI)

### Timeline Flow
<img width="726" height="175" alt="grafik" src="https://github.com/user-attachments/assets/bf2a653a-b855-44f8-aa8d-74cb07cb6a01" />

## Key Insight

- **Self-Loop (Default)**: T3 returns to wiggle value at T2  
- **Chain Mode**: T2 / T3 fade to base curve  
- **Comp Loop**: T3 returns to property value at T0 (requires T2 = T0, T3 = T1)

---

## The Three Modes

### Self-Loop (Default – Core Feature)

#### What it does
The wiggle value at the **END** returns to the wiggle value at the **START**.  
This creates a perfect loop within the wiggle itself, independent of composition boundaries.

<img width="1770" height="604" alt="grafik" src="https://github.com/user-attachments/assets/6d1c67bb-89c5-4fef-9e51-63b087b52a3e" />

A Random Walk Style Wiggle with X=100, Y=100 and 2 Wiggles/sec in Self-Loop Mode from 0:00:02:00 to 0:00:07:00. Additive baked to the base curve above.

**Value flow**  
value@T2 → wiggle → value@T2 (returns to its own beginning)

#### Why this is the default
This is the core philosophy of Loop This! Wiggle. You can create a looping segment anywhere in your timeline (T2 to T3), extract it, nest it, or repeat it—without depending on composition start/end times.

#### When to use
- Extracting a looping segment from a larger animation
- Creating reusable looping elements in precomps
- Building nested loops on top of base animation
- Anytime you want a self-contained loop that works independently

#### Example
You have a 60-second animation. You want seconds 20–25 to loop perfectly.

- Set **Start = 20s**
- Set **End = 25s**
- Use **Self-Loop mode**

That 5-second segment now loops perfectly on its own, regardless of what happens before or after.

**Visual:**  
<img width="727" height="174" alt="grafik" src="https://github.com/user-attachments/assets/dd830675-838f-4fbc-94f7-61ef505fa1fa" />

---

### Chain (For Sequential Segments)

#### What it does
Your wiggle smoothly fades in from your property's base curve at the start, and fades out back to the base curve at the end.

<img width="1770" height="603" alt="grafik" src="https://github.com/user-attachments/assets/efb15ee5-52e4-4a07-9bb4-eef9c90865c5" />
A Random Walk Style Wiggle with X=100, Y=100 and 2 Wiggles/sec in Chain Mode from 0:00:02:00 to 0:00:07:00. Additive baked to the base curve above.



**Value flow**  
base_value → wiggle → base_value

#### When to use
- Sequential animations that chain together
- Adding wiggle segments to existing motion
- Building modular animation blocks that flow smoothly
- When you want smooth integration with before/after keyframes

#### Example
A character walks:
- Base animation: **0–3s**
- Wiggle segment: **3–5s**
- Base animation continues: **5–8s**

Chain Mode ensures smooth transitions at 3s and 5s.

**Visual:**  
<img width="722" height="177" alt="grafik" src="https://github.com/user-attachments/assets/ab22f1c5-2a64-49e4-aeff-5a350cfee1e9" />

---

### Comp Loop (For Full-Composition Cycles)

#### What it does
The wiggle value at the **END** returns to the property's value at composition start (**T0**).

<img width="1772" height="606" alt="grafik" src="https://github.com/user-attachments/assets/f78ea94a-173f-4409-a4f6-55c9b052493b" />
A Random Walk Style Wiggle with X=100, Y=100 and 2 Wiggles/sec in Comp Loop Mode from 0:00:02:00 to 0:00:07:00. Additive baked to the base curve above.

Designed for animations where:
- **T2 = T0**
- **T3 = T1** (full composition duration)

**Value flow**  
value@T0 → wiggle → value@T0

#### When to use
- Looping background animations spanning the full comp
- Cyclic camera movements across entire comp duration
- When your animation *is* the comp (no before/after segments)
- Exporting comps that will be time-remapped or repeated

#### Example
A logo floats with wiggle motion from **0s–10s** (full comp duration).  
Time remapping is enabled on the comp. The animation loops perfectly when repeated.

**Visual:**  
<img width="726" height="173" alt="grafik" src="https://github.com/user-attachments/assets/c6d55daa-2c9f-4da2-bf80-fa9b3c5a105b" />


---

## Self-Loop vs Comp Loop – The Critical Difference

### Self-Loop (T2 to T3)

- Loop segment can be anywhere in the timeline
- T2 and T3 define the loop boundaries
- Independent of composition start/end
- Perfect for extraction and nesting

**Example**  
60s animation, loop seconds 20–25:

- Start = 20s
- End = 25s
- Mode = Self-Loop

That 5-second segment loops perfectly on its own.

---

### Comp Loop (T0 to T1)

- Loop segment must span the entire comp
- Requires T2 = T0 and T3 = T1
- Designed for full-comp loops
- Perfect for time-remapped comps

**Example**  
10s comp, entire animation should loop:

- Start = 0s
- End = 10s
- Mode = Comp Loop

The entire comp loops when repeated.

---

## Self-Loop: The Precomp Extraction Workflow

### Scenario: Extract Looping Segment from Long Animation

#### Setup
You animated a character for 60 seconds.  
At seconds 20–25, the character performs a “thinking” gesture you want to loop indefinitely.

#### Workflow
1. Create a precomp of the full animation (60s comp)
2. In the precomp, select the property (e.g., Head Position)
3. Set **Start = 20s**, **End = 25s**
4. Use **Self-Loop mode** (default)
5. Generate Expression or Bake
6. Duplicate the precomp and name it `Thinking_Loop`
7. In `Thinking_Loop`, delete frames **0–20** and **25–60**
8. Set comp duration to **5s** (25s − 20s)
9. Adjust layer in/out points accordingly

#### Result
You now have a standalone 5-second comp that loops perfectly.  
The wiggle returns to its own starting value (T2), not to composition start (T0).

#### Why Comp Loop Wouldn’t Work
Comp Loop would return to the value at second 0 (start of the 60s animation), not to second 20.  
This would cause a visible jump.

---

## Scenario: Nested Looping Elements

### Setup
You are building a scene with a looping background element (floating particle) nested in a larger composition.

### Workflow
1. Create precomp **`FloatingParticle`** (8s duration)
2. Animate particle Position from 0–8s using **Self-Loop mode**
3. Nest the precomp into the main comp (60s duration)
4. Enable time remapping on the precomp layer
5. Set speed to loop the 8s segment

### Result
The particle loops seamlessly within its own 8-second timeframe, while the main comp continues its 60-second animation.

### Why Self-Loop Is Essential
The particle’s loop (T2 = 0s, T3 = 8s) is independent of the main comp timeline.  
Comp Loop would fail because the main comp is 60s, not 8s.

---

## Choosing the Right Mode

| Your Goal | Use This Mode | Why |
|---------|---------------|-----|
| Extract looping segment from animation | Self-Loop | Loop within T2–T3, independent |
| Create reusable looping precomp | Self-Loop | Self-contained loop |
| Add shake on animated property | Self-Loop + Add Mode | Nested loop on base animation |
| Sequential animation segments | Chain | Smooth transitions |
| Full-comp loop (time remapping) | Comp Loop | Returns to T0 |
| Nested background elements | Self-Loop | Independent timeframe |

---

**When in doubt:** use **Self-Loop (default)**.  
It’s the most flexible option and works for **90% of use cases**.

## Best Practices

### For Self-Contained Loops
- Use **Self-Loop mode** (default)
- Define **T2** and **T3** anywhere in the timeline
- Perfect for extraction and nesting

### For Full-Comp Loops
- Use **Comp Loop mode**
- Requires **T2 = T0** and **T3 = T1**
- Best for time-remapped comps

### For Sequential Segments
- Use **Chain Mode**
- Smooth transitions between blocks
- Works with any T2 / T3 values

### For Nested Motion
- Use **Self-Loop Mode** with **Add Mode** enabled
- Apply to properties with existing base animation
- Test with **Expression Mode** first

---

## Important Notes

### Self-Loop Is *Not* the Same as Comp Loop
- **Self-Loop**: Loops within **T2–T3** (anywhere in timeline)
- **Comp Loop**: Loops across **T0–T1** (full comp duration)

### Time Ranges Beyond Comp
You can set **T2** and **T3** outside composition bounds.  
This is useful for pre-roll animations or extended nested comps.

### Fade Zones
All modes use smooth fade-in / fade-out at boundaries (first and last **5–15%** of duration).  
This ensures seamless transitions.

### Add Mode + Self-Loop
This combination creates **nested loops** (wiggle loops on top of base animation).  
Perfect for shake on animated objects.