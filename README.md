# Parser - Immutable Append-Only Governance Framework

[![Governance](https://img.shields.io/badge/Governance-Immutable%20Append--Only-blue)](/.governance)

## About

This is a demonstration of an **immutable, append-only governance framework** for software projects.

All project rules, decisions, and governance are stored in sacred files that can only be appended to, never modified or deleted.

## 📁 Sacred Governance Files

These files are the project canon and can ONLY be appended to:

| File | Purpose | Policy |
|------|---------|--------|
| `.governance/00_PROJECT_RULES.md` | Project rules and constraints | RULE-XXXX entries |
| `.governance/01_PROJECT_DECISIONS.md` | Architecture decision records | ADR-XXXX entries |
| `.governance/02_PROJECT_CHANGELOG.md` | Change log | CHG-XXXX entries |
| `.governance/03_PROJECT_KNOWLEDGE.md` | Learnings and patterns | K-XXXX entries |
| `.governance/04_PROJECT_TECH_DEBT.md` | Known issues and debt | DEBT-XXXX entries |

**Rule**: Historical entries are immutable. To correct an error, add a new `-CORRECTION` entry.

## ✅ What You Can Do

✅ Modify application code (source, tests, infrastructure)  
✅ Add new governance entries via SDK  
✅ Create new documents (README, guides, examples)  
✅ Log changes in CHANGELOG  

## ❌ What You Cannot Do

❌ Delete or modify historical governance entries  
❌ Directly edit sacred files (use SDK instead)  
❌ Skip steps in change control process  
❌ Rewrite history  

## 🚀 Quick Start

### View Governance

```bash
cat .governance/00_PROJECT_RULES.md
cat .governance/01_PROJECT_DECISIONS.md
cat .governance/02_PROJECT_CHANGELOG.md
```

### Make a Change

1. **Establish a Rule** (if needed)
   ```bash
   # Add to .governance/00_PROJECT_RULES.md
   # New RULE-XXXX entry
   ```

2. **Document Decision** (if needed)
   ```bash
   # Add to .governance/01_PROJECT_DECISIONS.md
   # New ADR-XXXX entry
   ```

3. **Log the Change**
   ```bash
   # Add to .governance/02_PROJECT_CHANGELOG.md
   # New CHG-XXXX entry
   ```

4. **Record Knowledge** (optional)
   ```bash
   # Add to .governance/03_PROJECT_KNOWLEDGE.md
   # New K-XXXX entry
   ```

## 📚 Documentation

Full documentation is in the sacred files themselves. Start with:

- [PROJECT_RULES.md](.governance/00_PROJECT_RULES.md) - What's allowed
- [PROJECT_DECISIONS.md](.governance/01_PROJECT_DECISIONS.md) - Why we do things this way
- [PROJECT_CHANGELOG.md](.governance/02_PROJECT_CHANGELOG.md) - What changed
- [PROJECT_KNOWLEDGE.md](.governance/03_PROJECT_KNOWLEDGE.md) - What we learned

## 🔗 Related

- Issue: [Immutable Append-Only Governance Framework](https://github.com/nixcbiorn-art/parser/issues/1)
- Governance founding documents are in `.governance/`

---

**Version**: 0.1.0 | **Created**: 2026-06-30
