Loop This! Wiggle offers two fundamentally different approaches to generating random motion, each suited to different creative needs.

<img width="879" height="301" alt="grafik" src="https://github.com/user-attachments/assets/93b391b4-381b-4d9d-a2ef-70c8fc3ae23c" />

Baseline curve used to illustrate the differences below.

---

## Multi-Frequency (Perlin Noise)

### What It Is
Perlin noise is a procedural texture generation technique invented by Ken Perlin in 1982: https://en.wikipedia.org/wiki/Perlin_noise  
It creates smooth, natural-looking gradients by blending multiple frequencies of noise.

<img width="1767" height="598" alt="grafik" src="https://github.com/user-attachments/assets/ebecfe51-ccbe-46a4-ad84-26bbcbdf8dca" />
A Perlin Noise Style Wiggle with X=100, Y=100, 2 Wiggles/sec and 5 Octaves in Chain Mode from 0:00:02:00 to 0:00:07:00. Additive baked to the base curve above.

### How It Works
Think of layered ocean waves:
- Low frequency: large, slow waves
- Mid frequency: medium ripples
- High frequency: fine surface detail

The **Octaves slider (1–8)** controls how many layers are combined:
- **1–3**: Simple, broad movement
- **4–5**: Balanced, natural motion (recommended)
- **6–8**: Complex, turbulent motion

<img width="257" height="60" alt="grafik" src="https://github.com/user-attachments/assets/c32ef54e-6800-4b25-9939-b4364a2659ac" />

### Motion Character
Smooth, flowing, organic.  
Feels like natural phenomena such as floating leaves, drifting clouds, or underwater movement.

### When to Use
- Organic, lifelike animations
- Camera shake with realistic turbulence
- Natural object behavior

### Technical Note
Loop This! Wiggle uses **3D Perlin noise sampled along a circular path** to ensure perfect loops.  
Perlin noise has continuous derivatives, preventing sudden jumps between values.

---

### ⚠️ High Frequency Limitation

Perlin Noise is **not suitable for frequencies above 20 Hz**.

At high frequencies (50+ Hz), this results in:
- Loss of characteristic smoothness
- Reduced effective frequency output
- Visual artifacts from over-sampling

**Technical reason:**  
Perlin Noise uses a fixed spatial grid. When sampling speed exceeds grid resolution, interpolation smoothing dominates, acting as a low-pass filter.

**Recommendation:**  
For motion above 20 Hz, always use **AE-Style (Random Walk)** mode.

**UI Indicator:**  
The frequency field displays a warning when Perlin mode is selected with frequencies above 20 Hz.

<img width="156" height="98" alt="grafik" src="https://github.com/user-attachments/assets/6749dbcd-a813-4302-8280-8624cb724dea" />

---

## AE-Style (Random Walk)

### What It Is
A simplified algorithm mimicking After Effects’ native `wiggle()` expression.  
It generates control points using a **Linear Congruential Generator (LCG)** and interpolates them with **Catmull-Rom splines**.

<img width="1773" height="602" alt="grafik" src="https://github.com/user-attachments/assets/4c430562-eb96-4525-9ce9-e1509f715c7a" />
A Random Walk Style Wiggle with the same X=100, Y=100 and 2 Wiggles/sec in Chain Mode from 0:00:02:00 to 0:00:07:00. Additive baked to the base curve above.

### How It Works
- Random control points are generated at regular intervals
- Points are connected using smooth Catmull-Rom interpolation
- Produces clean, predictable wiggle motion

Notes:
- Single-frequency only
- Octaves slider has no effect

### Motion Character
Clean, mechanical, predictable.  
Feels like traditional keyframe animation with randomized values.

### When to Use
- Matching AE’s native wiggle behavior
- UI and graphic design animations
- Lottie or web exports
- Situations requiring minimal expression complexity

### Technical Note
- LCG ensures identical results for the same seed
- Catmull-Rom interpolation provides C1-continuous curves (continuous velocity)

---

## Choosing Between Noise Types

| Aspect | Multi-Frequency (Perlin) | AE-Style (Random Walk) |
|------|---------------------------|------------------------|
| Complexity | Multi-layered, rich detail | Single-layer, clean |
| Motion Feel | Organic, natural, turbulent | Mechanical, predictable |
| Octaves Control | Yes (1–8) | No effect |
| Performance | Slightly more complex | Faster evaluation |
| Best For | Nature, cameras, particles | UI, graphics, traditional effects |
| Matches AE `wiggle()` | No | Yes |

