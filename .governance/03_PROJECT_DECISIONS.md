# PROJECT DECISIONS - ARCHITECTURE DECISION RECORDS (IMMUTABLE APPEND-ONLY LOG)

> **SACRED FILE**: Only append new ADRs. NEVER delete or modify historical entries.
> Each decision becomes binding precedent for future work.

---

## ADR-0001: Immutable Governance Framework
**Date**: 2026-06-30  
**Status**: ACCEPTED  
**Author**: @nixcbiorn-art  
**Decision**: ADOPT append-only governance system  

### Context
The parser project requires clear, auditable governance that prevents retroactive policy changes and maintains a complete decision history.

### Decision
Implement five sacred immutable files:
1. PROJECT_RULES.md - Rules and constraints
2. PROJECT_DECISIONS.md - Architecture decisions
3. PROJECT_CHANGELOG.md - Change log
4. PROJECT_KNOWLEDGE.md - Learnings and patterns
5. PROJECT_TECH_DEBT.md - Known issues and debt

These files use append-only semantics. Historical entries cannot be deleted or modified.

### Consequences
- ✅ Complete audit trail of all governance changes
- ✅ No retroactive policy rewrites
- ✅ Clear decision precedent
- ✅ Compliance-ready documentation
- ⚠️ Cannot directly edit sacred files
- ⚠️ Correction requires new entries

### Alternatives Considered
1. Wiki-style documentation (rejected: allows history rewriting)
2. Git history only (rejected: not queryable, easy to rebase away)
3. Database governance store (rejected: over-engineered)

### Related
- RULE-0001: Governance System Foundation
- RULE-0002: Change Control Process

---

## ADR-0002: SDK-Based Governance Updates
**Date**: 2026-06-30  
**Status**: ACCEPTED  
**Author**: @nixcbiorn-art  
**Decision**: Require SDK for all sacred file edits  

### Context
Direct file edits lead to inconsistent formatting, lost metadata, and merge conflicts in shared governance files.

### Decision
All updates to sacred files (RULES, DECISIONS, CHANGELOG, KNOWLEDGE, TECH_DEBT) must use the official Append SDK.

Direct file edits are prohibited and will be rejected in code review.

### Consequences
- ✅ Consistent metadata (ID, timestamp, author, status)
- ✅ Automatic formatting
- ✅ Merge conflict resolution
- ✅ Validation before commit
- ⚠️ Requires SDK development
- ⚠️ Developers must learn SDK API

### Alternatives Considered
1. Allow direct edits + manual review (rejected: error-prone)
2. Git hooks to enforce format (rejected: brittle)
3. Manual workflow with templates (rejected: inconsistent)

### Related
- RULE-0003: SDK-Only Governance Edits

---

## ADR-0003: Error Correction via New Entries
**Date**: 2026-06-30  
**Status**: ACCEPTED  
**Author**: @nixcbiorn-art  
**Decision**: Correct errors by adding new entries, not modifying old ones  

### Context
Modifying historical rules/decisions breaks the immutability guarantee and prevents auditing what was decided at the time.

### Decision
When a past rule or decision is found to be wrong:
1. Keep the original entry intact
2. Add a new `-CORRECTION` entry
3. Reference and explain the correction
4. Specify effective date

### Consequences
- ✅ Audit trail shows both original AND correction
- ✅ Can trace why decision changed
- ✅ Immutability maintained
- ⚠️ Sacred files may grow longer
- ⚠️ Must read full history to find current state

### Alternatives Considered
1. Edit original entries (rejected: loses history)
2. Delete wrong entries (rejected: gaps in record)
3. Use version control only (rejected: not queryable)

### Related
- RULE-0004: Error Correction Pattern

---

## ADR-0004: Mutable Application Code vs. Immutable Governance
**Date**: 2026-06-30  
**Status**: ACCEPTED  
**Author**: @nixcbiorn-art  
**Decision**: Sacred files immutable; application code fully mutable  

### Context
Governance must be immutable for audit/compliance. But application code must be changeable for normal development.

### Decision
Clear boundary:
- **Immutable**: `.governance/00-04_*.md`
- **Mutable**: Everything else (source code, tests, infrastructure)

Application code changes are logged in CHANGELOG but the code itself can be freely modified.

### Consequences
- ✅ Governance is audit-proof
- ✅ Development velocity not impacted
- ✅ Clear accountability for code changes
- ⚠️ Two governance models to understand

### Related
- RULE-0005: Application Code Changes
- RULE-0006: Sacred vs. Mutable Boundary

---

EOF: 2026-06-30
