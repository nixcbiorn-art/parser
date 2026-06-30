# TESTING POLICY

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Standards for testing across the project

---

## Test Categories

### Unit Tests
- Test individual functions/methods in isolation
- Mock external dependencies
- Target: 80%+ coverage per module
- Location: `tests/unit/`

### Integration Tests
- Test components working together
- Use real dependencies (or high-fidelity mocks)
- Location: `tests/integration/`

### End-to-End Tests
- Test full user workflows
- Use production-like environment
- Location: `tests/e2e/`

---

## Running Tests

```bash
# All tests
pytest

# Specific category
pytest tests/unit/
pytest tests/integration/

# Coverage report
pytest --cov=src/
```

---

## CI/CD Requirements

1. All tests must pass before merge
2. Coverage must not decrease
3. New code requires test coverage

---

EOF: 2026-06-30
