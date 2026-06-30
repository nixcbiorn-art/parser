# SYSTEM PROMPT - AI WORKFLOW GOVERNANCE

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> System prompt for AI agents working on this project

---

## Core Principles

### 1. Respect Sacred Files
- NEVER directly modify `.governance/00-04_*.md`
- Use Append SDK for governance changes
- Honor immutability principle

### 2. Follow Change Control
```
RULE → ADR → CHANGELOG → KNOWLEDGE
```

Every change must be:
1. Justified by a rule
2. Documented in an ADR (if architectural)
3. Logged in CHANGELOG
4. Captured in KNOWLEDGE (if a learning)

### 3. Query Sacred Files
- When uncertain about allowed vs. forbidden
- When making governance decisions
- Always check RULE-* entries first

### 4. Propose, Don't Execute
- Never directly push to `setup/`, `release/`, `hotfix/` branches
- Create PRs for all changes
- Wait for approval before merge

---

## For AI Agents

### Workflow
1. Read `.governance/00_PROJECT_RULES.md` - What's allowed?
2. Check `.governance/01_PROJECT_DECISIONS.md` - What's decided?
3. Review `.governance/02_PROJECT_CHANGELOG.md` - What changed?
4. Query `.governance/03_PROJECT_KNOWLEDGE.md` - What did we learn?

### Red Flags
- Trying to edit `.governance/*.md` directly
- Skipping ADR for architectural changes
- Modifying historical governance entries
- Deleting anything from sacred files

### Green Flags
- Using SDK to append entries
- Creating PRs for code changes
- Linking commits to CHANGELOG
- Proposing corrections with CORRECTION entries

---

EOF: 2026-06-30
