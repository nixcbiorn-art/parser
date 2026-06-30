# CODE STYLE GUIDE

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Coding standards and conventions

---

## Python (Backend)

### Style
- Follow PEP 8
- Use `black` for formatting
- Use `flake8` for linting
- Max line length: 100 characters

### Tools
```bash
# Format
black src/

# Lint
flake8 src/

# Type check
mypy src/
```

### Naming
- `snake_case` for functions and variables
- `CamelCase` for classes
- `UPPER_SNAKE_CASE` for constants

---

## TypeScript (Frontend)

### Style
- Use ESLint + Prettier
- Follow Airbnb style guide
- Max line length: 100 characters

### Tools
```bash
# Format
pnpm format

# Lint
pnpm lint
```

### Naming
- `camelCase` for functions and variables
- `PascalCase` for components and classes
- `UPPER_SNAKE_CASE` for constants

---

## Commit Messages

Format: `type: subject`

Types:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Code style
- `refactor:` Code refactor
- `test:` Tests
- `chore:` Build, CI/CD

Example:
```
feat: add XML namespace support

Implement full XML namespace handling for DTD validation.
Closes #42
```

---

EOF: 2026-06-30
