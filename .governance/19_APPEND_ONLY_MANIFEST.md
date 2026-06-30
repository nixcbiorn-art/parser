# APPEND-ONLY MANIFEST

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Complete manifest of the append-only governance system

---

## Overview

This manifest describes the complete architecture of the immutable, append-only governance framework.

---

## Sacred Files (Immutable)

### 1. PROJECT_RULES.md
**Purpose**: Define what is allowed and not allowed
**Entry Format**: RULE-XXXX
**Immutability**: ABSOLUTE - Cannot modify or delete
**Updates**: Via Append SDK only

### 2. PROJECT_DECISIONS.md
**Purpose**: Document architectural decisions and their rationale
**Entry Format**: ADR-XXXX
**Immutability**: ABSOLUTE - Cannot modify or delete
**Updates**: Via Append SDK only

### 3. PROJECT_CHANGELOG.md
**Purpose**: Log all changes to the project
**Entry Format**: CHG-XXXX
**Immutability**: ABSOLUTE - Cannot modify or delete
**Updates**: Via Append SDK only

### 4. PROJECT_KNOWLEDGE.md
**Purpose**: Capture learnings, patterns, and insights
**Entry Format**: K-XXXX
**Immutability**: ABSOLUTE - Cannot modify or delete
**Updates**: Via Append SDK only

### 5. PROJECT_TECH_DEBT.md
**Purpose**: Track known issues and technical debt
**Entry Format**: DEBT-XXXX
**Immutability**: ABSOLUTE - Cannot modify or delete
**Updates**: Via Append SDK only

---

## Reference Files (Mutable)

### System & Process Documents
- 00_SYSTEM_PROMPT.md - AI agent guidelines
- 07_TESTING_POLICY.md - Test standards
- 08_SECURITY_POLICY.md - Security practices
- 09_VERSIONING.md - Version scheme
- 10_DIRECTORY_STRUCTURE.md - Project layout
- 11_CODE_STYLE.md - Coding standards
- 12_DOCUMENTATION_RULES.md - Documentation standards
- 13_RECOVERY_RULES.md - Disaster recovery
- 15_PROJECT_AUDIT.md - Audit procedures
- 16_AI_WORKFLOW.md - AI integration

### Templates & Specs
- 14_APPEND_SDK_SPEC.md - SDK technical spec
- 17_RFC_TEMPLATE.md - RFC proposal template
- 18_ADR_TEMPLATE.md - ADR documentation template

---

## Change Control Flow

```
RULE-defined → ADR-approved → CHANGELOG-logged → KNOWLEDGE-recorded
     ↓              ↓               ↓                  ↓
   Policy       Rationale      Implementation      Lessons
```

### Step 1: RULE
- Establish what can/cannot be done
- Define constraints
- Document rationale

### Step 2: ADR (if architectural)
- Document the decision
- Explain alternatives considered
- Record consequences

### Step 3: CHANGELOG
- Log the actual implementation
- Link to commits
- Note impact

### Step 4: KNOWLEDGE (if applicable)
- Capture learnings
- Record patterns discovered
- Document gotchas

---

## Correction Mechanism

When an entry is found to be incorrect:

1. **Keep original** - Do NOT delete or modify
2. **Add CORRECTION** - Create new entry with `-CORRECTION` suffix
3. **Reference original** - Link to the original entry
4. **Explain** - Document why the original was wrong
5. **Date it** - Mark effective date of correction

### Example
```
ORIGINAL:
RULE-0042: "Use MySQL for all data"

CORRECTION:
RULE-0042-CORRECTION: RULE-0042 superseded
  - MySQL unsuitable for transactions
  - Use PostgreSQL instead (ADR-0005)
  - Effective: 2026-06-30
```

---

## Governance Boundaries

### 🔴 IMMUTABLE (Sacred)
```
.governance/
├── 01_PROJECT_RULES.md
├── 03_PROJECT_DECISIONS.md
├── 04_PROJECT_CHANGELOG.md
├── 05_PROJECT_KNOWLEDGE.md
└── 06_PROJECT_TECH_DEBT.md
```

### 🟢 MUTABLE (Application & Docs)
```
backend/
frontend/
parser/
infrastructure/
docs/
*.md (except sacred)
```

---

EOF: 2026-06-30
