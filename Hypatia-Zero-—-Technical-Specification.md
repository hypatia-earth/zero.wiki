Browser-based global weather visualization using WebGPU. Direct S3 access, native WASM decoding, real-time rendering.

**Zero** backend. **Zero** servers. **Zero** cost.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Browser                                                                │
│                                                                         │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────────────────┐ │
│  │ UI Layer     │   │ Services     │   │ Render Layer                 │ │
│  │ (Mithril)    │◄─►│ (Signals)    │◄─►│ (WebGPU)                     │ │
│  │              │   │              │   │                              │ │
│  │ - Dialogs    │   │ - State      │   │ - Globe renderer             │ │
│  │ - Panels     │   │ - Options    │   │ - Weather layers             │ │
│  │ - Timebar    │   │ - Queue      │   │ - Atmosphere                 │ │
│  │ - Controls   │   │ - Timesteps  │   │ - Grid overlay               │ │
│  └──────────────┘   │ - Slots      │   └──────────────────────────────┘ │
│                     └──────┬───────┘                                    │
│                            │                                            │
│  ┌─────────────────────────┼─────────────────────────────────────────┐  │
│  │ Workers                 │                                         │  │
│  │ ┌─────────────┐   ┌─────┴─────┐   ┌─────────────┐                 │  │
│  │ │ WASM Pool   │◄──│ Queue     │──►│ SW Cache    │                 │  │
│  │ │ (4 workers) │   │ Service   │   │ (per-layer) │                 │  │
│  │ └─────────────┘   └───────────┘   └─────────────┘                 │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                            │                                            │
└────────────────────────────┼────────────────────────────────────────────┘
                             │
                    HTTP Range requests
                             │
                             ▼
                    ┌─────────────────┐
                    │ Open-Meteo S3   │
                    │ (AWS Open Data) │
                    └─────────────────┘
```

---

## Layer System

### Layer Hierarchy

```
TLayer (all layers)
├── TDecorationLayer (no weather data)
│   ├── earth      - basemap cubemap
│   ├── sun        - atmosphere scattering
│   └── grid       - lat/lon lines + labels
│
└── TWeatherLayer (fetched from ECMWF)
    ├── TWeatherTextureLayer (buffer rebind + interpolation)
    │   ├── temp     - temperature_2m
    │   ├── rain     - precipitation
    │   ├── clouds   - cloud_cover
    │   └── humidity - relative_humidity_2m
    │
    └── TWeatherGeometryLayer (compute shader pipeline)
        ├── pressure - isobar contours (marching squares)
        └── wind     - animated particles
```

### Weather Texture Layers

Simple fragment shader sampling with time interpolation:
- Two GPU buffers bound (time0, time1)
- Lerp factor for smooth transitions
- Direct O1280 grid lookup (no regridding)

### Weather Geometry Layers

Compute shader preprocessing:
- **Pressure**: Regrid to 360×181, marching squares for contours
- **Wind**: Particle simulation, trail rendering

---

## Data Source

### Open-Meteo S3

```
Bucket:  s3://openmeteo (us-west-2)
Path:    data_spatial/ecmwf_ifs/{YYYY}/{MM}/{DD}/{HH}00Z/{param}/{timestamp}.om
Latest:  data_spatial/ecmwf_ifs/latest.json
```

**Cost:** AWS Open Data Sponsorship — egress free.

### .om File Format

- Open-Meteo proprietary format, cloud-optimized
- Supports HTTP range requests
- ~500KB-4MB per variable per timestep
- Compressed chunks, P4NZDEC encoding

### Native WASM Decoder

Custom decoder (`om-file-adapter.ts`):

```typescript
// Direct WASM access
import { initOmWasm, streamOmVariable } from './adapters/om-file-adapter';

