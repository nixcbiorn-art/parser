# APPEND SDK SPECIFICATION

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Technical specification for the Append SDK

---

## Overview

The Append SDK provides a safe, validated interface for updating sacred governance files.

---

## Python API

### Module: `append_sdk.governance`

#### Function: `append_rule()`
```python
def append_rule(
    title: str,
    definition: str,
    constraint: str,
    rationale: str,
    status: str = "ACTIVE"
) -> str:
    """
    Append a new rule to PROJECT_RULES.md
    
    Returns: Rule ID (e.g., "RULE-0007")
    Raises: ValidationError if format invalid
    """
    pass
```

#### Function: `append_adr()`
```python
def append_adr(
    title: str,
    context: str,
    decision: str,
    consequences: dict,
    alternatives: list,
    status: str = "PROPOSED"
) -> str:
    """
    Append a new ADR to PROJECT_DECISIONS.md
    
    Returns: ADR ID (e.g., "ADR-0005")
    Raises: ValidationError if format invalid
    """
    pass
```

#### Function: `append_changelog()`
```python
def append_changelog(
    change_type: str,
    description: str,
    impact: str,
    commit_hash: str = None
) -> str:
    """
    Append a change to PROJECT_CHANGELOG.md
    
    Types: FEATURE, BUGFIX, INFRASTRUCTURE, etc.
    Returns: Change ID (e.g., "CHG-0002")
    Raises: ValidationError if format invalid
    """
    pass
```

#### Function: `append_knowledge()`
```python
def append_knowledge(
    title: str,
    category: str,
    content: str,
    references: list = None
) -> str:
    """
    Append an entry to PROJECT_KNOWLEDGE.md
    
    Categories: PATTERN, LESSON, DECISION, WARNING
    Returns: Knowledge ID (e.g., "K-0002")
    Raises: ValidationError if format invalid
    """
    pass
```

#### Function: `append_tech_debt()`
```python
def append_tech_debt(
    title: str,
    description: str,
    priority: str,
    status: str = "BACKLOG"
) -> str:
    """
    Append an entry to PROJECT_TECH_DEBT.md
    
    Priorities: LOW, MEDIUM, HIGH, CRITICAL
    Status: BACKLOG, IN_PROGRESS, DONE
    Returns: Debt ID (e.g., "DEBT-0003")
    Raises: ValidationError if format invalid
    """
    pass
```

---

## Validation Rules

1. **ID Sequencing**: IDs must increment (RULE-0006, RULE-0007, ...)
2. **Metadata**: All entries require date, author, status
3. **Append-Only**: Cannot modify existing entries
4. **Format**: Must match file-specific format

---

## Usage Example

```python
from append_sdk.governance import (
    append_rule,
    append_adr,
    append_changelog
)

# Add a new rule
rule_id = append_rule(
    title="New Deployment Rule",
    definition="All deployments must be tagged",
    constraint="Required for production",
    rationale="Enables rollback capability"
)

# Document decision
adr_id = append_adr(
    title="Use PostgreSQL",
    context="Need ACID transactions",
    decision="Migrate from MySQL to PostgreSQL",
    consequences={"pro": ["ACID"], "con": ["Migration effort"]},
    alternatives=["Keep MySQL", "Use MongoDB"]
)

# Log the change
change_id = append_changelog(
    change_type="INFRASTRUCTURE",
    description="Database migration to PostgreSQL",
    impact="Improved transaction safety",
    commit_hash="abc123def"
)
```

---

EOF: 2026-06-30
