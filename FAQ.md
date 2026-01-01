
**Q: How is this different from the native wiggle() expression?**  
A: Native wiggle cannot loop. Existing hacks usually blend sine curves. Loop This! Wiggle generates real pseudo-random values that repeat perfectly.

**Q: Why "reproducible randomness"?**  
A: Uses seeded pseudo-randomness—identical settings and seed produce identical motion, even though it appears random.

**Q: What's the difference between Perlin and Random Walk?**  
A: Perlin creates organic, multi-layered motion. Random Walk creates clean, single-frequency wiggle matching AE's native behavior.

**Q: When should I use Octaves?**  
A: Only in Multi-Frequency (Perlin) mode. Higher octaves (5-8) add complexity. Lower octaves (1-3) create simpler motion. Random Walk ignores this setting.

**Q: Can axes be controlled separately?**  
A: Yes. Each axis (X, Y, Z) can be enabled/disabled individually.

**Q: Can I limit the range of motion?**  
A: Yes, with per-axis Clamp Controls.

**Q: Expression vs. Bake—what's the difference?**  
A: Expressions calculate live; Bake creates keyframes. Both produce identical results.

**Q: Can this tool work with existing keyframes?**  
A: Yes. Use Additive Mode to build on existing animation, or Clean Mode to start fresh.

**Q: Does it support 3D properties?**  
A: Yes, full support for 1D, 2D, and 3D with independent controls.

**Q: What properties can I animate with this tool?**  
A: Any numeric property with a stopwatch icon, including transforms, effects, masks, shapes, text animators, Puppet Tool pins, and 3rd-party plugin parameters.

**Q: Can I copy expressions between different property types?**  
A: Yes! Expressions are dimension-agnostic. They adapt automatically.

**Q: Can I create seamless animations across multiple time segments?**  
A: Yes, using Bake Mode with identical seeds and settings.

**Q: Can I enter time in professional timecode instead of seconds?**  
A: Yes, either in seconds or SMPTE timecode.

**Q: What happens if my timecode is ambiguous?**  
A: The tool prompts for clarification; full HH:MM:SS:FF is recommended.

**Q: Does the script validate timecode against my comp's frame rate?**  
A: Yes, invalid frames are rejected.

**Q: Can I read back settings from an existing expression?**  
A: Yes, via "Load from Expression".

**Q: What are the Loop Behavior Modes and which should I use?**  
A: Loop This! Wiggle offers three modes:

- **Self-Loop (Default):** The wiggle returns to its own starting value (T2). Perfect for creating self-contained loops anywhere in your timeline, extracting segments, or nesting in precomps. This is the core feature of the script.

- **Chain Mode:** The wiggle fades smoothly from/to the property's base curve. Best for sequential animation segments that flow into each other.

- **Comp Loop:** The wiggle returns to the value at composition start (T0). Designed for full-comp loops that will be time-remapped or repeated.

**When in doubt, use Self-Loop** (default). It's the most flexible and works for 90% of use cases. See "Loop Behavior Modes" chapter for detailed explanations and workflows.

**Q: What does the "Prompts & Backup" checkbox do?**  
A: This checkbox controls the safety system:

**Enabled (Default):**
- Shows warning dialogs before overwriting expressions or deleting keyframes
- Offers to create backup layers automatically
- Requires confirmation for destructive operations
- **Recommended while learning the script**

**Disabled (Silent Mode):**
- No warning dialogs
- No automatic backup creation
- Operations execute immediately
- **For experienced users who want faster workflow**

All operations are still undoable with Ctrl+Z / Cmd+Z regardless of this setting. See "Prompts & Backup System" chapter for details.

**Q: How does the Warning System work?**  
A: The script uses a 3-step warning flow when "Prompts & Backup" is enabled:

**Step 1 - Initial Warning:**  
Detects existing expressions and/or keyframes, shows what will be affected.  
- OK = Create backup layer + proceed
- Cancel = Show more options

**Step 2 - No-Backup Option:**  
Confirms you want to proceed without creating a backup.  
- OK = Proceed without backup
- Cancel = Abort operation

**Step 3 - Self-Loop Info (if applicable):**  
Informational dialog explaining nested loop behavior when using Self-Loop + Add Mode.

You can bypass all warnings by disabling the "Prompts & Backup" checkbox. See "Prompts & Backup System" chapter for detailed scenarios.

**Q: What's the difference between Expression Mode and Bake Mode?**  
A: Both modes produce **identical animations**, but differ in execution:

**Expression Mode:**
- Creates live expression code
- Evaluates in real-time during playback
- Easy to adjust parameters by editing expression
- Best for: Previewing, testing, iterating

**Bake Mode:**
- Converts expression to actual keyframes
- Static keyframes, no real-time calculation
- Better playback performance
- Best for: Final optimization, older AE versions, delivery

**Tip:** Use Expression Mode to dial in your settings, then Bake for final delivery.

**Q: Can I use frequencies above 20 Hz?**  
A: Yes, but with limitations:

- **Perlin Mode:** Stable up to ~20 Hz, becomes unstable above
  - Orange "WARNING!" appears in UI above 20 Hz
  - Switch to Random Walk for >20 Hz

- **Random Walk Mode:** Stable up to ~80 Hz
  - Confirmation dialog appears above 80 Hz
  - Not recommended above 80 Hz

**Best practice:** Start with low frequencies (2-10 Hz), test thoroughly if going higher. See "Frequency Recommendations" for detailed guidelines.