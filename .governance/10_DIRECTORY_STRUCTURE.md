# DIRECTORY STRUCTURE

> **REFERENCE DOCUMENT** (not sacred, can be updated)
> Project layout and organization

---

## Root Structure

```
parser/
├── .governance/          # Sacred governance files (immutable)
│   ├── 00_SYSTEM_PROMPT.md
│   ├── 01_PROJECT_RULES.md
│   ├── 03_PROJECT_DECISIONS.md
│   ├── 04_PROJECT_CHANGELOG.md
│   ├── 05_PROJECT_KNOWLEDGE.md
│   ├── 06_PROJECT_TECH_DEBT.md
│   ├── 07_TESTING_POLICY.md
│   ├── 08_SECURITY_POLICY.md
│   ├── 09_VERSIONING.md
│   ├── 10_DIRECTORY_STRUCTURE.md
│   ├── 11_CODE_STYLE.md
│   ├── 12_DOCUMENTATION_RULES.md
│   ├── 13_RECOVERY_RULES.md
│   ├── 14_APPEND_SDK_SPEC.md
│   ├── 15_PROJECT_AUDIT.md
│   ├── 16_AI_WORKFLOW.md
│   └── .gitattributes
│
├── backend/              # Python FastAPI application
│   ├── src/
│   ├── tests/
│   ├── requirements.txt
│   └── pyproject.toml
│
├── frontend/             # React application
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── tsconfig.json
│
├── parser/               # Core XML parser library
│   ├── src/
│   ├── tests/
│   └── parser.py
│
├── infrastructure/       # Docker, deployment configs
│   ├── docker/
│   ├── kubernetes/
│   └── terraform/
│
├── docs/                 # Additional documentation
│   ├── guides/
│   ├── api.md
│   └── architecture.md
│
├── scripts/              # Utility scripts
│   ├── setup.sh
│   ├── test.sh
│   └── deploy.sh
│
├── README.md
├── VERSION
├── .gitignore
└── .github/
    └── workflows/
        ├── test.yml
        ├── lint.yml
        └── release.yml
```

---

EOF: 2026-06-30
