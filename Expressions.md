
# Expression Portability

Loop This! Wiggle expressions are **dimension-agnostic** and can be copied between property types without modification.

### How It Works

The expression detects the target property’s dimensionality automatically:

- **1D**: Rotation, Opacity, Blur → X-axis only
- **2D**: Position, Scale → X and Y
- **3D**: 3D Position, Scale → X, Y, Z

---

### Copy / Paste Between Property Types

**Scenario**  
You create a Position wiggle (2D) and want the same motion on Rotation (1D) and 3D Scale (3D).

**Workflow**
1. Select Position property with expression
2. Copy (`Ctrl/Cmd + C`)
3. Paste onto Rotation (`Ctrl/Cmd + V`)
4. Paste onto 3D Scale

**Result**
- Position (2D): X + Y wiggle
- Rotation (1D): X-axis amplitude only
- 3D Scale (3D): X, Y, Z wiggle

---

### Practical Examples

**Camera Shake → Lens Distortion**
- Camera Position (3D) → Lens Distortion Amount (1D)
- Result: Synchronized camera motion and lens distortion

**Shape Size → Stroke Width**
- Rectangle Size (2D) → Stroke Width (1D)
- Result: Pulsing shape with matching stroke thickness

**Text Position → Character Offset**
- Text Position (2D) → Character Offset (1D)
- Result: Bouncy text with jittery spacing

---

# Axis Mapping

## What Happens When You Copy Between Different Dimensions

**From 2D/3D to 1D (e.g., Position → Rotation):**
When you copy a multi-axis expression to a single-axis property, only the **X amplitude** is used. Y and Z are ignored.

**Example:**
- Position expression: X=100px, Y=50px
- Copy to Rotation (1D)
- Result: Rotation wiggles with amplitude 100° (only X is used)

**From 1D to 2D/3D (e.g., Rotation → Position):**
When you copy a single-axis expression to a multi-axis property, the **X amplitude applies to all axes equally**.

**Example:**
- Rotation expression: X=45°
- Copy to Position (2D)
- Result: Both X and Y wiggle with amplitude 45px

**To differentiate axes after copying:**
- Manually edit the expression's amplitude values (`ax`, `ay`, `az`)
- Or regenerate with the UI to set different values per axis

**Key Point:** The expression adapts automatically, but uses the simplest mapping. You may need to adjust amplitudes afterward for the exact motion you want.

---

### Cross-Property Seed Consistency

Using the same seed keeps motion synchronized across properties:
- Position (seed 42)
- Rotation (seed 42)
- Scale (seed 42)

All move in rhythmic harmony.  
Change a seed to intentionally desynchronize.

---

### Limitations

Not supported:
- Color properties (RGBA)
- Text **Source Text** (string-based)
- Dropdown menus and checkboxes (boolean / index values)

Supported:
- All numeric properties  
  (Sliders, angles, percentages, positions, sizes, intensities)
## Universal Property Compatibility

If it has a stopwatch icon next to it **and is a numeric property**, Loop This! Wiggle can animate it.

Below are examples (but not limitations) of supported properties.

---

## Transform Properties

- **Position** (2D / 3D)
- **Anchor Point** (2D / 3D)
- **Scale** (2D / 3D)
- **Rotation**  
  - 1D Rotation  
  - X / Y / Z Rotation (3D layers)
- **Opacity** (1D)

---

## Effect Controls

### Built-in Effects

- **Gaussian Blur** → Blurriness
- **Fast Blur** → Blurriness
- **Color Balance** → RGB Levels
- **Curves** → Input / Output White & Black
- **Lens Distortion** → Curvature, Field of View
- **Transform Effect** → Position, Scale, Rotation
- **Any numeric slider or angle control**

---

### 3rd-Party Plugins

Loop This! Wiggle works with **any plugin exposing numeric parameters**:

- **Trapcode Particular** → Particle velocities, sizes, lifespans
- **Red Giant Universe** → Transition amounts, distortion levels
- **Boris FX** → Effect intensities, positions
- **Native Instruments** → Parameter knobs
- **Custom plugins** → Any keyframeable numeric control

