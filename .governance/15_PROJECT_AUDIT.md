# PROJECT AUDIT

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Audit and compliance procedures

---

## Regular Audits

### Monthly
- Review PROJECT_CHANGELOG for all changes
- Check TECH_DEBT for stale items
- Verify all code changes are logged

### Quarterly
- Full governance review
- Check for rule violations
- Update KNOWLEDGE based on learnings

### Annually
- Complete governance audit
- Review all ADRs for continued relevance
- Assess project health

---

## Compliance Checks

### Pre-Commit
```bash
# Validate sacred files
python -m append_sdk.validate .governance/

# Check for direct edits
git diff --stat .governance/
```

### CI/CD
- Must pass all tests
- Must pass security scanning
- Must have complete CHANGELOG entry

---

## Governance Violations

### Detection
1. Direct edit to sacred file
2. Missing CHANGELOG entry for code change
3. Skipped ADR for architectural decision

### Response
1. Flag in code review
2. Request correction via SDK
3. Document as lesson in KNOWLEDGE

---

EOF: 2026-06-30
