Animated wind flow lines traced on the globe surface. Lines follow the 10m wind field from ECMWF, with color indicating wind speed based on Beaufort scale hazard thresholds.

![Hypatia/zero/_archive/layers/wind-01](images/Hypatia/zero/_archive/layers/wind-01.gif)

---

## User Guide

### What It Shows

- **Wind flow lines**: Thousands of animated lines tracing wind direction
- **Speed coloring**: White (safe, 0-17 m/s) → Red gradient (hazardous, 17-26 m/s) → Full red (dangerous, 26+ m/s)
- **Snake animation**: Lines appear as moving "snakes" with bright heads and fading tails
- **Data**: 10m wind (u/v components) from ECMWF IFS model

### Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| enabled | on/off | off | Show/hide wind lines |
| opacity | 0-1 | 0.8 | Line transparency |
| seedCount | 8K/16K/32K/48K/64K | 8K | Number of wind lines |
| speed | 2-20 | 10 | Animation speed (updates/sec) |

### Performance Impact

- **Memory**: ~4 MB (8K lines) to ~16 MB (64K lines) for line geometry
- **Wind data**: ~52 MB per component (U, V) per timestep
- **GPU**: Compute-heavy during time changes (line tracing)
- **Recommendation**: Use 8K-16K lines on mobile/low-end devices

---

## Developer Guide

### Data Flow

```
Open-Meteo (wind_u_10m, wind_v_10m)
    ↓ fetch + decompress (OmService)
QueueService
    ↓ streaming chunks (2 slabs per slot: U, V)
SlotService
    ↓ uploadToSlot → windU[N], windV[N]
WindLayer.setExternalBuffers()
    ↓ bind GPU storage buffers
runCompute() (on lerp change)
    ↓ GPU compute: trace lines via Rodrigues rotation
linePoints buffer
    ↓ render pass
Screen
```

### Files

| File | Purpose |
|------|---------|
| `wind-layer.ts` | Layer class, pipelines, buffer management |
| `wind-compute.wgsl` | Line tracing compute shader |
| `wind-render.wgsl` | Quad expansion + snake fragment shader |
| `utils/fibonacci-sphere.ts` | Uniform seed point distribution |
| `gaussian-grid.ts` | O1280 Gaussian grid lookup tables |

### Shaders

| Shader | Entry Points | Description |
|--------|-------------|-------------|
| `wind-compute.wgsl` | `traceWind` | Trace lines on sphere via Rodrigues rotation |
| `wind-render.wgsl` | `vertexMain`, `fragmentMain` | Camera-facing quad expansion, snake animation |

### Uniforms

**Compute:**

| Name | Type | Description |
|------|------|-------------|
| interpFactor | f32 | Blend between t0/t1 data (-1 = single mode) |
| stepFactor | f32 | Wind speed → arc distance scale |
| lineCount | u32 | Number of lines (8192-65536) |

**Render:**

| Name | Type | Description |
|------|------|-------------|
| viewProj | mat4x4f | View-projection matrix |
| eyePosition | vec3f | Camera position for quad expansion |
| opacity | f32 | Layer opacity |
| animPhase | f32 | Animation phase 0-1 |
| snakeLength | f32 | Visible tail fraction 0-1 |
| lineWidth | f32 | Screen-space width factor |
| randomSeed | f32 | Per-line phase randomization |
| showBackface | f32 | 1.0 when no texture layers visible |

### Buffer Layout

| Buffer | Size | Usage |
|--------|------|-------|
| seeds | 128 KB (8K) - 1 MB (64K) | Fibonacci sphere seed positions |
| linePoints | 4-16 MB | Compute output: vec4f (xyz, speed) per point |
| windU0, windV0 | 26 MB each | Slot 0 wind components |
| windU1, windV1 | 26 MB each | Slot 1 wind components (pair mode) |
| gaussianLats | 10 KB | O1280 latitude lookup table |
| ringOffsets | 10 KB | O1280 ring offset lookup table |

### CPU ↔ GPU Handover

1. **Upload**: `setExternalBuffers()` binds wind U/V buffers from SlotService
2. **Compute**: On lerp change, `runCompute()` traces all lines (32 segments each)
3. **Render**: Vertex shader expands segments to camera-facing quads
4. **Animation**: Fragment shader applies snake fade based on `animPhase`

### Backface Culling

Lines behind the globe limb are discarded using perspective-correct culling:

```wgsl
// Threshold scales with camera distance
let threshold = 1.0 + 0.06 * camDist;
if (dot(normalize(worldPos), eyePosition) < threshold) {
  discard;
}
```

When no texture layers are visible (`showBackface = 1.0`), culling is skipped to show full geometry.

---

## Known Issues

- **Backface threshold**: Camera-distance scaling factor (0.06) may need fine-tuning for edge cases
- **Interpolation artifacts**: Fast-moving storms may show ghosting between distant timesteps

## Future Work

- **Altitude levels**: Wind at 850hPa, 500hPa pressure levels
- **Hemisphere culling**: Skip compute for lines entirely behind globe
- **Adaptive density**: More lines near screen center

---

## References

- [Rodrigues Rotation Formula](https://en.wikipedia.org/wiki/Rodrigues%27_rotation_formula)
- [Fibonacci Sphere](https://arxiv.org/abs/0912.4540)
- [Beaufort Scale](https://en.wikipedia.org/wiki/Beaufort_scale)
- Feature spec: [zero-feat-layer-wind-webgpu](zero-feat-layer-wind-webgpu)