---

## Shape Layers

- Rectangle Size
- Rectangle Roundness
- Ellipse Position
- Ellipse Size
- Polystar Points
- Polystar Rotation
- Stroke Width
- Stroke Opacity
- Fill Opacity
- Path Trim Start / End

---

## Masks

- Mask Path *(animates vertices – advanced usage)*
- Mask Feather
- Mask Opacity
- Mask Expansion

---

## Text Animators

- Position
- Scale
- Rotation
- Tracking
- Line Spacing
- Character Offset
- Character Value *(numeric properties only)*
- Fill Opacity
- Stroke Opacity
- Stroke Width

---

## Puppet Tool

- **Pin Positions (2D)**  
  Loop This! Wiggle was tested extensively with Puppet Pins
- Mesh deformations
- Starch amounts

### Example Use Case
Animate a character’s face with 10 Puppet Pins, each with subtle wiggle motion.

- **Multi-Property Mode + Shared Seed** → Synchronized movement  
- **Individual Seed** → Organic variation

---

## Audio Keyframes

- Left / Right Channel levels (1D)
- Slider Control values (1D)

---

## Camera Properties

- Point of Interest (3D)
- Position (3D)
- Zoom (1D)
- Depth of Field Focus Distance (1D)
- Aperture (1D)

---

## Light Properties

- Position (3D)
- Point of Interest (3D)
- Intensity (1D)
- Cone Angle (1D)
- Cone Feather (1D)

---

## Compatibility Notes

### ✅ Works With

- All numeric properties (integers, floats, angles, percentages)
- 1D, 2D, and 3D properties
- Properties with or without units (pixels, degrees, percentages)
- Nested property groups (effects within effects)
- Third-party plugin parameters

### ❌ Does Not Work With

- Text strings (Source Text, Comments)
- Color properties (Fill Color, Stroke Color)  
  *(4D RGBA, not standard 1D/2D/3D)*
- Dropdown selections (Layer Index, Blending Mode)
- Checkboxes (Effect On / Off toggles)
- Path data (Mask Path vertices – requires special handling)

---

## Property Auto-Detection

When you click **Generate Expression** or **Bake Keyframes** without explicitly selecting properties, Loop This! Wiggle automatically scans for:

1. Selected properties in the timeline *(highest priority)*
2. Common transform properties (Position, Scale, Rotation)
3. Effect properties *(scans up to 4 levels deep in effect groups)*

### This means you can:

- Select a layer  
- Click **Generate Expression**  
- The script finds Position / Scale / Rotation automatically

**Or:**

- Select a layer with multiple effects applied
- Enable **Multi-Property Mode**
- Click **Refresh Properties**
- The script finds all compatible effect parameters

---

## Load from Expression Feature

The **Load from Expression** button reads settings from existing Loop This! Wiggle expressions, allowing you to:

- Continue editing a previously generated wiggle
- Copy settings from one property to another
- Batch-apply identical settings across multiple properties

---

### How It Works

1. Select property/properties with Loop This! Wiggle expressions
2. Click **Load from Expression**
3. Script behavior depends on selection:

#### Single Property
- Settings load automatically into the UI
- All parameters update:
  - Time
  - Amplitude
  - Clamps
  - Seed
  - Noise type
  - Octaves

#### Multiple Properties with Identical Expressions
- Settings load automatically
- Confirmation message:  
  *“Loaded shared settings from N identical expressions”*

#### Multiple Properties with Different Expressions
- Dialog asks: *Load from first property?*
  - **OK** → Load from first property
  - **Cancel** → Abort operation

---

### Loaded Parameters

The parser extracts:

- ✅ Start / End times *(converted to composition time)*
- ✅ Frequency
- ✅ Amplitude per axis (X, Y, Z)
- ✅ Clamp ranges per axis
- ✅ Seed value
- ✅ Noise type (Multi-Frequency or AE-Style)
- ✅ Octaves *(Perlin mode only)*
- ✅ Enabled axes *(detected from non-zero amplitudes)*

