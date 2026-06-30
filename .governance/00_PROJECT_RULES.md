# PROJECT RULES - IMMUTABLE APPEND-ONLY LOG

> **SACRED FILE**: Only append new rules. NEVER delete or modify historical entries.
> Each rule becomes part of project canon and cannot be changed.

---

## RULE-0001: Governance System Foundation
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition
This project uses an immutable, append-only governance framework based on five sacred files:
1. PROJECT_RULES.md
2. PROJECT_DECISIONS.md (ADR)
3. PROJECT_CHANGELOG.md
4. PROJECT_KNOWLEDGE.md
5. PROJECT_TECH_DEBT.md

### Constraint
These files may ONLY be appended to. Historical entries are immutable and form the project's governance canon.

### Rationale
- Maintains complete audit trail
- Prevents retroactive policy changes
- Enables traceability of all decisions
- Supports compliance requirements

---

## RULE-0002: Change Control Process
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition
All changes to the project must follow this sequence:
1. RULE → Establish what can/cannot be done
2. ADR → Document decision and rationale
3. CHANGELOG → Log the actual change
4. KNOWLEDGE → Record learnings and patterns

### Constraint
Skipping steps is a violation. Direct file edits bypass this chain.

---

## RULE-0003: SDK-Only Governance Edits
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition
Updates to sacred files (RULES, DECISIONS, CHANGELOG, KNOWLEDGE, TECH_DEBT) must use the official SDK.

Direct file edits are prohibited.

### Rationale
- Ensures consistent formatting
- Maintains metadata (timestamps, authors, IDs)
- Prevents merge conflicts
- Enables validation before commit

---

## RULE-0004: Error Correction Pattern
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition
If a historical rule is found to be incorrect:

1. Do NOT modify or delete the original entry
2. Create a new CORRECTION entry with prefix `-CORRECTION`
3. Reference the original rule ID
4. Explain why the original was wrong
5. Specify effective date of correction

### Example
```
ORIGINAL (2026-06-15):
RULE-0042: "Use MySQL for all data storage"

CORRECTION (2026-06-30):
RULE-0042-CORRECTION: RULE-0042 is superseded
  - MySQL insufficient for transaction requirements
  - Use PostgreSQL instead (see ADR-0005)
  - Effective: 2026-06-30
```

---

## RULE-0005: Application Code Changes
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition
Changes to application code (source files, tests, infrastructure) may be modified freely.

Each commit must be logged in PROJECT_CHANGELOG with change ID (CHG-XXXX).

### Constraint
Application code changes do NOT affect sacred rules/decisions/knowledge.

---

## RULE-0006: Sacred vs. Mutable Boundary
**Date**: 2026-06-30  
**Status**: ACTIVE  
**Author**: @nixcbiorn-art  

### Definition

### 🔴 IMMUTABLE (Sacred Files)
- `.governance/00_PROJECT_RULES.md`
- `.governance/01_PROJECT_DECISIONS.md`
- `.governance/02_PROJECT_CHANGELOG.md`
- `.governance/03_PROJECT_KNOWLEDGE.md`
- `.governance/04_PROJECT_TECH_DEBT.md`

### 🟢 MUTABLE (Application Files)
- `/backend/` - Source code
- `/frontend/` - Source code
- `/parser/` - Source code
- `/infrastructure/` - Config, Docker
- `README.md` - Non-canonical docs
- `*.md` in project root - Guides, examples

---

EOF: 2026-06-30
