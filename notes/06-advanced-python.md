# 06 - Advanced Python

## 1. Iteration Protocol

- Iterable: object with `__iter__`.
- Iterator: object with `__next__` (stateful stream).
- StopIteration signals exhaustion.

## 2. Generators

- Generator functions use `yield`.
- Lazy and memory efficient.
- Can receive values via `.send()` in advanced use.

## 3. Decorators

- Function wrapping pattern.
- Used for logging, auth checks, timing, caching.
- Preserve metadata using `functools.wraps`.

## 4. Context Managers

- Manage setup/cleanup with `with`.
- Implement with `__enter__`/`__exit__` or `contextlib.contextmanager`.

## 5. Typing System

- Type hints improve readability and tooling.
- Use `typing` features: `Optional`, `Union`, `Protocol`, `TypedDict`, `Generic`.
- Type hints do not enforce types at runtime by default.

## 6. Functional Utilities

- `itertools` for fast iterator tools.
- `functools` for caching, partial application, reduction.

## 7. Concurrency Basics

- `threading`: good for I/O-bound tasks.
- `multiprocessing`: for CPU-bound workloads (separate processes).
- `asyncio`: cooperative concurrency for high-volume I/O workflows.

## 8. Async Fundamentals

- `async def`, `await`, event loop.
- Do not block event loop with heavy sync calls.
- Use `asyncio.gather` for concurrent tasks.

## 9. Performance and Profiling

- Measure first; do not guess.
- Use `timeit`, `cProfile`, and profiling visual tools.
- Optimize algorithms before micro-optimizations.

## 10. Memory Awareness

- Large lists can be replaced with generators/iterators.
- Know references and object lifetime impacts.

## Practice Checklist

- Create generator-based log parser.
- Build a timing decorator.
- Implement a custom context manager.
- Build async HTTP fetch workflow.
