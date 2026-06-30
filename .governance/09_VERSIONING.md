# VERSIONING SCHEME

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Semantic versioning guidelines

---

## Semantic Versioning (SemVer)

Format: `MAJOR.MINOR.PATCH`

### MAJOR
Increment when:
- Breaking API changes
- Incompatible changes to core behavior
- Deprecations take effect

### MINOR
Increment when:
- New features (backward compatible)
- New documented behavior
- Performance improvements

### PATCH
Increment when:
- Bug fixes
- Security patches
- Minor documentation fixes

---

## Release Process

1. Update version in `VERSION` file
2. Update `CHANGELOG.md` with changes
3. Create Git tag: `v1.2.3`
4. Push tag to trigger release workflow
5. GitHub Actions builds and publishes

---

EOF: 2026-06-30
