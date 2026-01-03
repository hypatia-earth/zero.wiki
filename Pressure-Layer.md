Isobar contour lines showing mean sea level pressure (MSLP). Lines connect points of equal pressure, revealing weather systems - low pressure (cyclones) and high pressure (anticyclones).

![Pasted image 20251218113500](images/Pasted-image-20251218113500.png)

---

## User Guide

### What It Shows

- **Isobar lines**: Contours of constant pressure at sea level
- **Units**: hectoPascals (hPa), range typically 960-1040 hPa
- **Standard pressure**: 1012 hPa (highlighted line)
- **Interpretation**: Closely spaced lines = strong winds, widely spaced = calm

### Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| enabled | on/off | off | Show/hide pressure contours |
| opacity | 0-1 | 0.85 | Line transparency |
| resolution | 1°, 2° | 2° | Grid resolution (1° = finer, more GPU) |
| spacing | 4, 6, 8, 10 hPa | 4 | Distance between isobar levels |
| smoothing | 0, 1, 2 | 1 | Chaikin smoothing iterations |
| colors | mode + presets | solid white | Line color scheme (see below) |

### Color Modes

| Mode | Description |
|------|-------------|
| **Solid** | All lines same color. Presets: White, Violet (layer color), Gold, Teal |
| **Gradient** | Blue → White → Red based on pressure. Symmetric around 1012 hPa (±36 hPa range) |
| **Normal** | Reference pressure (1012 hPa) colored, others dimmed |
| **Debug** | Hash-based colors for debugging (localhost only) |

Color presets use oklch color space (L=0.70, C=0.18) for perceptual consistency.

### Performance Impact

- **Memory**: ~26 MB per slot (O1280 raw) + ~1 MB grid per slot
- **GPU**: Compute-heavy during time changes (regrid + contour)
- **Recommendation**: Use 2° resolution on mobile/low-end devices

---

## Developer Guide

### Data Flow

```
Open-Meteo (pressure_msl)
    ↓ fetch + decompress (OmService)
QueueService
    ↓ streaming chunks
SlotService
    ↓ uploadToSlot → rawSlots[N]
PressureLayer.regridSlot()
    ↓ GPU compute: O1280 → regular grid
gridSlots[N]
    ↓ on time change (lerp threshold 0.005)
runPressureContour()
    ↓ GPU compute: marching squares + smoothing
vertexBuffer
    ↓ render pass
Screen
```

### Files

| File | Purpose |
|------|---------|
| `pressure-layer.ts` | Layer class, pipelines, buffer management |
| `press-regrid.wgsl` | O1280 Gaussian → regular grid compute |
| `press-contour.wgsl` | Marching squares contour generation |
| `press-prefix-sum.wgsl` | Parallel scan for vertex allocation |
| `press-smooth.wgsl` | Chaikin smoothing compute |
| `press-render.wgsl` | Line rendering with depth test |

### Shaders

| Shader | Entry Points | Description |
|--------|-------------|-------------|
| `press-regrid.wgsl` | `main` | Bilinear interpolation from Gaussian grid |
| `press-contour.wgsl` | `countSegments`, `generateSegments` | Marching squares algorithm |
| `press-prefix-sum.wgsl` | `scanBlocks`, `addBlockSums` | Exclusive prefix sum |
| `press-smooth.wgsl` | `smoothEdges` | Chaikin corner smoothing |
| `press-render.wgsl` | `vertexMain`, `fragmentMain` | Line primitives with color modes |

### Uniforms

**Contour compute:**

| Name         | Type | Description                |
| ------------ | ---- | -------------------------- |
| gridWidth    | u32  | Grid columns (360 or 180)  |
| gridHeight   | u32  | Grid rows (180 or 90)      |
| isovalue     | f32  | Pressure level in Pa (stored in vertex.w) |
| earthRadius  | f32  | Sphere radius (1.0)        |
| vertexOffset | u32  | Base index for multi-level |
| lerp         | f32  | Interpolation factor (0-1) |

**Smoothing:**

| Name | Type | Description |
|------|------|-------------|
| gridWidth/Height | u32 | Grid dimensions |
| numCells | u32 | Total cells for edge mapping |
| earthRadius | f32 | For re-normalization |

**Render (192 bytes):**

| Name | Type | Description |
|------|------|-------------|
| viewProj | mat4x4 | View-projection matrix |
| eyePosition | vec3f | Camera position |
| sunDirection | vec3f | Sun direction for lighting |
| opacity | f32 | Line opacity |
| colorMode | u32 | 0=solid, 1=gradient, 2=normal, 3=debug |
| pressureMin/Max/Ref | f32 | 976/1048/1012 hPa in Pa |
| color0/1/2 | vec4f | Mode-specific colors |

### Buffer Layout

| Buffer | Size | Usage |
|--------|------|-------|
| rawSlots[] | 26 MB × 8 | O1280 pressure data per timestep |
| gridSlots[] | 260 KB × 8 (1°) | Regridded regular grid |
| vertexBuffer | ~86 MB max | Line vertices (vec4f × levels) |
| edgeToVertex | ~1 MB | Grid edge → vertex index mapping |
| smoothedVertexBuffer | ~86 MB | Ping-pong for smoothing |
| segmentCounts | ~260 KB | Per-cell segment count |
| offsets | ~260 KB | Prefix sum result |

### CPU ↔ GPU Handover

1. **Upload**: `uploadToSlot()` writes O1280 Float32Array to rawSlots[N]
2. **Regrid**: GPU compute transforms Gaussian → regular grid
3. **Contour**: On lerp change, GPU computes marching squares per level
4. **Smooth**: Optional Chaikin passes (ping-pong between buffers)
5. **Render**: Line primitives depth-tested against globe

---

## Known Issues

- **Contour gaps**: Occasional missing segments in North o NE direction from HIGHT/LOW center.
- **1° + 2 hPa**: Combination exceeds GPU buffer binding limit (128 MB)

## Future Work

- **H/L labels**: Show "H 1032" / "L 988" at pressure extrema
- **Animated isobars**: Smooth interpolation during playback
- **Wind barbs**: Combine with wind layer

---

## References

- [Marching Squares Algorithm](https://en.wikipedia.org/wiki/Marching_squares)
- [WebGPU Marching Cubes (Twinklebear)](https://www.willusher.io/graphics/2024/04/22/webgpu-marching-cubes/)
- [Chaikin's Algorithm](https://www.cs.unc.edu/~dm/UNC/COMP258/LECTURES/Chaikins-Algorithm.pdf)
