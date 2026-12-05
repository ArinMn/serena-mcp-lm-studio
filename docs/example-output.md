# 📋 Example output

[← Back to README](../README.md)

**This page: what a working setup looks like. There is no model output to show yet — Serena's startup is the verified part, and it shows up outside the chat: the tray icon and the dashboard it opens.**

---

## At a glance

| Item | Status |
|---|---|
| Startup (tray icon, dashboard, shutdown) | ✅ Verified live 2026-12-03 |
| In-chat Serena tool call in LM Studio | ⚠️ Still unverified — see [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1) |

---

## The config

The MCP entry in LM Studio's `mcp.json`:

```json
{
  "mcpServers": {
    "serena": {
      "command": "C:/Users/Arin-Mn/.local/bin/uvx.exe",
      "args": ["--from", "git+https://github.com/oraios/serena", "serena", "start-mcp-server", "--context", "claude-code"]
    }
  }
}
```

The dashboard config in `C:\Users\Arin-Mn\.serena\serena_config.yml` (also in this repo at [`serena_config.yml`](../serena_config.yml)):

```yaml
web_dashboard: true
web_dashboard_open_on_launch: false
web_dashboard_interface: tray_manager
```

---

## What you see

```text
LM Studio starts
  └─ Serena starts with it (no PowerShell window, nothing to babysit)

System tray
  └─ Serena tray icon appears

Click the tray icon
  └─ Web dashboard opens in the browser

Close the browser
  └─ Back to the tray — Serena keeps running

Close LM Studio
  └─ Serena stops with it
```

---

## What you do NOT see

| # | Absent — and why |
|---|---|
| 1 | **No PowerShell window to keep open.** The rejected standalone streamable-HTTP setup on port 9121 needed one; this setup does not. |
| 2 | **No browser window popping open on launch.** `web_dashboard_open_on_launch` is `false` — the dashboard opens from the tray, when you click it. |
| 3 | **No Serena tool call in chat — yet.** The in-chat Serena tool-call test in LM Studio is still unverified. See [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1). When that test runs, its real output goes here. |
