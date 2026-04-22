Reactive download orchestrator. Manages weather data fetching based on current view state.

**Key principle:** QueueService drives all data fetching. It decides what to download, when, and in what order.

## Responsibilities

1. **Reactive queue** - Responds to time/layer changes automatically
2. **Priority ordering** - Current time first, then by strategy
3. **Abort management** - Cancel out-of-window downloads
4. **Bandwidth tracking** - ETA calculation, throughput stats
5. **Worker coordination** - Dispatch to OmService worker pool
6. **Adaptive concurrency** - Finds optimal parallel download count

## Reactive Parameters

QueueService watches 5 parameters via `qsParams` computed signal:

| Parameter | Source | Effect |
|-----------|--------|--------|
| `time` | StateService | Shifts data window, aborts out-of-window |
| `poolSize` | Options | Max parallel workers |
| `numSlots` | Options | Data window size |
| `activeLayers` | LayerService | Which layers to fetch |
| `strategy` | Options | `alternate` or `future-first` ordering |

## Data Flow

```
User changes time/options
    |
qsParams computed signal updates
    |
effect() triggers onParamChange()
    |
TimestepService.getWindowTasks()
    |
Abort out-of-window in-flight tasks
    |
Merge new tasks into queue
    |
Sort by strategy (current time first)
    |
processTaskQueue() -> startTask()
    |
OmService.fetch() via WorkerPool
    |
onTaskComplete() -> SlotService.receiveData()
```

## Task Types: Fast vs Slow

Every task goes through the worker pool for WASM decompression. The distinction is network impact:

| Type | Condition | Limit | Purpose |
|------|-----------|-------|---------|
| **Fast** | Timestep in SW cache | `poolSize` only | Cache hit, no network wait |
| **Slow** | Cache miss | `adaptive.getMaxSlow()` | Network fetch, concurrency-controlled |

**Priority order:** Current timestep first, then fast (cached), then slow (network).

Both types compete for worker pool slots (`poolSize`). Fast tasks always start if a worker is available. Slow tasks are additionally gated by the adaptive concurrency limit.

## Adaptive Concurrency

`AdaptiveConcurrency` dynamically finds the optimal number of parallel network downloads.

### Why

- A single download may only use a fraction of available bandwidth due to WASM decode gaps between HTTP range slices
- More concurrent downloads fill those gaps, increasing aggregate throughput
- But too many connections split bandwidth without benefit
- The optimal number depends on network speed, CPU speed, and file sizes

### Algorithm

1. Start at **min** concurrent slow tasks (configurable, default 4)
2. After 3 completed slow tasks, record median throughput
3. Probe +1 concurrent, discard 2 warmup completions (tasks from old level)
4. Measure 3 more completions at new level
5. **Keep** if throughput improved beyond dynamic threshold
6. **Back off** if no improvement, retry on next measurement cycle
7. **Reset** to min when queue goes idle

### Dynamic Threshold

The improvement threshold scales with concurrency level: `1 + 0.5 / N`

Going from 2->3 needs 25% improvement (theoretical max: 50%).
Going from 7->8 needs 7% improvement (theoretical max: 14%).

This prevents premature capping at higher levels where gains are smaller.

### Bandwidth Measurement

The controller tracks its own chunk samples, separate from the global stats:
- 5-second rolling window (shorter than global 10s for responsiveness)
- Samples reset on level transitions to avoid carryover contamination
- Median of readings at each level reduces snapshot noise

### Options

| Option | Default | Range | Description |
|--------|---------|-------|-------------|
| Min parallel downloads | 4 | 2-8 | Starting concurrent network requests |
| Max parallel downloads | 12 | 8-16 | Upper limit for adaptive probing |
| Worker pool size | 10 | — | Decoder threads (hard cap on all in-flight tasks) |

Options are reactive — changes take effect immediately via signal effect.

> **Worker pool dominates.** Every in-flight fetch holds a worker for its WASM decode, so the worker pool is a hard ceiling on total in-flight tasks. If `maxParallelDownloads > workerPoolSize` the extra downloads never materialize — they stall inside `WorkerPool` waiting for a thread. Effective concurrency is `min(maxParallelDownloads, workerPoolSize − fastInFlight)` for slow tasks on the reactive path, and `min(minDownloads, workerPoolSize)` on the bootstrap path. Default 10 workers + max 12 downloads means 10 is the real ceiling.

### Console Log

```
[Adaptive] reset (8/12)
```

## Perf Panel: Pool Display

The perf panel shows `pool: X/Y` where:

- **X** = slow tasks currently in flight (actual network downloads right now)
- **Y** = worker pool size (total decoder threads)

This shows real-time network utilization. X fluctuates as tasks complete and start. It may be lower than the adaptive limit when most tasks are fast (cached) or the worker pool is saturated by fast tasks.

## Task Lifecycle

