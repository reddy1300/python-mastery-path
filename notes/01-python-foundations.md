# 01 - Python Foundations (Pinpoint Notes)

## 1. What Python Is

- Python is an interpreted, high-level, general-purpose language.
- CPython (the main implementation) compiles `.py` to bytecode, then runs it on a virtual machine.
- Python emphasizes readability and developer productivity.

## 2. Running Python

- REPL: interactive prompt for quick testing.
- Script mode: run files (`python file.py`).
- Module mode: run module (`python -m package.module`).

## 3. Syntax Essentials

- Indentation defines blocks; no braces.
- Statements usually end by newline.
- `#` starts comments.
- Triple quotes create multiline strings/docstrings.

## 4. Variables, Names, and Objects

- Python variables are names bound to objects, not fixed memory boxes.
- Assignment rebinds names.
- `id(obj)` shows identity in CPython context.
- `type(obj)` returns runtime type.

Example:
- `x = 10`, then `x = "hi"` is valid because names are dynamic.

## 5. Built-in Data Types

- Numeric: `int`, `float`, `complex`
- Boolean: `bool`
- Text: `str`
- Sequence: `list`, `tuple`, `range`
- Set: `set`, `frozenset`
- Mapping: `dict`
- Binary: `bytes`, `bytearray`, `memoryview`
- Null object: `NoneType` (`None`)

## 6. Mutability

- Mutable: `list`, `dict`, `set`, `bytearray`
- Immutable: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`
- Mutability affects aliasing bugs and function side effects.

## 7. Operators

- Arithmetic: `+ - * / // % **`
- Comparison: `== != < <= > >=`
- Logical: `and or not`
- Identity: `is`, `is not` (object identity)
- Membership: `in`, `not in`
- Bitwise: `& | ^ ~ << >>`

Rule:
- Use `==` for value equality.
- Use `is` for identity checks (commonly `is None`).

## 8. String Fundamentals

- Strings are immutable Unicode sequences.
- Useful methods: `.strip()`, `.split()`, `.join()`, `.replace()`, `.lower()`, `.upper()`, `.find()`.
- f-strings are preferred for formatting:
  - `f"Total: {total:.2f}"`

## 9. Input and Output

- `input()` always returns `str`.
- Convert explicitly: `int(input(...))`.
- `print(*args, sep=" ", end="\n")`.

## 10. Type Conversion

- `int("10")`, `float("2.3")`, `str(123)`, `list("abc")`.
- Unsafe conversion raises `ValueError` or `TypeError`.

## 11. Truthiness

Falsy values:
- `False`, `None`, `0`, `0.0`, `0j`, `""`, `[]`, `{}`, `set()`, `range(0)`
Everything else is truthy unless custom class overrides behavior.

## 12. Good Habits From Day 1

- Use meaningful names.
- Keep functions short and single-purpose.
- Prefer explicit code over "smart" one-liners.
- Validate input before using it.
- Read tracebacks carefully.

## Practice Checklist

- Build a calculator with input validation.
- Write a temperature converter.
- Reverse words in a sentence.
- Count vowels and consonants.
- Parse and summarize a comma-separated string.
