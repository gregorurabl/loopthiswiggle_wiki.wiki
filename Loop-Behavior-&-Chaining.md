This chapter explains how **Loop This! Wiggle** creates seamless animations and how to chain multiple animation blocks together.

## Understanding Loop Perfection
**Loop This! Wiggle** is designed to create mathematically perfect loops.  
The core feature is **Self-Loop mode**, which creates loops that return to their own starting value (T2), not composition start (T0).

The three factors that determine loop behavior:
1. Which Loop Behavior Mode you choose (Self-Loop / Chain / Comp Loop)
2. Whether you create one block or multiple blocks
3. Your Add Mode setting

---

## Single Block Animation (Perfect Loops)

**When:** You create one animation block using Self-Loop mode (default).

**Example:**
- Layer: Position property with no keyframes
- Animation: 0s to 10s, Seed 42, Self-Loop mode

**Result:**
- ✅ Pixel-perfect loop - Value at T3 returns to value at T2
- ✅ Seamless loop - Animation repeats infinitely without jumps
- ✅ Predictable behavior - Same seed always produces identical results
- ✅ Can be extracted - Works independently of comp boundaries

> Recommended approach for pure, self-contained loops.

---

## Multiple Block Animation (Chained Segments)

**When:** You create multiple animation blocks using Chain mode.

**Example:**
- Block 1: 0s to 5s, Seed 42, Chain Mode
- Block 2: 5s to 10s, Seed 99, Chain Mode

**Result:**
- ✅ Seamless transitions - Blocks connect smoothly at boundaries (5s)
- ✅ No jumps between blocks - Fade zones ensure continuity
- ⚠️ Loop precision affected - Fade zones modify the motion curve slightly

**Why this happens:**  
Each block uses fade-in/fade-out zones (first/last 5-15% of duration) to ensure smooth connections to the base curve. These fades are necessary to prevent jumps when seeds differ.

---

## The Role of Seed Values

### Identical Seeds
If all blocks use the same seed, transitions are seamless and each block loops perfectly within itself.

### Different Seeds
If blocks use different seeds, transitions are smooth but individual blocks may not loop perfectly due to fade zones.

**Example:**
- Block 1: 0-5s, Seed 42, Self-Loop Mode
- Block 2: 5-10s, Seed 42, Self-Loop Mode

**Result:** Seamless 10-second animation where both blocks loop individually.

---

## Loop Mode Impact on Chaining

**Self-Loop Mode (Default)**
- Best for: Self-contained loops anywhere in timeline
- Behavior: T3 returns to value at T2
- Use when: Extracting segments, nesting precomps, building reusable loops

**Chain Mode**
- Best for: Sequential segments that flow into each other
- Behavior: Each block fades from/to base curve
- Use when: Building animations that integrate with before/after keyframes

**Comp Loop Mode**
- Best for: Full-comp loops (T2=T0, T3=T1)
- Behavior: T3 returns to value at T0
- Use when: Time-remapped comps, full-duration loops

---

## Add Mode Considerations

**Add Mode OFF (Clean Slate)**
- Keyframes in T2-T3 range are deleted (with warning)
- Wiggle replaces existing motion
- Best for: Creating fresh animation from scratch

**Add Mode ON (Layering)**
- Existing keyframes preserved
- Wiggle adds on top mathematically
- Best for: Adding shake/tremor to existing animation

**Example - Layered Motion:**
1. Animate Position: 0-10s (base movement)
2. Apply wiggle: 3-7s, Self-Loop Mode, Add Mode ON
3. Result: Base movement continues + wiggle loops within 3-7s segment

---

## Seamless Time Continuation (Advanced)

When using identical seeds and settings, adjacent time ranges create mathematically continuous motion.

**Requirements:**
- Same seed across segments
- Same noise settings (type, octaves, frequency)
- Continuous time ranges (End₁ = Start₂)
- Use Bake Mode for best results

**Example:**
- Segment 1: Bake 0-5s, Seed 42, Self-Loop
- Segment 2: Bake 5-10s, Seed 42, Self-Loop
- Result: Motion at 5s is identical in both segments → perfect continuation

**Use Cases:**
- Modular loop building (intro, main, outro)
- Pre-comp workflows (nested compositions)
- Iterative animation (extend later without breaking existing parts)

---

# Best Practices

**For self-contained loops:**
- Use Self-Loop mode (default)
- Define T2 and T3 anywhere in timeline
- Perfect for extraction and nesting

**For sequential animations:**
- Use Chain Mode for smooth transitions
- Use identical seeds across segments
- Plan time ranges in advance

**For full-comp loops:**
- Use Comp Loop mode
- Ensure T2=T0 and T3=T1
- Perfect for time-remapping

**For nested motion:**
- Use Self-Loop Mode with Add Mode enabled
- Apply to properties with existing base animation
- Test with Expression Mode first

---

# Troubleshooting

**"My extracted segment doesn't loop perfectly"**
- Verify you used Self-Loop mode (not Comp Loop)
- Check that T2 and T3 match your extraction range
- Ensure single, uninterrupted block

**"Comp Loop doesn't work in nested precomp"**
- Comp Loop requires T2=T0 and T3=T1 of the comp
- For nested loops, use Self-Loop mode instead

**"Chained blocks don't match in style"**
- Use identical seeds for visual continuity
- Match frequency and amplitude between blocks
- Use same noise type (both Perlin or both Random Walk)

---

# Summary Table

| Goal                        | Mode       | Add Mode | T2/T3 Position        |
|------------------------------|------------|----------|----------------------|
| Extract looping segment      | Self-Loop  | OFF      | Anywhere             |
| Reusable precomp loop        | Self-Loop  | OFF      | Anywhere             |
| Shake on animation           | Self-Loop  | ON       | Anywhere             |
| Sequential segments          | Chain      | OFF      | Continuous           |
| Full-comp time remap         | Comp Loop  | OFF      | T2=T0, T3=T1         |
| Nested background            | Self-Loop  | OFF      | Anywhere             |