```
+-----------------------------------------------------+
| QueueService                                        |
|                                                     |
|  +-----------+    +-----------+    +-----------+    |
|  | taskQueue |--->| inFlight  |--->| completed |    |
|  | (pending) |    | (Map)     |    |           |    |
|  +-----------+    +-----------+    +-----------+    |
|                         |                           |
|                  AbortController                    |
|                  (per task)                          |
+-----------------------------------------------------+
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
| `future-first` | Current -> future -> past |

Both start with current timestep, ensuring immediate render data.

## Bandwidth Tracking

`QueueStatsTracker` maintains a rolling window of byte samples for throughput calculation.

Exposed via `queueStats` signal:

| Field | Type | Description |
|-------|------|-------------|
| `bytesQueued` | number | Total pending bytes |
| `bytesCompleted` | number | Bytes downloaded this batch |
| `bytesPerSec` | number | Current throughput (NaN if insufficient data) |
| `etaSeconds` | number | Estimated time to completion (NaN if unknown) |
| `slowInFlight` | number | Current slow (network) tasks in flight |
| `itemsQueued` | number | Total pending + in-flight items |
| `status` | string | `'idle'` or `'downloading'` |

Used by `QueuePanel` for download progress and `PerfPanel` for pool display.

## Key Methods

| Method | Purpose |
|--------|---------|
| `initReactive()` | Start watching qsParams (after bootstrap) |
| `onParamChange()` | React to parameter changes |
| `processTaskQueue()` | Dispatch tasks respecting pool and adaptive limits |
| `startTask()` | Begin single fetch via OmService |
| `onTaskComplete()` | Deliver data to SlotService, feed adaptive controller |
| `clearTasks()` | Abort all, clear queue |
| `waitForIdle()` | Promise that resolves when queue empty |

## Bootstrap vs Reactive

Two parallel paths coexist. They share `OmService` and stats, but track in-flight fetches in separate maps because they serve different control flows.

| | Bootstrap path | Reactive path |
|---|---|---|
| Trigger | explicit call (`submitTimestepOrders`) | signal effect (`qsParams`) |
| Shape | awaitable Promise | fire-and-forget |
| Ordering | caller-supplied array + strategy sort | strategy sort over `taskQueue` |
| Concurrency | fixed at `minDownloads` | adaptive (`min`..`max`) |
| In-flight state | `bootstrapInFlight: Map<key, BootstrapInFlight>` | `inFlight: Map<key, InFlightTask>` |
| Key | `${param}:${timestep}` | `${param}:${timestep}:${slabIndex}` |
| Abort-on-submit | in-flight (param, timestep) not in new orders | in-flight task outside data window / inactive layer |
| Entry point | `slotService.initialize()` during bootstrap | `initReactive()` (after bootstrap) |

`initReactive`'s `isFirstRun` guard suppresses the first signal firing so the reactive path doesn't duplicate bootstrap work.

```typescript
// Bootstrap (explicit, awaitable, parallel up to minDownloads)
await queueService.submitTimestepOrders(priorityOrders, onSlice);

// Runtime (reactive, parallel, adaptive)
queueService.initReactive(); // starts effect watching
```

### Bootstrap path: per-task tracking

Each in-flight bootstrap fetch owns its own record:

```typescript
interface BootstrapInFlight {
  queued: QueuedTimestepOrder; // order + callbacks
  abort: AbortController;      // per-task abort
  expectedBytes: number;       // set on preflight (actual HTTP size)
  actualBytes: number;         // accumulated from onChunk
}
```

Per-task isolation keeps parallelism correct:

- **Byte counting**: chunk callback closes over the record, `rec.actualBytes += bytes`. `updateStats()` aggregates across all records + the (separate) file-order scalars.
- **Compression learning**: `learnCompressionRatio(rec.expectedBytes, rec.actualBytes)` fires on each successful completion — previously only reached via the file-order path.
- **Error isolation**: try/catch/finally per task. `AbortError` logs; other errors log + continue. Siblings are unaffected. Record always deleted in `finally`.
- **Abort-on-submit**: `submitTimestepOrders` iterates `bootstrapInFlight` and aborts entries whose (param, timestep) is absent from the new order set. Filters incoming orders against in-flight keys so they aren't re-enqueued.

### Reactive path: adaptive concurrency

See [Adaptive Concurrency](#adaptive-concurrency) above. The reactive path uses fast/slow task classification and the adaptive probing algorithm, which the bootstrap path does not.

## Related Services

| Service | Relationship |
|---------|-------------|
| **StateService** | Source of current time |
| **OptionsService** | Layers, pool size, strategy, download limits |
| **TimestepService** | `getWindowTasks()` for missing data |
| **OmService** | Worker pool for fetch/decode |
| **SlotService** | Receives completed data |
| **LayerService** | Active layers and params |
| **PerfService** | Pool display updates |
