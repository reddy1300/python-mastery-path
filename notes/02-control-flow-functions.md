# 02 - Control Flow And Functions

## 1. Conditional Execution

- `if`, `elif`, `else` choose paths.
- Conditions evaluate truthiness.
- Avoid deeply nested branches; use guard clauses.

## 2. Looping

- `for` iterates over iterables.
- `while` repeats while condition is true.
- Loop control: `break`, `continue`, `pass`.
- `for-else` executes `else` only if loop did not `break`.

## 3. Range and Enumeration

- `range(stop)`, `range(start, stop, step)`
- `enumerate(iterable, start=0)` gives index + value.

## 4. Functions Deep Dive

Definition:
- `def name(params): ...`

Key ideas:
- Functions are first-class objects.
- Explicit `return` ends function; no return means `None`.
- Docstrings describe behavior and contracts.

## 5. Parameter Types

- Positional
- Keyword
- Default values
- Variadic positional: `*args`
- Variadic keyword: `**kwargs`
- Positional-only (`/`) and keyword-only (`*`) parameters

## 6. Scope Rules (LEGB)

- Local
- Enclosing
- Global
- Built-in

Keywords:
- `global` rebinding module-level name
- `nonlocal` rebinding enclosing function name

## 7. Lambda and Higher-Order Functions

- `lambda` for short anonymous functions.
- Higher-order functions accept/return functions.
- Common built-ins: `map`, `filter`, `sorted(key=...)`.

## 8. Comprehensions

- List: `[expr for x in seq if cond]`
- Set: `{expr for x in seq}`
- Dict: `{k: v for ...}`
- Generator: `(expr for x in seq)`

Guideline:
- Keep comprehension readable; otherwise use normal loops.

## 9. Recursion Basics

- Function calling itself.
- Needs base case + progress toward base case.
- Python recursion depth is limited.

## 10. Practical Patterns

- Input validation loops
- Sentinel-controlled loops
- Table-driven logic using dict dispatch

## Practice Checklist

- Prime number checker
- FizzBuzz variations
- Password validator function
- Recursive factorial and Fibonacci
- Custom `map` and `filter` practice