---

### Limitations

The parser **cannot** recover:

- **Disabled axes**: Any axis that was disabled (checkbox unchecked) during expression generation is stored as `0` in the expression code. This applies regardless of whether the axis had a value before being disabled. The parser cannot distinguish between intentional zero amplitude and a disabled axis.

- **Loop Mode**: The `loopMode` parameter is extracted from the expression, but if you're loading settings to apply to **new properties**, you'll need to manually set the Loop Mode dropdown to match.

- **Add Mode state**: Baking-only setting, not stored in expression.

- **Prompts & Backup checkbox**: UI-only setting, not stored in expression.

- **Multi-Property settings**: Seed mode, time offset mode (only relevant in Multi-Property Mode).

**Workaround for disabled axes:**  
After loading, manually uncheck axes that should remain static. The parser assumes all non-zero amplitudes indicate enabled axes, but cannot detect disabled axes stored as zero.

# Seed Mode – Movement Variation Control

The **Seed** is the starting value for the random number generator.  
**Identical seed = identical movement pattern.**

---

### Individual (Default)
Layer 1 Position: Seed 1
Layer 1 Rotation: Seed 2
Layer 2 Position: Seed 3
Layer 2 Rotation: Seed 4


- Each property receives a different seed *(Base Seed + Index)*
- **Result:** Every property moves completely differently
- **Use Case:** Maximum variation, organic-looking movements

---

### Shared
Layer 1 Position: Seed 1
Layer 1 Rotation: Seed 1
Layer 2 Position: Seed 1
Layer 2 Rotation: Seed 1


- All properties use the same seed
- **Result:** All properties move identically (scaled by amplitude)
- **Use Case:** Synchronized movements, unified “rhythm”
- **Note:** Only mode guaranteeing reproducible results

---

### Sequential
Layer 1 Position: Seed 1
Layer 1 Rotation: Seed 101
Layer 2 Position: Seed 201
Layer 2 Rotation: Seed 301


- Seeds increment in steps of 100 *(Base Seed + Index × 100)*
- **Result:** Similar but recognizably different movements
- **Use Case:** Controlled variation with discernible patterns

---

### Random
Layer 1 Position: Seed 1 + random(0–10000)
Layer 1 Rotation: Seed 1 + random(0–10000)
Layer 2 Position: Seed 1 + random(0–10000)
Layer 2 Rotation: Seed 1 + random(0–10000)

- Completely random seeds for each property
- **Result:** Maximum unpredictability
- **Use Case:** Chaotic, unstructured movements

---

## Time Offset – Layer Timing Control

### None (Default)
Layer 1: Start 0s, End 10s
Layer 2: Start 0s, End 10s
Layer 3: Start 0s, End 10s


- All layers start and end simultaneously
- **Result:** Synchronous animation of all elements

---

### Layer Index × 0.1s
Layer 1 (Index 0): Start 0.0s, End 10.0s
Layer 2 (Index 1): Start 0.1s, End 10.1s
Layer 3 (Index 2): Start 0.2s, End 10.2s


- Each higher layer starts 0.1 seconds later
- **Result:** “Waterfall” effect, staggered animation
- **Use Case:** Sequential buildup, domino-like effects

---

### Random
Layer 1: Start -0.05s, End 9.95s
Layer 2: Start +0.23s, End 10.23s
Layer 3: Start -0.12s, End 9.88s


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

---

## Manual Expression Editing

After generating an expression, you can manually edit animation parameters directly in After Effects’ **Expression Editor** without regenerating.

---

### Editable Parameters Section

```javascript
// ===== USER EDITABLE VARIABLES =====
var t0=4.200000;          // Start Time
var t1=7.200000;          // End Time
var freq=10.000000;       // Frequency (wiggles per second)
var ax=5.000000;          // X Amplitude
var ay=5.000000;          // Y Amplitude
var az=0.000000;          // Z Amplitude
var cminX=-50.000000;     // X Clamp Min
var cmaxX=50.000000;      // X Clamp Max
var cminY=-30.000000;     // Y Clamp Min
var cmaxY=30.000000;      // Y Clamp Max
var cminZ=-30.000000;     // Z Clamp Min
var cmaxZ=30.000000;      // Z Clamp Max
var seed=25717;           // Random Seed
var octaves=5;            // Octaves (Perlin mode only)
var mode=0;               // 0=Perlin, 1=Random Walk
var fps=25.00;            // Frame Rate
// ==================================
```

