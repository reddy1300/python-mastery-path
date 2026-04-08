# 05 - Errors, Testing, And Debugging

## 1. Exception Model

- Exceptions are runtime error objects.
- Base class: `BaseException`; app code generally handles `Exception`.
- Use specific exception types.

## 2. Try/Except/Else/Finally

- `try`: risky code
- `except`: handle specific failures
- `else`: runs if no exception
- `finally`: runs always (cleanup)

## 3. Raising Exceptions

- Use `raise ValueError("...")` for invalid input/state.
- Chain exceptions when useful:
  - `raise CustomError(...) from e`

## 4. Custom Exceptions

- Create domain-level exception classes to express intent.
- Keep hierarchy simple and meaningful.

## 5. Debugging Workflow

1. Reproduce reliably.
2. Isolate smallest failing case.
3. Inspect state with debugger/logging.
4. Fix root cause, not symptom.
5. Add regression test.

## 6. Using a Debugger

- `breakpoint()` drops into debugger in Python 3.7+.
- Inspect variables, stack frames, and control flow.

## 7. Unit Testing Principles

- Test behavior, not implementation details.
- Small, deterministic tests.
- One main reason to fail per test.

## 8. Pytest Mindset (Even If Using Unittest)

- Arrange, Act, Assert pattern.
- Parametrized tests for multiple cases.
- Fixtures for reusable setup.

## 9. Test Coverage and Limits

- Coverage indicates tested lines, not guaranteed correctness.
- Combine coverage with edge-case design and code review.

## 10. Logging for Production

- Include context (request ID, user ID where relevant).
- Avoid leaking secrets in logs.
- Use structured logging where possible.

## Practice Checklist

- Write tests for a calculator module.
- Add input-validation exceptions.
- Reproduce and fix one intentional bug.
- Add logs and error handling to file parser.
