> Brief description of what this service does.

**Key principle:** One sentence describing the service's core responsibility.

## Responsibilities

1. **First responsibility** - Brief explanation
2. **Second responsibility** - Brief explanation
3. **Third responsibility** - Brief explanation

## Reactive Signals

> Remove this section if service has no signals.

| Signal | Type | Purpose |
|--------|------|---------|
| `signalName` | `Signal<Type>` | What it tracks |

## Data Flow

```
Input/trigger
    ↓
Processing step
    ↓
Output/effect
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│ ServiceName                                              │
│                                                          │
│  ┌─────────────┐    ┌─────────────┐                     │
│  │ Component   │───►│ Component   │                     │
│  └─────────────┘    └─────────────┘                     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Key Methods

| Method | Purpose |
|--------|---------|
| `methodName()` | What it does |
| `otherMethod()` | What it does |

## Configuration

> Remove if no configurable options.

| Option | Source | Effect |
|--------|--------|--------|
| `option.path` | OptionsService | What changes |

## Related Services

| Service | Relationship |
|---------|-------------|
| **ServiceA** | How they interact |
| **ServiceB** | How they interact |

## Usage Example

```typescript
// Brief code example showing typical usage
service.doSomething();
```