---

## Frequency Recommendations

Different noise types have different **frequency stability ranges**. Choosing the right mode for your frequency ensures optimal results.

### Recommended Ranges

#### Multi-Frequency (Perlin Noise)
**Stable range:** Up to **~20 Hz**  
**Warning above:** 20 Hz

**Why the limit?**  
Perlin noise uses a spatial grid structure. At high frequencies, the sampling rate exceeds the grid resolution, causing the characteristic smoothness to break down.

**What happens above 20 Hz:**
- Loss of organic feel
- Reduced effective frequency
- Visual artifacts

**UI Indicator:**  
When Perlin mode is selected and frequency exceeds 20 Hz, an orange **"WARNING!"** appears next to the frequency field.

---

#### AE-Style (Random Walk)
**Stable range:** Up to **~80 Hz**  
**Warning above:** 80 Hz

**Why this is higher:**  
Random Walk uses linear interpolation between control points, which handles high frequencies more gracefully than Perlin's grid-based approach.

**What happens above 80 Hz:**
- Mathematical instability
- Unpredictable motion
- Potential crashes or NaN values

---

### Frequency Guidelines

| **Frequency Range** | **Recommended Mode** | **Typical Use** |
|---------------------|----------------------|-----------------|
| 0.1 - 5 Hz | Either mode | Slow drift, floating |
| 5 - 20 Hz | Either mode | Standard wiggle, shake |
| 20 - 80 Hz | **Random Walk only** | Fast jitter, vibration |
| 80+ Hz | **Not recommended** | Technical limitation |

---

### Practical Examples

**Slow floating (2 Hz):**  
✅ Perlin (organic)  
✅ Random Walk (clean)  
→ Use Perlin for natural feel

**Camera shake (10 Hz):**  
✅ Perlin (turbulent)  
✅ Random Walk (mechanical)  
→ Choose based on style preference

**Fast vibration (50 Hz):**  
❌ Perlin (unstable above 20 Hz)  
✅ Random Walk (stable)  
→ **Use Random Walk**

**Extreme jitter (100 Hz):**  
❌ Perlin (breaks down)  
❌ Random Walk (unstable above 80 Hz)  
→ **Not recommended, reduce frequency**

---

### The Warning System

**When you enter a frequency that exceeds the recommended range:**

1. **Perlin mode + >20 Hz:**  
   Orange "WARNING!" text appears next to frequency field  
   Tooltip: "Perlin mode not recommended above 20 Hz. Consider Random Walk."

2. **Random Walk mode + >80 Hz:**  
   Confirmation dialog appears when generating:  
   "WARNING: Random Walk mode with [X] Hz. Random Walk is unstable above 80 Hz. Continue anyway?"

**You can override warnings**, but results may be unpredictable.

---

### Best Practices

**Always check your frequency:**
- Start with low frequencies (2-10 Hz) for natural motion
- Test with Expression mode before baking
- Switch to Random Walk if you need >20 Hz

**When switching modes due to frequency:**
- Keep all other settings identical (amplitude, seed, etc.)
- Preview both modes to compare results
- Perlin → Random Walk maintains similar motion character

**For extreme frequencies (>80 Hz):**
- Consider if you really need that much speed
- Test thoroughly before baking
- Have backup layers ready

---

### Technical Note on Noise Types

**Why these limits exist:**

- **Perlin:** Grid-based noise with fixed spatial resolution
- **Random Walk:** Control points + interpolation

Higher frequencies mean faster time-based sampling. Perlin's grid can't keep up beyond 20 Hz, while Random Walk's simpler math works until 80 Hz.

**This is a fundamental mathematical limitation, not a software bug.**

---

### Summary

- **0-20 Hz:** Use either mode (choose by style)
- **20-80 Hz:** Use Random Walk only
- **80+ Hz:** Reduce frequency or accept instability
- **Watch for orange WARNING! indicator**
- **Test before baking at high frequencies**

---

## Quick Decision

- Want it to feel **alive and organic**? → **Multi-Frequency (Perlin)**
- Want it to feel **clean and controlled**? → **AE-Style (Random Walk)**

---

### Technical Note

Both noise systems are **time-based**, not keyframe-based.  
The value at time `t` depends only on `t` and the seed—not on neighboring keyframes.

Same seed + same time = same value, always.
