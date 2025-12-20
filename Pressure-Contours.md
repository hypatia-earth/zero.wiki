![Pasted image 20251217181240](images/Pasted-image-20251217181240.png)

GPU-based pressure isobar contours using marching squares compute shader.

---

## Status: What's Working

| Component | Status |
|-----------|--------|
| 3-pass render (globe → geometry → atmosphere) | Done |
| Depth buffer for geometry occlusion | Done |
| PressureLayer class | Done |
| Regrid compute (O1280 → regular grid) | Done |
| Contour compute (marching squares) | Done |
| Prefix sum (vertex allocation) | Done |
| Contour render (line primitives) | Done |
| SlotService extended for pressure | Done |
| Multi-slot raw buffers (8 × 26MB) | Done |
| Grid slots (8 × regridded) | Done |
| Resolution from options (1° or 2°) | Done |
| regridSlot() on upload | Done |
| activateSlots() triggers contour | Done |
| Contour interpolation (lerp between gridSlots) | Done |
| Full geometry when earth/temp off | Done |
| Generic dataReadyFns for opacity fade | Done |
| PerfPanel (frame timing display) | Done |

---

## Architecture

### Render Passes

```
Pass 1: Globe Ray-March
        ├─ Color buffer (temp, rain blended)
        └─ Depth buffer (hit distance → clip depth)

Pass 2: Geometry Layers
        ├─ Pressure contours (line primitives)
        └─ Depth-tested against globe

Pass 3: Atmosphere Post-Process
        ├─ Reads color + depth buffers
        └─ Applies atmosphere to all pixels
```

### Data Flow (Implemented)

```
┌─────────────────────────────────────────────────────────────┐
│  SW Cache                                                   │
│  [ts0:3MB] [ts1:3MB] [ts2:3MB] ...                         │
└─────────────────────────────────────────────────────────────┘
                           ↓ fetch + decompress
┌─────────────────────────────────────────────────────────────┐
│  SlotService (manages window)                               │
│  rawSlot[0] ← ts0 (26MB O1280)                             │
│  rawSlot[1] ← ts1 (26MB O1280)                             │
│  rawSlot[2] ← ts2 ...                                      │
└─────────────────────────────────────────────────────────────┘
                           ↓ upload triggers regrid
┌─────────────────────────────────────────────────────────────┐
│  GPU gridSlots                                              │
│  gridSlot[0] ← regrid(rawSlot[0]) → ready ✓                │
│  gridSlot[1] ← regrid(rawSlot[1]) → ready ✓                │
│  gridSlot[2] ← pending...                                  │
└─────────────────────────────────────────────────────────────┘
                           ↓ when pair/single ready
┌─────────────────────────────────────────────────────────────┐
│  Renderer                                                   │
│  activePair = [gridSlot[0], gridSlot[1]]                   │
│  → contour compute → vertices → render                     │
└─────────────────────────────────────────────────────────────┘
```

### Memory Budget

| Buffer | Size | Count | Total |
|--------|------|-------|-------|
| Raw slots (O1280) | 26MB | 8 | 208MB |
| Grid slots (1°) | 260KB | 8 | 2MB |
| Grid slots (2°) | 65KB | 8 | 0.5MB |

### Implementation Status

| Step | Description | Status |
|------|-------------|--------|
| 1 | GPU buffers: 8 raw + 8 grid slots | Done |
| 2 | uploadToSlot routes to rawSlots[slotIndex] | Done |
| 3 | regridSlot() on upload → gridSlots[X] | Done |
| 4 | gridSlotReady[] tracking | Done |
| 5 | activateSlots triggers contour compute | Done |
| 6 | Contour shader interpolation | Done |
| 7 | Re-run contour on lerp change | Done |

### Interpolation (Completed)

`contour-compute.wgsl`:
- Bindings: `pressureGrid0` (slot 0), `pressureGrid1` (slot 1)
- Uniform: `lerp` (0 = grid0, 1 = grid1)
- `samplePressure()`: `mix(grid0[idx], grid1[idx], lerp)`

### Full Geometry Rendering

When earth/temp layers disabled:
- **Pressure**: Depth cleared before geometry pass → all contours visible
- **Grid**: `raySphereIntersectFar()` samples back hemisphere too

---

## Configuration

```typescript
pressure: {
  enabled: false,
  opacity: 0.85,
  resolution: 2,  // 1° or 2° (reload required on change)
  smoothing: 1,   // 0, 1, 2 (Chaikin iterations)
  isobars: {
    levels: [960, 964, 968, ..., 1040],  // 21 levels @ 4 hPa
    standard: 1012,  // highlighted
  },
  altitudeKm: 15,
}
```

**Note:** Resolution change requires page reload.

---

## Files

| File | Purpose |
|------|---------|
| `pressure-layer.ts` | Compute orchestration, render |
| `regrid.wgsl` | O1280 → regular grid compute |
| `contour-compute.wgsl` | Marching squares + interpolation |
| `contour-render.wgsl` | Line rendering with depth |
| `prefix-sum.wgsl` | Parallel scan for allocation |
| `common.wgsl` | `raySphereIntersectFar()` for back grid |
| `param-slots.ts` | Per-param slot state (closure) |
| `ringbuffer.ts` | Rolling average for frame timing |
| `perf-panel.ts` | Frame timing UI panel |