await initOmWasm(wasmBinary);
const result = await streamOmVariable(url, 'temperature_2m', slices, onChunk);
// result.data: Float32Array (6,599,680 points)
```

**Range request sequence:**
1. Suffix range → trailer (file structure)
2. Root metadata → variable list
3. Index blocks → chunk locations
4. Data slices → compressed chunks (10 parallel fetches)

---

## O1280 Gaussian Grid

ECMWF's native octahedral reduced Gaussian grid:

| Property | Value |
|----------|-------|
| Latitude rings | 2560 (1280 pole-to-equator) |
| Total points | 6,599,680 |
| Resolution | ~9km at equator |
| Points per ring | `4 * ring + 16` (ring 1..1280) |

**Not a rectangle.** Irregular distribution — denser at equator.

### GPU Lookup

Binary search for ring, then longitude index:

```wgsl
fn latlon_to_cell(lat: f32, lon: f32) -> u32 {
    let ring = binary_search_ring(lat, gaussian_lats);
    let n_points = 4u * ring_from_pole + 16u;
    let lon_index = u32(lon_normalized / TAU * f32(n_points));
    return ring_offsets[ring] + lon_index;
}
```

---

## Service Architecture

### Core Services

| Service | Responsibility |
|---------|----------------|
| `ConfigService` | App configuration, layer definitions |
| `StateService` | View state (time, position), URL sync |
| `OptionsService` | User preferences, IDB persistence |
| `TimestepService` | S3 discovery, cache state tracking |
| `QueueService` | Download queue, bandwidth tracking |
| `SlotService` | GPU buffer slot management |
| `OmService` | WASM decoder, worker pool |
| `RenderService` | Animation loop, layer coordination |
| `PaletteService` | Color palettes, dynamic loading |

### Reactive Signals

Using `@preact/signals-core`:

```typescript
// State flows reactively
const viewState = signal<ViewState>({ time, lat, lon, altitude });

effect(() => {
  const { time } = stateService.viewState.value;
  queueService.onTimeChange(time);  // triggers data fetching
});
```

---

## Rendering Pipeline

### Multi-Pass Architecture

**Compute Passes (geometry layers):**

*Pressure pipeline:*
1. Regrid O1280 → 360×181 equirectangular
2. Gaussian smoothing (configurable passes)
3. Marching squares → contour vertices
4. Prefix sum → compact vertex buffer

*Wind pipeline:*
1. Particle position update (velocity field sampling)
2. Trail history shift
3. Fade computation

**Render Pass 1 (Main):** Globe rendering
- Ray-sphere intersection
- Weather texture sampling (temp, rain, clouds, humidity)
- Pressure contour line rendering
- Wind particle/trail rendering
- Layer compositing
- Grid lines + SDF text labels

**Render Pass 2 (Post):** Atmosphere blend
- Sun/sky scattering (precomputed LUTs)
- Tone mapping
- Final output

### Shader Structure

```
src/render/shaders/
├── master-main.wgsl    # includes for main pass
├── master-post.wgsl    # includes for post pass
├── common.wgsl         # shared utilities
├── base.wgsl           # basemap sampling
├── temp.wgsl           # temperature layer
├── rain.wgsl           # precipitation layer
├── wind-*.wgsl         # wind compute + render
├── press-*.wgsl        # pressure pipeline
├── sun-*.wgsl          # atmosphere scattering
├── grid.wgsl           # lat/lon grid
└── grid-text.wgsl      # SDF text labels
```

Build: `wgsl-plus` concatenates → `zero-main.wgsl`, `zero-post.wgsl`

### GPU Buffers

| Buffer | Size | Purpose |
|--------|------|---------|
| Weather slot | 26.4 MB | 6.6M × f32 per timestep |
| Slot array | 8 slots × layer | Sliding window cache |
| Gaussian LUTs | 20 KB | Ring latitudes + offsets |
| Atmosphere LUTs | 6-12 MB | Precomputed scattering |
| Grid text | 128 KB | Character positions |

---

## Data Flow

### Bootstrap Sequence

```
1. CAPABILITIES  → WebGPU check, core detection
2. CONFIG        → Load options from IDB
3. DISCOVERY     → Fetch latest.json, enumerate runs
4. ASSETS        → Basemap, palettes, WASM binary
5. GPU_INIT      → Create device, pipelines, buffers
6. DATA          → Priority timesteps (current ±2)
7. ACTIVATE      → Start render loop
```

### Runtime Data Flow

```
Time change
    ↓
