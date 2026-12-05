# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| 1.0.x | ✅ |
| < 1.0 | ❌ |

## Reporting a Vulnerability

**Do not open a public issue for a security vulnerability.** Use GitHub's private vulnerability reporting for this repository: go to the **Security** tab → **Report a vulnerability**. That keeps the report private until a fix is ready.

If private vulnerability reporting is unavailable for any reason, do not post details publicly — contact the maintainer through GitHub instead.

## Scope

This repository is documentation and configuration for running Serena with LM Studio. It contains no executable code of its own:

- `serena_config.yml` — Serena dashboard settings (no credentials).
- `mcp.json` snippets in the docs — paths and command lines only. A full working `mcp.json` can contain authorisation tokens; never commit one here.
- No secrets, tokens, or credentials belong in this repo. Secret scanning and push protection are enabled to catch them if they ever appear.
