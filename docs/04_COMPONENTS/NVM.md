# NVM: Non-Volatile Memory

## Overview

The **Non-Volatile Memory (NVM)** component provides persistent, geometry-aware storage for HyperSync. It handles data persistence, checkpointing, and recovery with support for multiple storage backends.

> **Note:** NVM stands for **Non-Volatile Memory**, not "NVS". It is the persistence layer that works with HVS for vector storage.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  Non-Volatile Memory                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Storage   │  │  Checkpoint │  │     Recovery        │  │
│  │   Backends  │  │  Manager    │  │     Engine          │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         │                │                    │              │
│  ┌──────┴────────────────┴────────────────────┴──────┐      │
│  │              Query DSL & Index Layer               │      │
│  └────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

## Core Capabilities

### 1. Storage Backends
- **In-Memory**: Fast, volatile storage for testing
- **File-Based**: Local filesystem persistence
- **SQLite**: Embedded database for structured queries
- **Distributed**: Network-accessible storage (future)

### 2. Checkpointing
- **Automatic**: Periodic checkpointing with configurable intervals
- **Manual**: Explicit checkpoint triggers
- **Incremental**: Delta-based checkpoints for efficiency

### 3. Recovery
- **Crash Recovery**: Automatic state restoration after failure
- **Point-in-Time**: Restore to specific checkpoint
- **Partial Recovery**: Restore specific components

## Storage Model

### Vector Storage
```python
# Store vector with metadata
nvm.store(
    key="agent_state_001",
    vector=[0.1, 0.2, 0.3],
    metadata={"agent_id": "agent_001", "timestamp": 1234567890}
)

# Retrieve vector
data = nvm.retrieve("agent_state_001")
```

### Checkpoint Management
```python
# Create checkpoint
checkpoint_id = nvm.checkpoint()

# List checkpoints
checkpoints = nvm.list_checkpoints()

# Restore from checkpoint
nvm.restore(checkpoint_id)
```

## Query DSL

NVM provides a query DSL for efficient data retrieval:

```python
# Query by metadata
results = nvm.query({
    "metadata.agent_id": "agent_001",
    "timestamp": {">=": 1234560000}
})

# Geometric queries (vectors within radius)
nearby = nvm.geometric_query(
    center=[0.1, 0.2, 0.3],
    radius=0.1,
    geometry="poincare_ball"
)
```

## Kernel Layers

| Layer | Operations | Complexity |
|-------|------------|------------|
| **Primitive** | Store, retrieve, delete | O(1) |
| **Algorithmic** | Query, index update | O(log n) |
| **Pipeline** | Batch operations, checkpoint | O(n) |

## Integration Points

| Component | Integration |
|-----------|-------------|
| **HVS** | HVS uses NVM for vector persistence |
| **AGUA** | AGUA coordinates checkpoint timing |
| **SDL** | SDL uses NVM for semantic data storage |
| **MOM** | MOM uses NVM for orchestration state |

## Configuration

```yaml
nvm:
  backend: sqlite
  checkpoint_interval: 60s
  max_checkpoints: 10
  compression: true
  
  sqlite:
    path: ./data/hypersync.db
    pool_size: 5
```

## Performance Characteristics

- **Write Latency**: < 1ms for single vector
- **Read Latency**: < 0.5ms for indexed lookup
- **Checkpoint Size**: ~10MB per 100K vectors
- **Recovery Time**: < 5s for typical state

## Determinism Guarantees

| Operation | Tier | Notes |
|-----------|------|-------|
| Store | D0 | Bit-exact when key and value specified |
| Query | D1 | Results may vary in order |
| Checkpoint | D0 | Deterministic checkpoint IDs |

## See Also

- [HVS (Hyper Vector System)](./HVS.md) - Vector operations layer
- [HVS_NVM Integration](./HVS_NVM.md) - How HVS and NVM work together
- [State Management](../03_ARCHITECTURE/STATE_MANAGEMENT.md) - Overall state architecture