---

## Contour Smoothing (Not Implemented)

Marching squares produces jagged contours with sharp corners at cell boundaries. Options to smooth:

### Option A: All GPU - Adjacency Buffer

Add compute pass after marching squares to smooth shared vertices.

**Approach:**
```
Pass 1: Marching squares (current) → segments with cell/edge metadata
Pass 2: Build adjacency (identify shared vertices by position)
Pass 3: Chaikin smoothing (average adjacent vertices)
```

**Pros:**
- No CPU/GPU roundtrip
- Fast, parallel execution
- Scales with GPU

**Cons:**
- Complex: needs connectivity tracking in buffers
- More GPU memory for adjacency data
- Harder to debug

### Option B: All CPU

Move marching squares to CPU, smooth there, upload vertices once.

**Approach:**
```
CPU: pressure grid → marching squares → trace polylines → Chaikin → upload
GPU: just renders line primitives
```

**Pros:**
- Simple implementation
- Easy to debug
- Can use existing JS/TS libraries

**Cons:**
- Slower for large grids (but 360×180 is small)
- Must re-run on lerp change
- Blocks main thread (could use worker)

### Option C: Grid-Indexed Vertex Buffer (GPU)

Store vertices by grid position instead of flat array, enabling direct neighbor lookup.

**Approach:**
```
vertex_buffer[cellY][cellX][edge] = position
```
Smoothing pass reads adjacent cells directly without search.

**Pros:**
- No adjacency search needed
- O(1) neighbor lookup
- Stays on GPU

**Cons:**
- Different data structure than current
- Fixed memory layout (sparse for few contours)
- More complex shader indexing

### Option D: Higher Resolution Grid

Use finer pressure grid (0.5° instead of 1°/2°).

**Pros:**
- No algorithm change
- Just more data

**Cons:**
- **Does NOT fix sharp corners** - just smaller ones
- More memory and compute
- Not a real solution

### Recommendation

**Option C** (grid-indexed buffer) seems best balance: stays on GPU, avoids search, reasonable complexity. Option A is more flexible but harder. Option B is fallback if GPU approach proves too complex.

---

## Pressure Labels (Not Implemented)

Show "H 1032" / "L 988" labels at pressure centers - the N highest HIGHs and N lowest LOWs.

### Detection Algorithm

```
For each cell (x,y):
  if pressure[x,y] > all 8 neighbors → local HIGH
  if pressure[x,y] < all 8 neighbors → local LOW
Sort by value, take top N of each.
```

### Option A: CPU Before Upload

Scan grid on CPU before uploading to GPU, pass extrema as uniforms.

**Approach:**
```
CPU: regridded data → find extrema → uniform buffer [pos, value, type] × N
GPU: render labels from uniforms
```

**Pros:**
- Simplest implementation
- No GPU readback needed
- CPU already has the data
- Runs once per timestep, not per frame

**Cons:**
- CPU work (but grid is small: 360×180)
- Must coordinate with upload timing

### Option B: GPU Atomic Append

Each thread checks 8 neighbors, atomically appends to fixed buffer.

**Approach:**
```
Compute: if cell is extremum → atomicAdd(counter), write to buffer[counter]
```

**Pros:**
- Single compute pass
- Simple shader logic
- No CPU involvement

**Cons:**
- Atomic contention (minimal for small grid)
- Fixed buffer size (but 64 entries is plenty)
- Need readback or GPU-side sorting for top N

### Option C: GPU Mark + Prefix Sum + Compact

Like marching squares vertex allocation.

**Approach:**
```
Pass 1: Mark extrema (1/0 per cell)
Pass 2: Prefix sum for indices
Pass 3: Compact marked cells to output buffer
```

**Pros:**
- No atomic contention
- Reuses existing prefix sum infrastructure

**Cons:**
- 3 passes for simple task
- Overkill for small grid

### Option D: GPU Hierarchical Reduction

Divide grid into tiles, find tile extrema, compare winners.

**Approach:**
```
Pass 1: Each 8×8 tile → local min/max with position
Pass 2: Compare tile results → global top N
```

**Pros:**
- Efficient for finding top N
- Scales well to larger grids

**Cons:**
- More complex implementation
- Overkill for 360×180 grid

### Option E: GPU Mip-Map Style

Downsample grid keeping min/max per region, track source cell.

**Pros:**
- Fast for global top N
- Could reuse texture mip infrastructure

**Cons:**
- Complex tracking of source positions
- Not standard use of mips

### Recommendation

**Option A** (CPU before upload) is simplest and sufficient. Grid is small (65K cells), CPU scan is fast, and it naturally fits the data flow - we have the data on CPU before upload anyway. Run once per timestep when data changes.

### Rendering

- Use existing MSDF text renderer
- Position labels at 3D sphere coordinates
- "H" in red/warm color, "L" in blue/cool color
- Value in hPa below the H/L letter
- Slight altitude offset to avoid z-fighting with contours

---

## References

- [Twinklebear WebGPU Marching Cubes](https://www.willusher.io/graphics/2024/04/22/webgpu-marching-cubes/)
