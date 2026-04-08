# 12 - Performance, Concurrency, Scaling

## 1. Performance Methodology

- Measure first, optimize second.
- Define SLO/SLA before tuning.

## 2. Profiling Toolkit

- `timeit` for micro-benchmarks.
- `cProfile` for call graph hotspots.
- Memory profilers for allocation analysis.

## 3. Algorithmic Thinking

- Time complexity and space complexity matter most.
- Use proper data structures for workload patterns.

## 4. Concurrency Model Selection

- `threading` for blocking I/O.
- `multiprocessing` for CPU-heavy tasks.
- `asyncio` for high-concurrency network I/O.

## 5. Async Production Concerns

- Cancellation handling.
- Backpressure control.
- Connection/session pooling.

## 6. Caching Strategy

- Local cache vs distributed cache.
- Cache invalidation and staleness policy.

## 7. DB Performance

- Query plan analysis.
- Batch operations and pagination.
- Avoid chatty data access patterns.

## 8. Horizontal Scaling Basics

- Stateless service design.
- Shared backing stores and queue-based offloading.

## 9. Queue and Worker Patterns

- Background jobs for slow tasks.
- Retry policy + dead-letter queues.

## 10. Capacity Planning

- Estimate load, define headroom, test under stress.

## Mini-Labs

1. Profile and optimize a slow script.
2. Build async producer/consumer pipeline.
3. Add cache to a read-heavy endpoint and measure impact.
