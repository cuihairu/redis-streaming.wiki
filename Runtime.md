# Runtime Engine

Module: `runtime/`

Execution runtime for stream graphs, scheduling, and operator lifecycle.

## Status
- ✅ Minimal in-memory runtime (single-thread; for tests/examples)
- 🚧 Watermark/timers/window/checkpoint barriers are not wired end-to-end yet

## Scope
- 提供 `core` 层 API 的最小可执行实现：`StreamExecutionEnvironment` + 基础算子链
- 目标：后续演进为可调度/可扩展的执行引擎（Task/Operator 生命周期、资源管理等）

## Supported API (in-memory)
- `StreamExecutionEnvironment#fromElements/fromCollection/addSource`
- `DataStream#map/filter/flatMap/keyBy/addSink/print`
- `KeyedStream#getState/process/reduce`（keyed state 为内存态）

## Minimal Sample
```java
import io.github.cuihairu.redis.streaming.runtime.StreamExecutionEnvironment;

StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();

env.fromElements(1, 2, 3, 4)
        .filter(v -> v % 2 == 0)
        .map(v -> "even=" + v)
        .print("runtime> ");
```

## References
- Design.md
- Architecture.md
