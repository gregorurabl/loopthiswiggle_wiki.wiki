Multi-Property Mode processes multiple properties simultaneously with coordinated settings.
The Seed Mode and Time Offset controls determine how properties interact with each other.

<img width="456" height="286" alt="grafik" src="https://github.com/user-attachments/assets/39b94399-26d1-4478-b55a-182687360d85" />

## What is Multi-Property Mode?

Multi-Property Mode allows you to apply Loop This! Wiggle to **multiple properties simultaneously** with a single click. Instead of animating properties one by one, you can process dozens of properties across multiple layers in a batch operation.

**The core principle:** All properties receive the **same base settings** (amplitude, frequency, clamps, noise type), but you control how they **vary from each other** using Seed Mode and Time Offset.

## How It Works

**Behind the scenes:**

1. **Property Collection:** The script scans your selected layers and gathers all compatible properties (Position, Scale, Rotation, effect parameters, etc.)

2. **Base Settings Application:** Your UI settings (amplitude, frequency, clamps) are used as the template for all properties

3. **Variation Control:** Based on your chosen Seed Mode and Time Offset, each property gets slightly modified settings:
   - **Seed Mode:** Determines if properties move identically, differently, or somewhere in between
   - **Time Offset:** Staggers when each property's wiggle begins

4. **Batch Processing:** All properties are processed in one operation—expressions applied or keyframes baked

**The result:** Coordinated motion across multiple properties, from perfectly synchronized to completely independent, all controlled by two simple dropdowns.

## Step-by-Step Usage

### 1. Select Your Properties

**Option A - Explicit Selection:**
- Select multiple layers in timeline
- Select specific properties (Position, Scale, etc.) on each layer
- Script will use exactly what you selected

**Option B - Auto-Detection:**
- Select layers without selecting properties
- Script automatically finds Position, Scale, Rotation
- Also scans effect parameters (Blur, Color Correction, etc.)

**Tip:** Use Shift+Click to select multiple properties across layers quickly.

### 2. Enable Multi-Property Mode

- Check the **"Multi-Property Mode"** checkbox in the script panel
- The property list and additional options become visible

### 3. Refresh Property List

- Click **"Refresh Properties"** button
- Script scans your selection and displays found properties
- Each line shows: Layer Name > Property Name
- Properties marked "(auto)" were auto-detected

**Example output:**
```
Layer 1 > Position
Layer 1 > Scale
Layer 2 > Position (auto)
Layer 2 > Gaussian Blur > Blurriness
```

**What you see:**
- Total property count
- Number of incompatible properties (ignored automatically)

### 4. Configure Base Settings

Set your wiggle parameters as normal:
- Start/End times
- Amplitude per axis
- Clamps
- Frequency
- Noise type and octaves

**These settings apply to ALL properties as the base template.**

### 5. Choose Seed Mode

Select how properties should vary from each other:
- **Individual:** Each property unique (default)
- **Shared:** All properties identical
- **Sequential:** Similar patterns
- **Random:** Maximum variation

See "Seed Mode" section below for detailed explanations.

### 6. Choose Time Offset (Optional)

Select if/how wiggle start times should be staggered:
- **None:** All start at same time (default)
- **Layer Index × 0.1s:** Staggered by layer order
- **Random:** Slight random timing variation

See "Time Offset" section below for detailed explanations.

### 7. Generate or Bake

Click **"Generate Expression"** or **"Bake Keyframes"** as normal.

**What happens:**
- Script processes all properties in sequence
- Progress indicated by brief processing time
- All properties receive wiggle based on chosen modes
- Success message shows total properties processed

### 8. Review Results

**Check your properties:**
- Preview animation to verify motion
- Adjust settings if needed
- Regenerate with different Seed Mode/Time Offset
- Delete backup layers once satisfied

## Important Notes

**Property Selection:**
- Works across multiple layers
- Works with mixed property types (Position + Scale + Effects)
- Auto-detects properties if none explicitly selected
- Incompatible properties automatically skipped

**Performance:**
- Processing 10+ properties takes a few seconds
- Script shows confirmation for >10 properties
- Consider testing on fewer properties first

**Backup Behavior:**
- Creates ONE backup layer per affected layer
- Backup named with `_LTW_MULTI_BACKUP` suffix
- All affected properties saved in backup
- Can be deleted after verifying results

**Reproducibility:**
- Only **Shared** Seed Mode guarantees identical results on regeneration
- Individual/Sequential/Random use pseudo-randomness
- Note your Seed value if you need to recreate exact results

**When Multi-Property Mode is Best:**
- Animating multiple layers simultaneously
- Creating synchronized or coordinated motion
- Batch-processing effects across many layers
- Building complex animations quickly

**When to Use Single-Property Mode:**
- Fine-tuning individual properties
- Loading settings from existing expressions
- When you need precise control over each property
- Testing new settings before batch application

---

# Seed Mode – Movement Variation Control

<img width="183" height="116" alt="grafik" src="https://github.com/user-attachments/assets/b1249fc4-b5d7-4bb5-b11f-c0cca65aab8c" />


The **Seed** is the starting value for the random number generator.  
**Identical seed = identical movement pattern.**

---

### Individual (Default)
Layer 1 Position: Seed 1<br>
Layer 1 Rotation: Seed 2<br>
Layer 2 Position: Seed 3<br>
Layer 2 Rotation: Seed 4<br>

