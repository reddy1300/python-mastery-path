# 09 - API And Backend Engineering

## 1. HTTP Essentials

- Methods, status codes, headers, content negotiation.
- Idempotency and safe methods.

## 2. API Contract Design

- Resource modeling and route conventions.
- Request/response schemas and versioning policy.

## 3. Validation and Serialization

- Validate input at boundaries.
- Return clear, stable error formats.

## 4. Authentication and Authorization

- Authn: who are you?
- Authz: what can you do?
- Common options: session auth, token/JWT, OAuth integration.

## 5. Error Handling Strategy

- Centralized exception mapping.
- Use domain errors and transport-level error responses.

## 6. API Testing Pyramid

- Unit tests for business logic.
- Integration tests for DB/API interactions.
- Contract tests for client compatibility.

## 7. Pagination, Filtering, Sorting

- Offset vs cursor pagination trade-offs.
- Validate and cap query parameters.

## 8. Rate Limiting and Resilience

- Protect service from abuse.
- Timeouts, retries, circuit breakers for upstream calls.

## 9. Async vs Sync Backend Decisions

- Async helps high-concurrency I/O.
- Sync can be simpler and enough for many workloads.

## 10. Documentation

- Generate OpenAPI docs.
- Keep examples accurate and tested.

## Mini-Labs

1. Build CRUD API with auth and pagination.
2. Add standardized error response middleware.
3. Write integration tests for happy and failure paths.
