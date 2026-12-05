# 🚀 Posting

[← Back to README](../README.md)

Repo layout and pre-push checklist for this repo.

---

## Repo layout

```text
serena-mcp-lm-studio/
├── README.md                  ← title, slogan, Works with, quick start
├── LICENSE                    ← Apache 2.0, Copyright 2026 Arin Menasakanian
├── SECURITY.md                ← supported versions, private vulnerability reporting
├── serena_config.yml          ← the exact dashboard config (tray manager)
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── dependabot.yml         ← weekly version updates
├── .devcontainer/
│   └── devcontainer.json      ← Codespaces prebuilds on main
└── docs/
    ├── install.md
    ├── architecture.md
    ├── example-output.md
    ├── measured-results.md
    ├── troubleshooting.md
    ├── fix-history.md
    ├── posting.md
    └── images/
        ├── how-it-works.svg   ← 5-step snake: runtime flow
        └── setup-steps.svg    ← 5-step snake: setup sequence
```

---

## Suggested description

> Make Serena start automatically with LM Studio — no PowerShell window to babysit.

## Suggested topics

`serena`, `lm-studio`, `mcp`, `ai-agent`, `coding`, `windows`

---

## Pre-push checklist

- [ ] Every file verified: non-empty, correct content, no placeholder text.
- [ ] Every link verified: README ↔ docs links resolve, issue links point at the right repo.
- [ ] US spelling throughout (maximizes, not maximises).
- [ ] Only LM Studio gets a ✅ — Bionic is disabled there, the in-chat tool-call test is unverified.
- [ ] The in-chat tool-call test is called unverified everywhere it appears — never marked verified.
- [ ] `--context claude-code`, not the deprecated `--context ide-assistant`.
- [ ] Full `uvx.exe` path, forward slashes, in every code block.
- [ ] "Local Server" in the left sidebar — never "Developer tab".
- [ ] No full `mcp.json`, no token, no credential anywhere in the repo.
- [ ] All changes go through a pull request (branch → commit → PR → squash-merge → delete branch). Never push straight to `main` after branch protection is on.
- [ ] After every README change, verify line count, byte size, and MD5 match the published copy.
