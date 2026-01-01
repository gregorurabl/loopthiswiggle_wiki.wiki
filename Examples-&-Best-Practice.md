# Use Cases
- Seamless camera shake for looping titles or trailers
- Logo or UI animations with subtle, repeatable motion
- Looping animations for the web (icons, banners)
- Lottie animations (loading indicators, micro-interactions)
- Corporate design video elements (looping logos, branding loops)
- Generative designs or template pipelines
- Adding motion to existing rigs
- Natural phenomena simulations (Perlin mode)
- Mechanical/technical animations (Random Walk mode)
- Puppet Tool character animation (subtle face movements)
- Plugin parameter automation (Trapcode, Red Giant, Boris FX)
- Modular animation segments
- Multi-layer synchronization
- Effect intensity pulsing
- Text animator jitter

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

### Self-Loop Mode Examples

**Extracting looping segments from long animations:**
- Character animation: Extract a 5-second "thinking" gesture from a 60-second performance
- Product showcase: Isolate a 3-second rotation loop from a full turnaround
- UI elements: Extract looping loading indicators from complex interface animations
- Background elements: Pull out seamlessly looping clouds from a sky animation

**Reusable precomp loops:**
- Create library of looping effects (floating particles, ambient motion, subtle breathe)
- Build modular animation blocks that can be nested anywhere
- Template system: Looping segments that work across multiple projects
- Stock footage enhancement: Add looping wiggle to static elements

**Nested repetitive motion:**
- Heartbeat on breathing character (chest movement loops while character breathes)
- Engine vibration on moving vehicle (vibration loops while vehicle drives)
- Screen flicker on animated monitor (flicker loops while UI animates)
- Typing jitter on moving keyboard (keys wiggle while keyboard rotates)

---

### Comp Loop Mode Examples

**Time-remapped backgrounds:**
- Looping clouds that seamlessly repeat when comp is time-remapped
- Animated textures that cycle perfectly across composition boundaries
- Environmental effects (rain, snow, fog) that loop without visible seams
- Abstract backgrounds for motion graphics templates

**Cyclic camera movements:**
- 360° camera orbit that returns to starting position
- Dolly push/pull that loops seamlessly
- Handheld camera shake for entire composition duration
- Establishing shot camera moves that repeat perfectly

**Template animations:**
- Lower thirds that loop when comp is extended
- Logo reveals designed to work with time remapping
- Transition elements that can be repeated indefinitely
- Stock motion graphics that clients can loop as needed

---

### Chain Mode Examples

**Sequential animation building:**
- Character walks → pauses with shake → continues walking
- Camera travels → adds turbulence during action → stabilizes
- Logo animates in → adds accent wiggle → animates out
- Timeline: calm → chaos → calm transitions

**Modular animation segments:**
- Building block approach: Intro (0-3s) + Main (3-6s) + Outro (6-9s)
- Each segment flows smoothly into the next
- Can rearrange or replace segments independently
- Smooth transitions maintained throughout

---

### Prompts OFF Workflow (Experienced Users)

**Rapid iteration workflow:**
1. Disable "Prompts & Backup" checkbox
2. Generate expression with settings A
3. Preview result
4. Regenerate immediately with settings B (no dialogs)
5. Compare results
6. Repeat until satisfied
7. Final bake with Prompts re-enabled (safety for final version)

**Batch processing workflow:**
1. Prepare 20 layers with properties selected
2. Disable Prompts
3. Enable Multi-Property Mode
4. Click Generate → Instant application to all layers
5. No interruptions, no backup layer clutter
6. Rely on Ctrl+Z if needed

**When to use Prompts OFF:**
- You've already manually backed up
- Working in a version-controlled project
- Processing many layers at once
- You're confident and want speed over safety
- Prototyping/testing phase (not final delivery)

**⚠️ Remember:** Prompts OFF means no warnings and no automatic backups. Use with caution!

---

### Advanced Workflow Examples

**Building a character animation library:**
- Create precomps for each looping gesture (thinking, idle, breathing)
- Use Self-Loop mode for each gesture (3-5 second loops)
- Build main animation by nesting gesture precomps
- Each gesture loops perfectly independently

**Modular template system:**
- Base animation: 0-10s (Chain Mode, Seed 42)
- Accent 1: 3-5s (Chain Mode, Seed 42, Add Mode)
- Accent 2: 7-9s (Chain Mode, Seed 42, Add Mode)
- All use same seed → Seamless integration
- Can enable/disable accent layers independently

**Nested precomp architecture:**
- Main Comp (60s): Camera flight path
- Precomp A (5s): Looping particle system (Self-Loop)
- Precomp B (8s): Looping background element (Self-Loop)
- Precomp C (3s): Looping UI element (Self-Loop)
- Each precomp repeats independently via time remapping

**Stock footage enhancement:**
- Import static element (tree, building, person)
- Apply Self-Loop wiggle (subtle, 10s duration)
- Extract to precomp
- Nest multiple times with different placements
- Entire scene comes alive with motion

---

### Industry-Specific Examples

**Broadcast Graphics:**
- Lower thirds with looping accent motion (Self-Loop, 4s)
- News ticker with subtle position jitter (Self-Loop, continuous)
- Logo bugs with breathing animation (Self-Loop, 6s)

**Product Visualization:**
- Extract 360° rotation segment as loop (Self-Loop, 8s)
- Add subtle hover motion to static product (Self-Loop, Add Mode)
- Ambient lighting fluctuation (Comp Loop, full duration)

**Social Media Content:**
- Instagram story loops (Self-Loop, 3-5s)
- Looping cinemagraphs (Self-Loop on specific elements)
- Endless scroll animations (Comp Loop for seamless repeat)

**Motion Design:**
- Kinetic typography with rhythmic shake (Self-Loop, beat-synced)
- Abstract shape morphing (Chain Mode, sequential blocks)
- Particle systems (Self-Loop nested in larger animations)