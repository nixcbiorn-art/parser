# AI WORKFLOW INTEGRATION

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Guidelines for AI agents working on this project

---

## AI Agent Capabilities

### What AI Can Do
- ✅ Create PRs for code changes
- ✅ Append governance entries via SDK
- ✅ Run tests and CI/CD checks
- ✅ Suggest improvements via issues
- ✅ Generate documentation
- ✅ Propose ADRs

### What AI Cannot Do
- ❌ Directly commit to protected branches
- ❌ Edit sacred files directly
- ❌ Merge PRs without human approval
- ❌ Delete or modify governance history
- ❌ Bypass security checks

---

## AI Workflow

### For Code Changes
1. Create feature branch: `feature/description`
2. Make code changes
3. Append CHANGELOG entry (via SDK)
4. Run tests locally
5. Create PR with description
6. Wait for human review
7. Address feedback
8. Merge once approved

### For Governance Changes
1. Identify needed governance change (rule, decision, debt)
2. Use Append SDK to add entry
3. Create PR with governance change
4. Include rationale in PR description
5. Wait for human review
6. Merge once approved

---

## Integration with GitHub

### Permissions
- AI has read access to all repos
- AI can create branches and PRs
- AI cannot merge without approval
- AI cannot modify protected branches

### GitHub Actions
- AI can trigger workflows
- AI cannot modify workflow code
- Results are reviewed by humans

---

EOF: 2026-06-30
