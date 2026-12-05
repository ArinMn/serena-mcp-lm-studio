# 🕘 Fix history

[← Back to README](../README.md)

**This page: what broke, what changed, and why the setup looks the way it does.**

---

## Timeline

| Date | What happened |
|---|---|
| 2026-11-28 | **Serena disabled in Bionic (diagnostic test).** Serena was set `"enabled": false` in Bionic's `ng-mcp.json` as a diagnostic test. That was Bionic, not LM Studio. It is recorded here only so the two are not confused: the LM Studio setup in this repo was built later and is unaffected. |
| 2026-12-03 | **Standalone streamable-HTTP setup worked, then rejected.** A standalone Serena server using streamable HTTP on port 9121 worked. Arin rejected it: it needs a PowerShell window kept open and babysat, and he will not babysit a PowerShell window. The supported setup is the LM Studio-spawned stdio entry, where LM Studio owns Serena's lifetime. |
| 2026-12-03 | **Root cause #1: LM Studio could not find bare `uvx`.** LM Studio could not find bare `uvx` in its PATH, even though a terminal could. The fix: use the full path to `uvx.exe` as the `command` in the MCP entry — `C:/Users/Arin-Mn/.local/bin/uvx.exe`. |
| 2026-12-03 | **Root cause #2: `web_dashboard_interface` was unset.** `web_dashboard_interface` was unset in `C:\Users\Arin-Mn\.serena\serena_config.yml`, so there was no tray manager. The fix: set the dashboard config explicitly — see the block below the table. |
| 2026-12-03 | **Verified working, confirmed by Arin 21:48 PST.** With both root causes fixed, the setup was verified live: Serena starts with LM Studio, the tray icon opens the dashboard, closing the browser returns to the tray, and closing LM Studio kills Serena. Arin confirmed it the same evening, 2026-12-03 21:48 PST. Also settled on 2026-12-03: use `--context claude-code`, not the deprecated `--context ide-assistant`. |
| 2026-12-05 | **Repo published.** This repo documents the verified setup: README, seven docs pages, the exact `serena_config.yml`, and the fix history above. Version 1.0.0. |

The dashboard config from root cause #2:

```yaml
web_dashboard: true
web_dashboard_open_on_launch: false
web_dashboard_interface: tray_manager
```

---

## Still open — Issue #1

> ⚠️ **The in-chat Serena tool-call test in LM Studio is still unverified.** The startup is verified; asking the model in chat to actually call a Serena tool has not been tested yet. Tracked in [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1).