Editable Parameters Reference
=============================

**Time Range**  
- `t0` – Start time (in seconds, relative to composition start)  
- `t1` – End time (in seconds, relative to composition start)  

**Animation Intensity**  
- `ax` – X-axis amplitude (horizontal movement range)  
- `ay` – Y-axis amplitude (vertical movement range)  
- `az` – Z-axis amplitude (depth movement range, 3D properties only)  

**Movement Constraints**  
- `cminX` / `cmaxX` – Minimum / maximum X-axis offset limits  
- `cminY` / `cmaxY` – Minimum / maximum Y-axis offset limits  
- `cminZ` / `cmaxZ` – Minimum / maximum Z-axis offset limits  

**Motion Character**  
- `freq` – Frequency (number of wiggles per second)  
- `seed` – Random seed (change for different motion patterns)  
- `mode` – Noise algorithm (0 = Multi-Frequency/Perlin, 1 = AE-Style/Random Walk)  
- `octaves` – Detail level for Perlin noise (1-8, ignored in mode=1)  

**Technical**  
- `fps` – Composition frame rate (used for loop calculations)  

**Loop Behavior:**
- `loopMode` -- Loop behavior mode:
  - `0` = Chain Mode (fades to base curve)
  - `1` = Self-Loop Mode (returns to T2, **default**)
  - `2` = Comp Loop Mode (returns to T0)

**Common Edits:**

```javascript
// Switch from Self-Loop to Chain:
var loopMode=1; → var loopMode=0;

// Switch to Comp Loop:
var loopMode=1; → var loopMode=2;

// Try Self-Loop after using Chain:
var loopMode=0; → var loopMode=1;
```

**Important:** Changing `loopMode` affects how the animation loops. See "Loop Behavior Modes" chapter for detailed explanations.

Editing Best Practices
----------------------

**Quick Tweaks:**  
- Adjust `freq` to speed up or slow down the wiggle  
- Change `seed` to try different motion patterns  
- Modify amplitude values (`ax`, `ay`, `az`) to scale movement intensity  
- Fine-tune time range (`t0`, `t1`) to shift or extend animation  

**Algorithm Switching:**
```javascript
// Switch from Perlin to Random Walk:
var mode=0;  →  var mode=1;

// Switch back and increase detail:
var mode=1;       →  var mode=0;
var octaves=5;    →  var octaves=7;
```

**Common Edits:**
```javascript
// Make wiggle twice as fast:
var freq=10.000000;  →  var freq=20.000000;

// Reduce horizontal movement by half:
var ax=50.000000;  →  var ax=25.000000;

// Try completely different motion:
var seed=12345;  →  var seed=99999;

// Increase Perlin complexity:
var octaves=3;  →  var octaves=6;
```

# Regenerating vs. Manual Editing

## When to Edit Manually
- Small parameter adjustments
- Testing different seeds or frequencies
- Fine-tuning amplitude or clamp values
- Experimenting with octaves or noise mode

## When to Regenerate
- Major structural changes (time range shifts across multiple properties)
- Switching between 1D / 2D / 3D properties
- Enabling / disabling axes (X / Y / Z checkboxes)
- Batch applying to multiple properties

---

# Important Notes

## Do Not Edit
- Any code below the `// ==================================` line
- The noise functions (`h3`, `p3`, `tb`, `wigglePath`, etc.)
- Loop transition logic
- Dimension-aware return statements

> Modifying these sections may break the expression.

## Expression Persistence
Manual edits persist until you regenerate or modify the expression through other means.

## Undo Support
After Effects' standard undo (`Ctrl+Z` / `Cmd+Z`) works with expression edits.
