# SECURITY POLICY

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Security standards and practices

---

## Secrets Management

### Do NOT
- Commit API keys, passwords, tokens to repo
- Store secrets in code
- Log sensitive data

### Do
- Use `.env` files (git-ignored)
- Store secrets in GitHub Actions secrets
- Rotate credentials regularly

---

## Dependency Security

### Requirements
- Use `pip-audit` to scan for known vulnerabilities
- Update dependencies regularly
- Review security advisories for direct dependencies

### CI Check
```bash
pip-audit
```

---

## Code Review

- All changes require at least 1 review
- Security-sensitive changes require 2 reviews
- Reviewers check for: hardcoded secrets, injection risks, unsafe dependencies

---

EOF: 2026-06-30
