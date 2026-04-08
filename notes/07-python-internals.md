# 07 - Python Internals And Runtime

## 1. CPython Execution Pipeline

- Source code (`.py`) is parsed into AST.
- AST compiles to bytecode.
- Python Virtual Machine executes bytecode.
- Use `dis` module to inspect bytecode.

Deep usage:
- Compare two equivalent-looking implementations and inspect bytecode cost.
- Learn why some constructs are faster/cleaner.

## 2. Namespaces, Frames, and Call Stack

- Each function call creates a frame object.
- Names resolve through LEGB.
- Stack traces represent nested frame calls.

Deep usage:
- Debug complex bugs by reading frames and local variable state.

## 3. Memory Model

- Python uses automatic memory management with reference counting + cyclic GC.
- `gc` module helps inspect and tune garbage collection behavior.
- Object identity is separate from value equality.

Deep usage:
- Diagnose memory leaks caused by references, caches, globals, closures.

## 4. GIL (Global Interpreter Lock)

- In CPython, one thread executes Python bytecode at a time.
- Threads still help I/O-bound tasks.
- CPU-bound parallelism often needs multiprocessing/native extensions.

Deep usage:
- Decide when to use `threading`, `multiprocessing`, or `asyncio`.

## 5. Data Model Internals

- Special methods power Python protocols:
  - iteration, context management, arithmetic, comparison
- Operator behavior maps to dunder methods.

Deep usage:
- Build classes that behave naturally with built-ins and language syntax.

## 6. Descriptor Protocol

- `__get__`, `__set__`, `__delete__` define managed attributes.
- Functions are descriptors (method binding mechanism).

Deep usage:
- Build reusable field validation systems and typed attributes.

## 7. Metaclasses (Use Carefully)

- Class creation is itself customizable.
- Metaclasses can enforce class contracts at definition time.

Deep usage:
- Prefer class decorators or `__init_subclass__` before metaclasses.
- Use metaclasses only when the gain is clear.

## 8. Import Machinery Internals

- Imports involve finders, loaders, and cache.
- Module code executes on first import.

Deep usage:
- Prevent expensive import side effects.
- Reduce app startup time.

## 9. Bytecode and Performance Reality

- Micro-optimizations matter less than algorithmic choices.
- Benchmark using `timeit` and profile using `cProfile`.

Deep usage:
- Use evidence-based tuning, not assumptions.

## Mini-Labs

1. Disassemble three function styles with `dis`.
2. Create a descriptor class for validated positive integers.
3. Build a memory-leak demo and fix it.