<img width="1774" height="601" alt="grafik" src="https://github.com/user-attachments/assets/4c195ec0-41ee-4fad-88dd-cf305fa448fd" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Individual Seeds without Time Offset.
<br>
<br>

- Each property receives a different seed *(Base Seed + Index)*
- **Result:** Every property moves completely differently
- **Use Case:** Maximum variation, organic-looking movements

---

### Shared
Layer 1 Position: Seed 1<br>
Layer 1 Rotation: Seed 1<br>
Layer 2 Position: Seed 1<br>
Layer 2 Rotation: Seed 1<br>

<img width="1775" height="599" alt="grafik" src="https://github.com/user-attachments/assets/af4d99ce-ffed-4bf7-903e-18b176543ce0" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Shared Seed with Layer Index x 0.1s Time Offset to showcase that all 4 layers are animated identically.
<br>
<br>

- All properties use the same seed
- **Result:** All properties move identically (scaled by amplitude)
- **Use Case:** Synchronized movements, unified “rhythm”
- **Note:** Only mode guaranteeing reproducible results

---

### Sequential
Layer 1 Position: Seed 1<br>
Layer 1 Rotation: Seed 101<br>
Layer 2 Position: Seed 201<br>
Layer 2 Rotation: Seed 301<br>

<img width="1768" height="597" alt="grafik" src="https://github.com/user-attachments/assets/e72542c1-b45e-4246-8a58-8283d850083a" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Sequential Seed without Time Offset.
<br>
<br>

- Seeds increment in steps of 100 *(Base Seed + Index × 100)*
- **Result:** Similar but recognizably different movements
- **Use Case:** Controlled variation with discernible patterns

---

### Random
Layer 1 Position: Seed 1 + random(0–10000)<br>
Layer 1 Rotation: Seed 1 + random(0–10000)<br>
Layer 2 Position: Seed 1 + random(0–10000)<br>
Layer 2 Rotation: Seed 1 + random(0–10000)<br>

<img width="1770" height="597" alt="grafik" src="https://github.com/user-attachments/assets/98d21746-4b0b-40c0-a39c-58d2a9c7a9aa" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Random Seed without Time Offset.
<br>
<br>

<img width="1770" height="603" alt="grafik" src="https://github.com/user-attachments/assets/50c4b120-2f84-4203-9e57-e4255f4ed910" />
Same Settings but another generation with Random Seed.
<br>
<br>

- Completely random seeds for each property
- **Result:** Maximum unpredictability
- **Use Case:** Chaotic, unstructured movements

---

## Time Offset – Layer Timing Control

<img width="183" height="116" alt="grafik" src="https://github.com/user-attachments/assets/80e2592f-d585-48bb-8685-45419f017613" />


### None (Default)<br>
Layer 1: Start 0s, End 10s<br>
Layer 2: Start 0s, End 10s<br>
Layer 3: Start 0s, End 10s<br>

<img width="1770" height="599" alt="grafik" src="https://github.com/user-attachments/assets/8af4e61f-ffa9-4861-8176-8247f60efb14" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Shared Seed without Time Offset.
<br>
<br>

- All layers start and end simultaneously
- **Result:** Synchronous animation of all elements

---

### Layer Index × 0.1s<br>
Layer 1 (Index 0): Start 0.0s, End 10.0s<br>
Layer 2 (Index 1): Start 0.1s, End 10.1s<br>
Layer 3 (Index 2): Start 0.2s, End 10.2s<br>


<img width="1775" height="599" alt="grafik" src="https://github.com/user-attachments/assets/af4d99ce-ffed-4bf7-903e-18b176543ce0" />
4 Random Walk wiggles additive baked on identical base curves with X=100, Y=100, 2 Wiggles/sec in Self Loop Mode from 0:00:02:00 to 0:00:07:00.
Shared Seed with Layer Index x 0.1s Time Offset.
<br>
<br>

- Each higher layer starts 0.1 seconds later
- **Result:** “Waterfall” effect, staggered animation
- **Use Case:** Sequential buildup, domino-like effects

---

### Random
Layer 1: Start -0.05s, End 9.95s<br>
Layer 2: Start +0.23s, End 10.23s<br>
Layer 3: Start -0.12s, End 9.88s<br>

- Random offset of ±0.25 seconds for each layer
- **Result:** Slightly offset but unpredictable starts
- **Use Case:** Organic, non-mechanical timing

---

## Practical Combinations

| Scenario | Seed Mode | Time Offset | Result |
|--------|-----------|-------------|--------|
| Synchronized groups (e.g., dancers) | Shared | None | Identical, simultaneous motion |
| Organic swarm (e.g., fish school) | Individual | Random | Unique motion with natural timing |
| Mechanical sequences (e.g., gears) | Sequential | Layer Index × 0.1s | Ordered, offset movement |
| Chaos / explosions (e.g., debris) | Random | Random | Maximum unpredictability |

---

## Workflow Tips

1. **Start Simple**  
   Begin with default settings (Individual / None)
2. **Preview First**  
   Use *Generate Expression* before baking
3. **Layer Order Matters**  
   Time offset is based on layer stack order
4. **Performance**  
   Preview with fewer properties, batch process later
5. **Reproducibility**  
   Note your seed value to recreate results