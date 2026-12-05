# Security Policy

**This page: which versions are supported, and how to report a vulnerability in this repo.**

## Supported Versions

| Version | Supported |
|---|---|
| 1.0.x | ✅ |
| < 1.0 | ❌ |

## Reporting a Vulnerability

**Do not open a public issue for a security vulnerability.** To report one privately:

1. Go to the **Security** tab of this repository.
2. Select **Report a vulnerability**.
3. Describe the issue — the report stays private until a fix is ready.

If private vulnerability reporting is unavailable for any reason, do not post details publicly — contact the maintainer through GitHub instead.

## Scope

This repository is documentation and configuration for running Serena with LM Studio. It contains no executable code of its own:

| Item | Notes |
|---|---|
| `serena_config.yml` | Serena dashboard settings (no credentials). |
| `mcp.json` snippets in the docs | Paths and command lines only. A full working `mcp.json` can contain authorisation tokens; never commit one here. |
| Secrets, tokens, credentials | None belong in this repo. Secret scanning and push protection are enabled to catch them if they ever appear. |
