# 03 - Data Model And OOP

## 1. Python Object Model Basics

- Everything is an object.
- Classes define object behavior and structure.
- Instances hold state (attributes).

## 2. Class Construction

- `__init__` initializes instance state.
- `self` is the current instance reference.
- Class attributes are shared across instances.
- Instance attributes are per-instance.

## 3. Dunder Methods (Special Methods)

Common methods:
- `__repr__`: developer-facing representation
- `__str__`: user-facing string
- `__len__`: length behavior
- `__eq__`: equality behavior
- `__lt__`: ordering behavior
- `__iter__`: iteration protocol
- `__contains__`: membership test

## 4. Encapsulation

- Public by convention: `name`
- Protected by convention: `_name`
- Name-mangled: `__name` (not true privacy, but stronger intent)
- Use properties to control access.

## 5. Property and Validation

- `@property` exposes method as attribute.
- Setter allows guarded updates.
- Ideal for validation and derived values.

## 6. Inheritance vs Composition

- Inheritance: "is-a" relationship.
- Composition: "has-a" relationship.
- Prefer composition when reuse is behavioral, not taxonomic.

## 7. Polymorphism

- Same interface, different implementations.
- Duck typing principle: if it behaves correctly, type is secondary.

## 8. Dataclasses

- Use `@dataclass` for data-centric classes.
- Auto-generates init/repr/eq by default.
- Great for clean domain models.

## 9. Static and Class Methods

- `@staticmethod`: utility logically under class namespace.
- `@classmethod`: receives class (`cls`), useful for alternative constructors.

## 10. Design Principles

- Single Responsibility: one reason to change.
- Keep classes small and cohesive.
- Prefer explicit interfaces.
- Write methods that return predictable types.

## Practice Checklist

- Create a `BankAccount` class with validation.
- Implement `Rectangle` with area/perimeter properties.
- Build a `Library` + `Book` composition model.
- Convert a manual class to `@dataclass`.
