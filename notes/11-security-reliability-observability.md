# 11 - Security, Reliability, Observability

## 1. Secure Coding Basics

- Validate all external input.
- Use parameterized DB queries.
- Escape/encode output where needed.
- Never hardcode secrets.

## 2. Auth Security

- Store passwords with strong hashing algorithms.
- Implement token/session expiration and rotation.
- Apply least privilege access rules.

## 3. Common Vulnerabilities

- Injection attacks
- Broken access control
- Sensitive data exposure
- Insecure deserialization

## 4. Secrets Management

- Use environment variables or secret managers.
- Rotate credentials and keys regularly.

## 5. Reliability Engineering Basics

- Timeouts everywhere for network calls.
- Retry with backoff and jitter.
- Idempotency for retry-safe operations.

## 6. Graceful Degradation

- Define fallback behavior when dependencies fail.
- Fail fast for unrecoverable paths.

## 7. Logging Strategy

- Structured logs with correlation IDs.
- Do not log secrets or PII without policy controls.

## 8. Metrics and Alerts

- Track latency, throughput, error rate, saturation.
- Build actionable alerts (low noise, high signal).

## 9. Tracing and Debuggability

- Distributed tracing for multi-service workflows.
- Correlate trace IDs with logs and metrics.

## 10. Incident Mindset

- Detect quickly.
- Mitigate safely.
- Write postmortems with concrete follow-up actions.

## Mini-Labs

1. Add request correlation IDs across logs.
2. Implement retry+timeout wrapper with tests.
3. Threat-model a small API and fix top 3 risks.
