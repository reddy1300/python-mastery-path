# 10 - Architecture And Design Patterns

## 1. Architectural Thinking

- Separate concerns: domain, application, infrastructure.
- Keep business logic independent from frameworks where practical.

## 2. Modular Design

- High cohesion, low coupling.
- Clear interfaces between modules.

## 3. Domain Modeling

- Entities, value objects, aggregates (when needed).
- Capture domain invariants in code.

## 4. Dependency Injection

- Depend on abstractions, not concrete implementations.
- Simplifies testing and swapping integrations.

## 5. Common Patterns In Python

- Factory
- Strategy
- Repository
- Adapter
- Facade

Use patterns for clarity, not for pattern-chasing.

## 6. Anti-Patterns

- God objects
- Circular dependencies
- Global mutable state
- Leaky abstractions

## 7. Monolith vs Microservices

- Start with modular monolith in most cases.
- Split services only with clear boundaries and operational maturity.

## 8. Event-Driven Basics

- Producers, consumers, event schemas.
- Idempotent consumers and retry/dead-letter strategy.

## 9. Refactoring Strategy

- Small safe steps with tests.
- Characterization tests before risky refactors.

## 10. Architecture Review Checklist

- Is each module responsibility clear?
- Are boundaries explicit?
- Is failure handling intentional?
- Is testability preserved?

## Mini-Labs

1. Refactor tangled module into layered architecture.
2. Implement strategy pattern for payment methods.
3. Introduce repository interface with fake test adapter.
