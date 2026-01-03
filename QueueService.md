Reactive download orchestrator. Manages weather data fetching based on current view state.

**Key principle:** QueueService drives all data fetching. It decides what to download, when, and in what order.

## Responsibilities

1. **Reactive queue** - Responds to time/layer changes automatically
2. **Priority ordering** - Current time first, then by strategy
3. **Abort management** - Cancel out-of-window downloads
4. **Bandwidth tracking** - ETA calculation, throughput stats
5. **Worker coordination** - Dispatch to OmService worker pool

## Reactive Parameters

QueueService watches 5 parameters via `qsParams` computed signal:

| Parameter | Source | Effect |
|-----------|--------|--------|
| `time` | StateService | Shifts data window, aborts out-of-window |
| `poolSize` | Options | Max parallel workers |
| `numSlots` | Options | Data window size |
| `activeLayers` | Options | Which layers to fetch |
| `strategy` | Options | `alternate` or `future-first` ordering |

```typescript
readonly qsParams = computed(() => ({
  time: this.stateService.viewState.value.time,
  poolSize: parseInt(opts.gpu.workerPoolSize, 10),
  numSlots: parseInt(opts.gpu.timeslotsPerLayer, 10),
  activeLayers: readyWeatherLayers.filter(p => opts[p].enabled),
  strategy: opts.dataCache.cacheStrategy,
}));
```

## Data Flow

```
User changes time/options
    ↓
qsParams computed signal updates
    ↓
effect() triggers onParamChange()
    ↓
TimestepService.getWindowTasks()
    ↓
Abort out-of-window in-flight tasks
    ↓
Merge new tasks into queue
    ↓
Sort by strategy (current time first)
    ↓
processTaskQueue() → startTask()
    ↓
OmService.fetch() via WorkerPool
    ↓
onTaskComplete() → SlotService.receiveData()
```

## Task Lifecycle

```
┌─────────────────────────────────────────────────────────┐
│ QueueService                                            │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ taskQueue   │───►│ inFlight    │───►│ completed   │  │
│  │ (pending)   │    │ (Map)       │    │             │  │
│  └─────────────┘    └─────────────┘    └─────────────┘  │
│                            │                            │
│                     AbortController                     │
│                     (per task)                          │
└─────────────────────────────────────────────────────────┘
```

### Task States

1. **Queued** - In `taskQueue`, waiting for worker
2. **In-flight** - In `inFlight` Map, being fetched/decoded
3. **Completed** - Data delivered to SlotService
4. **Aborted** - Cancelled (out-of-window or replaced)

## Download Strategies

| Strategy | Behavior |
|----------|----------|
| `alternate` | Past, future, past, future... around current |
| `future-first` | Current → future → past |

Both start with current timestep, ensuring immediate render data.

## Bandwidth Tracking

Rolling window of samples for throughput calculation:

```typescript
interface Sample {
  bytes: number;
  timestamp: number;
}

// Prune samples older than 5 seconds
// Calculate bytes/sec from recent window
```

Exposed via `queueStats` signal:
- `bytesQueued` - Total pending bytes
- `bytesCompleted` - Bytes downloaded this batch
- `bytesPerSec` - Current throughput
- `etaSeconds` - Estimated time to completion
- `status` - `'idle'` | `'downloading'`

## Key Methods

| Method | Purpose |
|--------|---------|
| `initReactive()` | Start watching qsParams (after bootstrap) |
| `onParamChange()` | React to parameter changes |
| `startTask()` | Begin single fetch via OmService |
| `onTaskComplete()` | Deliver data to SlotService |
| `clearTasks()` | Abort all, clear queue |
| `waitForIdle()` | Promise that resolves when queue empty |

## Bootstrap vs Reactive

**Bootstrap:** Explicit `submitTimestepOrders()` for priority data
**Runtime:** Automatic via `qsParams` effect

```typescript
// Bootstrap (explicit)
await queueService.submitTimestepOrders(priorityOrders, onSlice);

// Runtime (reactive)
queueService.initReactive(); // starts effect watching
```

## Related Services

| Service | Relationship |
|---------|-------------|
| **StateService** | Source of current time |
| **OptionsService** | Layers, pool size, strategy |
| **TimestepService** | `getWindowTasks()` for missing data |
| **OmService** | Worker pool for fetch/decode |
| **SlotService** | Receives completed data |
| **ConfigService** | Layer definitions |

## Stats Signal

UI components subscribe to `queueStats`:

```typescript
readonly queueStats = signal<QueueStats>({
  bytesQueued: 0,
  bytesCompleted: 0,
  bytesPerSec: undefined,
  etaSeconds: undefined,
  status: 'idle',
});
```

Used by `QueuePanel` for download progress display.
