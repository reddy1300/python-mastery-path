# 04 - Modules, Packages, And File Work

## 1. Modules and Imports

- A module is a `.py` file.
- A package is a directory containing Python modules (often with `__init__.py`).
- Import forms:
  - `import module`
  - `from module import name`
  - `import module as alias`

Guidelines:
- Keep imports at top.
- Avoid `from module import *`.

## 2. Import System Basics

- Python checks `sys.path` for modules.
- Import executes module top-level code once, then caches in `sys.modules`.
- Circular imports are a common design smell.

## 3. Project Structure

Recommended layout:
- `src/your_package/`
- `tests/`
- `README.md`
- `pyproject.toml`

## 4. Virtual Environments

- Create: `python -m venv .venv`
- Activate (PowerShell): `.venv\Scripts\Activate.ps1`
- Isolate dependencies per project.

## 5. File I/O

- Use `with open(...) as f:` for safe closing.
- Modes: `r`, `w`, `a`, `x`, `b`, `t`, `+`.
- Always specify encoding for text files (`encoding="utf-8"`).

## 6. Paths

- Prefer `pathlib.Path` over raw strings.
- Use `Path` joins (`base / "file.txt"`), existence checks, and globbing.

## 7. JSON and CSV

- JSON: `json.load`, `json.dump`.
- CSV: `csv.reader`, `csv.DictReader`, `csv.writer`.
- Validate data when reading external files.

## 8. Packaging Basics

- `pyproject.toml` stores project metadata and build system.
- Install in editable mode for development:
  - `pip install -e .`

## 9. Logging Foundation

- Use `logging` instead of heavy `print` debugging.
- Levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.

## Practice Checklist

- Build a multi-module CLI app.
- Read CSV and produce JSON summary.
- Write logs for a file processing script.
- Package a reusable utility module.
