Displays latitude/longitude grid lines and degree labels with animated Level-of-Detail transitions. Line density adapts automatically based on globe screen size.

![Pasted image 20260103223226](images/Pasted-image-20260103223226.png)

---

## User Guide

### What It Shows

- **Longitude lines** (meridians) from 0° to 355°
- **Latitude lines** (parallels) from -90° to +90°
- **Degree labels** at each line intersection
- **Animated transitions** when zooming between LoD levels

### Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| enabled | on/off | on | Show/hide grid layer |
| opacity | 0-1 | 0.8 | Grid line transparency |
| fontSize | 8-24 | 12 | Label font size (CSS pixels) |
| lineWidth | 1-5 | 2 | Line width in screen pixels |

### Performance Impact

- **Memory**: ~1.3 KB uniform buffer
- **GPU**: Two render paths - O(1) fast path when stable, loop-based during animation
- **Recommendation**: Minimal impact, safe for all devices

---

## Developer Guide

### Data Flow

```
ConfigService (defaults.ts)
    ↓ lodLevels with spacing + pixel thresholds
GridAnimator (grid-animator.ts)
    ↓ calculates line positions, handles LoD transitions
GlobeRenderer.updateUniforms()
    ↓ packToBuffer() → uploads gridLines buffer
Shader (grid.wgsl + grid-text.wgsl)
    ↓ renders lines + labels
Screen
```

### Files

| File | Purpose |
|------|---------|
| `grid-animator.ts` | LoD transitions, nearest-neighbor line matching |
| `grid.wgsl` | Grid line rendering (fast + animated paths) |
| `grid-text.wgsl` | Label rendering with SDF font atlas |
| `defaults.ts` | LoD configuration with pixel thresholds |

### Shaders

| Shader | Entry Point | Description |
|--------|-------------|-------------|
| `grid.wgsl` | `blendGrid` | Dispatches to fast or animated path |
| `grid.wgsl` | `blendGridFast` | O(1) modulo-based rendering |
| `grid.wgsl` | `blendGridAnimated` | Loop-based with per-line opacity |
| `grid-text.wgsl` | `blendGridText` | SDF label rendering |

### Uniforms

| Name | Type | Description |
|------|------|-------------|
| `gridOpacity` | f32 | Overall grid transparency |
| `gridFontSize` | f32 | Label font size in screen pixels |
| `gridLabelMaxRadius` | f32 | Globe radius threshold for font scaling |
| `gridLineWidth` | f32 | Line width in screen pixels |
| `gridLines` | struct | Line positions, opacities, counts, spacing |

### Buffer Layout

| Buffer | Size | Usage |
|--------|------|-------|
| gridLines | 1328 bytes | Uniform buffer with line arrays |

```wgsl
struct GridLines {
  lonDegrees: array<vec4<f32>, 20>,    // 80 floats packed as vec4
  lonOpacities: array<vec4<f32>, 20>,  // 80 floats
  latDegrees: array<vec4<f32>, 20>,    // 80 floats
  latOpacities: array<vec4<f32>, 20>,  // 80 floats
  lonCount: u32,
  latCount: u32,
  isAnimating: u32,                     // 1 during LoD transitions
  spacing: f32,                         // current LoD spacing (degrees)
  _pad: vec4<f32>,                      // alignment padding
}
```

### LoD Levels

| Level | Spacing | Lon Lines | Lat Lines | zoomInPx | zoomOutPx |
|-------|---------|-----------|-----------|----------|-----------|
| 0     | 30°     | 12        | 7         | 0        | 0         |
| 1     | 20°     | 18        | 9         | 200      | 170       |
| 2     | 15°     | 24        | 13        | 350      | 300       |
| 3     | 10°     | 36        | 19        | 500      | 450       |
| 4     | 5°      | 72        | 37        | 650      | 600       |

Thresholds are in **globe radius (screen pixels)**. Hysteresis gap prevents flickering.

### CPU ↔ GPU Handover

1. **Transition check**: `checkLodTransition()` compares globe radius to thresholds
2. **Animation**: `startTransition()` matches lines to nearest new positions
3. **Pack**: `packToBuffer()` writes line positions/opacities to ArrayBuffer
4. **Upload**: Written to GPU uniform buffer each frame during animation
5. **Render**: Shader uses fast O(1) path when stable, loop path during animation

### Animation Algorithm

**Nearest-neighbor matching**: When transitioning between LoD levels:

1. Each existing line claims its nearest target position
2. If two lines claim same position, second one dies (merges into it)
3. Unclaimed new positions birth lines from nearest existing line
4. All movement animates smoothly over 1 second

**Multi-LoD transitions**: If user zooms quickly across multiple levels, animation restarts from current positions directly to final target (no chained animations).

### Dual Render Paths

**Fast path** (`blendGridFast`): O(1) using modulo math
```wgsl
let nearestLon = round(lonDeg / spacing) * spacing;
let nearestLat = round(latDeg / spacing) * spacing;
```

**Animated path** (`blendGridAnimated`): Loop over line arrays with early exit
- Only used when `isAnimating == 1`
- Supports per-line opacity for fade effects

---

## Known Issues

- Label overlap possible at LoD 4 on small screens
- No labels rendered at exact poles (±90° latitude)
- **Mobile performance**: Grid adds ~35ms per frame on iPad mini when zoomed in. Fragment shader runs for every pixel even though only ~1-3% are near grid lines. GPU warp divergence prevents early-out optimization from helping.

## Optimization Ideas

The fragment shader approach produces perfect results (no z-fighting, smooth corners) but is expensive on mobile. Potential optimizations:

1. **Precompute `degreesPerPixel` as uniform** - Currently each pixel computes `length(hitPoint - eyePosition)` + divisions. Using screen-center value for all pixels would save significant ALU. Line width varies <5% across screen, not noticeable.

2. **Half-resolution grid pass** - Render grid at 50% resolution, upscale and composite. Grid lines are smooth, would still look acceptable.

3. **Cache grid texture** - Grid only changes with camera, not time. Re-render only when camera moves beyond threshold, composite cached result otherwise.

4. **Geometry-based rendering** - Draw lines as actual WebGPU primitives. Rejected due to z-fighting artifacts and visible corners at intersections.

## Future Work

- Configurable line colors
- Different styles for major/minor grid lines (e.g., 30° vs 5°)

### Font Atlas Generation

Grid labels use an MSDF (Multi-channel Signed Distance Field) font atlas for resolution-independent text rendering.

**Files:**
- `public/fonts/plex-mono.png` - MSDF atlas texture (117x111 px)
- `public/fonts/IBMPlexMono-Regular.json` - Glyph metrics
- `public/fonts/charset.txt` - Characters: `HLhPa0123456789°NESW-+.,`

**Regenerate:**
```bash
# Requires: IBMPlexMono-Regular.ttf in public/fonts/
npm run font:generate
```

Uses `msdf-bmfont-xml` (dev dependency).

---

## References

- [zero-feat-grid-lod-animation](zero-feat-grid-lod-animation) - Original feature analysis
- [msdf-bmfont-xml](https://github.com/soimy/msdf-bmfont-xml) - MSDF atlas generator
- WebGPU uniform buffer alignment: 16-byte vec4 packing
