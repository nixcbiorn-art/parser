# PROJECT TECH DEBT - IMMUTABLE APPEND-ONLY LOG

> **SACRED FILE**: Only append new debt entries. NEVER delete or modify historical entries.
> This log tracks known issues, limitations, and technical debt.

---

## DEBT-0001: Append SDK Implementation
**Date**: 2026-06-30  
**Priority**: HIGH  
**Status**: BACKLOG  
**Author**: @nixcbiorn-art  

### Title
Implement official Append SDK for governance updates

### Description
The governance framework requires an SDK to safely update sacred files. Currently, no SDK exists.

### What's Needed
1. Python SDK with functions:
   - `append_rule(title, definition, constraint, rationale)`
   - `append_adr(title, context, decision, consequences, alternatives)`
   - `append_changelog(type, description, impact)`
   - `append_knowledge(title, category, content)`
   - `append_tech_debt(title, priority, status, description)`

2. Validation:
   - Enforce ID sequencing (RULE-XXXX, ADR-XXXX, etc.)
   - Verify required metadata fields
   - Check append-only semantics

3. Integration:
   - Pre-commit hooks to validate sacred files
   - CI/CD to reject direct edits
   - GitHub branch protection rules

### Impact if Not Fixed
- Developers may directly edit sacred files
- Inconsistent metadata and formatting
- Merge conflicts in governance files
- Loss of audit trail integrity

### Effort Estimate
- SDK: 2-3 days
- Validation: 1-2 days
- Integration: 1 day

---

## DEBT-0002: Branch Protection Configuration
**Date**: 2026-06-30  
**Priority**: HIGH  
**Status**: BACKLOG  
**Author**: @nixcbiorn-art  

### Title
Configure GitHub branch protection to prevent direct edits to sacred files

### Description
Need to set up branch protection rules that:
1. Require pull requests for changes to `.governance/*.md`
2. Enforce SDK validation in pre-commit hooks
3. Block commits that directly modify sacred files
4. Require approval from governance maintainers

### Impact if Not Fixed
- Sacred files can be edited directly
- No enforcement of SDK requirement
- Governance integrity compromised

---

EOF: 2026-06-30
