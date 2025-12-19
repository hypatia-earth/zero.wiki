GPU slot orchestration for timestep data. Manages loading weather data into GPU buffer slots and activating the correct slots for rendering.

## User Interactions

SlotService reacts to changes in `OptionsService.options` signal. These changes originate from:

### Keyboard

| Input | Action | Effect on SlotService |
|-------|--------|----------------------|
| Arrow Left/Right | ±1 hour | Computes new wanted timesteps, triggers fetch if missing |
| Shift + Arrow | ±10 minutes | Same as above |
| Alt + Arrow | ±24 hours | Same as above |

Source: `keyboard-service.ts` → `optionsService.update(d => { d.viewState.time = newTime })`

### Mouse (Timebar)

| Input | Action | Effect on SlotService |
|-------|--------|----------------------|
| Click on timebar | Jump to time | Updates `viewState.time` |
| Drag on timebar | Scrub time | Updates `viewState.time` continuously |

Source: `timebar-panel.ts` → `optionsService.update(d => { d.viewState.time = time })`

### Touch

Timebar does not have touch support yet.

### Options (UI Panels)

| Option | Source | Effect on SlotService |
|--------|--------|----------------------|
| `layer.enabled` | Layers panel toggle | Starts/stops fetching for layer |
| `gpu.timeslotsPerLayer` | Options dialog | Resizes LayerStores and ParamSlots |
| `pressure.resolution` | Options dialog | Triggers regrid via RenderService callback |

## Reactive Effects

SlotService sets up these effects in constructor:

1. **Main effect** (line 98): Watches `viewState.time` and `layer.enabled`
   - Computes wanted timesteps for each enabled layer
   - Activates shader if data ready

2. **Resize effect** (line 129): Watches `gpu.timeslotsPerLayer`
   - Resizes LayerStores (grow preserves data, shrink clears)
   - Grows/recreates ParamSlots

3. **Per-param subscriptions** (line 118): Watches `ps.wanted` signal
   - Debounced fetch trigger (200ms)
   - Only runs after bootstrap complete

## Data Flow

```
User Input
    ↓
OptionsService.update()
    ↓
options signal changes
    ↓
SlotService effect runs
    ↓
computeWanted() → WantedState
    ↓
activateIfReady() → shader activation
    ↓
ps.wanted.value = wanted
    ↓
debounced subscription
    ↓
fetchMissing() → QueueService
```

## Related Services

- **OptionsService**: Source of all reactive state
- **TimestepService**: Timestep URL/date conversions
- **QueueService**: Handles actual data fetching
- **RenderService**: Receives activated slot data
- **LayerStore**: Per-layer GPU buffer management
- **ParamSlots**: Per-layer slot state tracking
