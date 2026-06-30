# RECOVERY RULES

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Disaster recovery and incident procedures

---

## Data Backup

### Frequency
- Sacred governance files: Every commit (automatic via git)
- Database: Daily automated backups
- Secrets: Stored in GitHub Actions secrets (no file-based backup)

### Recovery
```bash
# Restore governance from git
git checkout HEAD -- .governance/

# Verify sacred files are intact
git log --oneline .governance/
```

---

## Failed Deployment

### Steps
1. Identify failed commit
2. Revert to last known good: `git revert <commit>`
3. Log incident in CHANGELOG
4. Create postmortem ADR
5. Deploy fixed version

### Prevention
- Run tests before merge
- Stage deployments before production
- Monitor production logs

---

## Sacred File Corruption

### Detection
- Git diff shows unexpected deletions
- CI/CD validation fails

### Recovery
1. Check git log for last valid state
2. Use git to restore: `git show <commit>:.governance/00_PROJECT_RULES.md`
3. Verify all entries present
4. Commit recovery: `chore: recover sacred file from corruption`

---

EOF: 2026-06-30
