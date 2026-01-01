### Dockable ExtendScript Panel
_Loop This! Wiggle_ stays right inside your AE workspace, no floating scripts to manage.

### Universal Property Support
It works with any numeric keyframeable property. If it has a stopwatch icon and accepts numbers (not colors, text, or paths), it's compatible.

Supported examples include:
- Transform properties (Position, Scale, Rotation)
- Effect controls (Blur, Color Correction)
- Masks, shapes, text animators
- Puppet Tool pins
- 3rd-party plugin parameters

Each axis (X, Y, Z) can be independently enabled or disabled in the calculation.

### Clamp Controls
Define maximum and minimum values for each axis individually.

Clamping ensures that wiggle values never exceed a certain range—critical when animating properties like position, rotation, or scale, where uncontrolled randomness would cause jumps or distortions.

### Precise Time Range Control
Specify Start and End frames with professional timecode support (`HH:MM:SS:FF`) or decimal seconds.

The generated animation loops perfectly across this range.

### Dual Noise Algorithms
Choose between:
- **Multi-Frequency (Perlin)** for organic motion
- **AE-Style (Random Walk)** for clean, traditional wiggle behavior

### Expression or Bake
- **Expression mode**: evaluates wiggle in real time
- **Bake mode**: converts the generated values to keyframes

Both modes produce **100% identical outputs**.

### Tabula Rasa or Additive Wiggle
Choose whether the wiggle is generated on top of existing keyframes or on a cleaned property track.

### Load from Expression
Read back settings from previously generated expressions to continue editing or apply to new properties.

### Expression Portability
Copy expressions between different property types—a Position wiggle can be pasted onto Scale, Rotation, or any other numeric property.  
The expression adapts automatically to property dimensions.
