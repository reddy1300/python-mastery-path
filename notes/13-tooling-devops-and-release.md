# 13 - Tooling, DevOps, And Release Engineering

## 1. Project Standards

- Formatter, linter, type checker, test runner.
- Enforce standards with pre-commit hooks.

## 2. Build and Dependency Strategy

- Pin production dependencies responsibly.
- Separate runtime and dev dependencies.

## 3. CI Pipeline Design

- Run lint, type checks, tests, and security scans.
- Fail fast on broken quality gates.

## 4. Docker Basics For Python

- Reproducible runtime environment.
- Small base images and multi-stage builds.

## 5. Configuration Management

- Environment-specific config management.
- Twelve-factor principles where applicable.

## 6. Release Process

- Semantic versioning strategy.
- Changelog discipline.
- Rollback plan for failed deployments.

## 7. Deployment Patterns

- Blue/green and canary basics.
- Health checks and readiness/liveness probes.

## 8. Operational Runbooks

- Standard playbooks for common failures.
- Escalation and ownership clarity.

## 9. Dependency and Supply Chain Security

- Vulnerability scanning.
- Signed artifacts and trusted sources where possible.

## 10. Team Engineering Habits

- Code reviews with checklists.
- Technical design docs for non-trivial changes.

## Mini-Labs

1. Create local CI script matching pipeline checks.
2. Containerize one Python service.
3. Draft release checklist with rollback steps.
