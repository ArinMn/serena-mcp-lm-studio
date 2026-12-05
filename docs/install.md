# 📥 Install in LM Studio

[← Back to README](../README.md)

**This page: the full setup — the `mcp.json` entry, the `serena_config.yml` settings, the restart rules, and the standalone setup that was tried and rejected.**

> **Not LM Studio-only in principle.** This guide covers LM Studio (the host tested live). Serena is a standard MCP server over stdio, so the same entry works in any stdio MCP host — add it to that host's MCP config. See the [Works with](../README.md#works-with) table in the README. Note: Serena is currently disabled in Bionic (`"enabled": false` in `ng-mcp.json`, set 2026-11-28 as a diagnostic test), so do not expect it in Bionic until it is re-enabled and tested.

---

## At a glance

| Step | Action | Detail |
|---|---|---|
| 1 | Install uv | So `uvx.exe` exists on the machine |
| 2 | Add the MCP entry | Full path to `uvx.exe` in LM Studio's `mcp.json` |
| 3 | Set the tray manager | `web_dashboard_interface: tray_manager` in `serena_config.yml` |
| 4 | Fully quit and relaunch LM Studio | Close the window **and** quit from the tray icon |
| 5 | Check the tray | Tray icon appears; dashboard opens from the tray |

---

### `1 — Install uv`

- Serena runs through `uvx`, so `uvx.exe` must exist on the machine. On the reference PC it lives at:

```text
C:\Users\Arin-Mn\.local\bin\uvx.exe
```

- If you do not have uv yet, install it first, then confirm the full path to `uvx.exe` on your machine — your Windows username will differ from `Arin-Mn`. Everything below uses the full path.

---

### `2 — Add the server to LM Studio's mcp.json`

- Add only this entry to LM Studio's `mcp.json`:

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

- Three things in this entry matter, and all three were learned the hard way:

| # | Point | Why it matters |
|---|---|---|
| 1 | **Full path to `uvx.exe`** | LM Studio could not find bare `uvx` in its PATH, even though a terminal could. The full path fixes it. This was root cause #1 — see [docs/fix-history.md](fix-history.md). |
| 2 | **Forward slashes in the path** | `C:/Users/Arin-Mn/.local/bin/uvx.exe` is valid JSON. Backslashes break: `\.` in a Windows path is an invalid JSON escape once a backslash is stripped in a copy. Python and Windows both accept forward slashes. |
| 3 | **`--context claude-code`** | Use this context. `--context ide-assistant` is deprecated — do not use it. |

> [!WARNING]
> **Publish only the `serena` entry from `mcp.json`.** A full working `mcp.json` can contain other servers and, in at least one case on the reference PC, an authorisation token in a header. Never commit a full `mcp.json`, a token, or any other credential.

---

### `3 — Set the dashboard interface in serena_config.yml`

- Edit `C:\Users\Arin-Mn\.serena\serena_config.yml` so it contains:

```yaml
web_dashboard: true
web_dashboard_open_on_launch: false
web_dashboard_interface: tray_manager
```

| Setting | Value | Why |
|---|---|---|
| `web_dashboard` | `true` | Enables the web dashboard |
| `web_dashboard_open_on_launch` | `false` | Does not pop a browser window open on launch — the dashboard opens from the tray instead |
| `web_dashboard_interface` | `tray_manager` | Puts Serena in the system tray; the tray icon opens the dashboard |

- `web_dashboard_interface` was unset on the reference PC, and that was root cause #2 — without it, there was no tray manager. See [docs/fix-history.md](fix-history.md). A copy of this exact config is in this repo at [`serena_config.yml`](../serena_config.yml).

---

### `4 — Fully quit and relaunch LM Studio`

- Close the LM Studio window **and** right-click the tray icon → Quit, then start LM Studio again. A plain window close is not enough — LM Studio keeps running in the tray, and the new MCP entry is only picked up on a full restart.
- There is nothing else to start. Serena starts with LM Studio; there is no separate server to launch and no PowerShell window to keep alive.

---

### `5 — Check the tray`

- After relaunch, the Serena tray icon appears in the Windows system tray. Click it to open the dashboard in the browser. Closing the browser returns to the tray — Serena keeps running. Closing LM Studio kills Serena.

---

## The rejected standalone setup — do not use it

A standalone streamable-HTTP setup on port 9121 was tried and it worked. Arin rejected it: it needs a PowerShell window kept open and babysat, and he will not babysit a PowerShell window. Do not recommend it, and do not set it up. The LM Studio-spawned stdio setup above is the supported one.

---

## LM Studio's local server controls

LM Studio's local server controls are under **Local Server** in the left sidebar. Do not call it a "Developer tab" — that is not what it is called in LM Studio.

---

## What this setup does not do

| # | Limit |
|---|---|
| 1 | Serena does not help models load. It does not affect GPU offload, KV cache, or speed. |
| 2 | LM Studio has no skill system. Serena plugs in via MCP only — there is nothing to install as a "skill". |
| 3 | The in-chat Serena tool-call test in LM Studio is still unverified. See [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1). |