TimestepService.getWindowTasks()
    ↓
QueueService.onParamChange()
    ↓
WorkerPool.fetch() → [4 parallel WASM decoders]
    ↓
SlotService.receiveData()
    ↓
GPU buffer upload
    ↓
RenderService.render() → screen
```

---

## Caching

### Service Worker Cache

Per-layer range request caching:

```javascript
// Cache key: path + range bytes
const cacheKey = `https://om-cache${path}?range=${range}`;

// Cache validity
const PAST_MAX_AGE = 30 * 24 * 3600 * 1000;   // 30 days (reanalysis)
const FUTURE_MAX_AGE = 7 * 24 * 3600 * 1000;  // 7 days (forecasts)
```

### GPU Slot Cache

Sliding window per layer:
- 8 timestep slots per weather layer
- LRU eviction outside data window
- Abort in-flight for out-of-window timesteps

---

## UI Components

Mithril-based UI:

```
src/components/
├── timebar/           # Time navigation
│   ├── timebar-panel  # Container + interactions
│   └── timebar-canvas # Canvas rendering
├── options-dialog.ts  # Settings modal
├── layers-panel.ts    # Layer toggles
├── about-dialog.ts    # Credits, version
├── perf-panel.ts      # GPU timing display
└── queue-panel.ts     # Download progress
```

---

## Performance

### Targets

| Metric | Target | Actual |
|--------|--------|--------|
| Frame time | <16ms | ~8ms (M4) |
| Timestep decode | <500ms | ~200ms (4 workers) |
| Bootstrap | <10s | ~8s |
| GPU memory | <1GB | ~600MB |

### Optimizations

- Worker pool for parallel WASM decoding
- Range request streaming (10 slices)
- GPU timestamp queries for profiling
- Abort signals for cancelled fetches
- SW cache for repeat visits

---

## File Structure

```
src/
├── main.ts                 # Entry point
├── app.ts                  # Mithril app setup
├── adapters/
│   └── om-file-adapter.ts  # WASM .om decoder
├── bootstrap/
│   ├── orchestrator.ts     # Bootstrap sequence
│   ├── phases.ts           # Individual phases
│   └── service-container.ts
├── components/             # Mithril UI components
├── config/
│   ├── types.ts            # Layer/param types
│   └── defaults.ts         # Default configuration
├── render/
│   ├── globe-renderer.ts   # Main renderer
│   ├── pressure-layer.ts   # Pressure compute
│   ├── wind-layer.ts       # Wind particles
│   ├── atmosphere-luts.ts  # Scattering tables
│   └── shaders/            # WGSL sources
├── schemas/
│   └── options.schema.ts   # Options validation
├── services/               # 19 service modules
├── styles/                 # CSS
├── utils/                  # Helpers
└── workers/
    └── decompress.worker.ts

public/
├── sw.js                   # Service worker
├── manifest.json           # PWA manifest
├── om-decoder.wasm         # WASM binary
├── atmosphere/             # Precomputed LUTs
├── om1280/                 # Gaussian grid LUTs
└── images/
    ├── basemaps/           # Cubemap faces
    └── palettes/           # Color ramps

~16,000 lines TypeScript
```

---

## References

- [ECMWF Octahedral Grid](https://confluence.ecmwf.int/display/FCST/Introducing+the+octahedral+reduced+Gaussian+grid)
- [Open-Meteo AWS Open Data](https://github.com/open-meteo/open-data)
- [WebGPU Spec](https://www.w3.org/TR/webgpu/)
- [zero-doc-open-meteo-data-gridded](zero-doc-open-meteo-data-gridded) — .om format analysis
