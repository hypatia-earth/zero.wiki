GPU slot management for timestep data. Manages loading weather data into GPU buffer slots and activating the correct slots for rendering.

**Key principle:** QueueService drives data fetching; SlotService manages where data goes.

## Responsibilities

1. **LayerStore management** - GPU buffer allocation per weather layer
2. **ParamSlots tracking** - Which timesteps are in which slots
3. **Shader activation** - Tell RenderService which slots to use
4. **Data receipt** - Accept decoded data from QueueService

## User Interactions

SlotService reacts to changes in `StateService.viewState` and `OptionsService.options` signals.

### Keyboard

| Input | Action | Effect |
|-------|--------|--------|
| Arrow Left/Right | ±1 hour | StateService.setTime() → QueueService fetches missing |
| Shift + Arrow | ±10 minutes | Same |
| Alt + Arrow | ±24 hours | Same |

Source: `keyboard-service.ts` → `stateService.setTime(newTime)`

### Mouse (Timebar)

| Input | Action | Effect |
|-------|--------|--------|
| Click on timebar | Jump to time | Updates `stateService.viewState.time` |
| Drag on timebar | Scrub time | Updates time continuously |

Source: `timebar-panel.ts` → `stateService.setTime(time)`

### Options (UI Panels)

| Option | Source | Effect |
|--------|--------|--------|
| `layer.enabled` | Layers panel toggle | QueueService starts/stops fetching |
| `gpu.timeslotsPerLayer` | Options dialog | Resizes LayerStores and ParamSlots |
| `pressure.resolution` | Options dialog | Triggers regrid via RenderService |

## Data Flow

```
Time/Options change
    ↓
StateService.viewState / OptionsService.options
    ↓
QueueService.qsParams (computed)
    ↓
QueueService.onParamChange()
    ↓
TimestepService.getWindowTasks()
    ↓
WorkerPool.fetch() → WASM decode
    ↓
SlotService.receiveData(layer, timestep, slabIndex, data)
    ↓
LayerStore.upload() → GPU buffer
    ↓
SlotService.activateIfReady()
    ↓
RenderService.setLayerSlots()
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│ SlotService                                             │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐                     │
│  │ ParamSlots  │    │ LayerStore  │                     │
│  │ (per layer) │    │ (per layer) │                     │
│  │             │    │             │                     │
│  │ - wanted    │    │ - GPU bufs  │                     │
│  │ - loaded    │    │ - upload()  │                     │
│  │ - slot map  │    │ - getSlot() │                     │
│  └─────────────┘    └─────────────┘                     │
│                                                         │
│  receiveData() ──────► upload ──────► activateIfReady() │
└─────────────────────────────────────────────────────────┘
```

## Slot Management

- **8 slots per layer** (configurable via options)
- **Sliding window** around current time
- **LRU eviction** for out-of-window timesteps
- **Multi-slab support** - wind has U+V slabs per timestep

## Related Services

| Service | Relationship |
|---------|-------------|
| **StateService** | Source of view time |
| **OptionsService** | Layer enables, slot count |
| **QueueService** | Calls `receiveData()` with decoded data |
| **TimestepService** | Timestep URL/date conversions |
| **RenderService** | Receives activated slot info |
| **ConfigService** | Layer/param definitions |
