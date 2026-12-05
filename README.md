<div align="center">

# 🧭 Serena Starts With LM Studio

**No more babysitting a PowerShell window. Make Serena start automatically with LM Studio — one MCP entry, one config file, and Serena is there every time you open LM Studio.**

1 MCP entry &nbsp;•&nbsp; 1 config file &nbsp;•&nbsp; 0 PowerShell windows

[![Serena](https://img.shields.io/badge/Serena-oraios%2Fserena-blue?style=flat-square)]()
[![MCP](https://img.shields.io/badge/MCP-stdio-purple?style=flat-square)]()
[![LM Studio](https://img.shields.io/badge/LM_Studio-orange?style=flat-square)]()
[![Bionic](https://img.shields.io/badge/Bionic-blue?style=flat-square)]()
[![Windows](https://img.shields.io/badge/Windows-11-0078D6?style=flat-square&logo=windows)]()
[![Release](https://img.shields.io/github/v/release/ArinMn/serena-mcp-lm-studio?style=flat-square)](https://github.com/ArinMn/serena-mcp-lm-studio/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)

[![Install in LM Studio](https://img.shields.io/badge/Install_in_LM_Studio-Get_started-0F766E?style=for-the-badge)](docs/install.md)

[Quick start](#quick-start) · [Works with](#works-with) · [Verified](#verified) · [Docs](#docs)

</div>

---

## Overview

[Serena](https://github.com/oraios/serena) is an MCP coding toolkit: semantic code tools powered by language servers, exposed to your model as MCP tools. This repo shows how to make LM Studio start Serena automatically — no standalone server, no PowerShell window to keep alive, no babysitting. You open LM Studio, Serena starts. You close LM Studio, Serena stops.

| Piece | What it is |
|---|---|
| **MCP entry** | LM Studio-spawned stdio entry using the full path to `uvx.exe`, with `--context claude-code` |
| **Config file** | `serena_config.yml` with the web dashboard on, launch-open off, and the tray manager interface |
| **Result** | Serena starts with LM Studio; the tray icon opens the dashboard; closing the browser returns to the tray; closing LM Studio kills Serena |

> **One thing to know:** Serena does not help models load, and it does not affect GPU offload, KV cache, or speed. It gives the model coding tools, not a faster model. LM Studio has no skill system — Serena plugs in via MCP only.

### Runtime flow

![Serena Starts With LM Studio — Runtime Flow, 5 steps](https://raw.githubusercontent.com/ArinMn/serena-mcp-lm-studio/main/docs/images/how-it-works.svg)

| Step | Actor | Does |
|---|---|---|
| 1 | **You** | Open LM Studio |
| 2 | **LM Studio** | Spawns Serena over stdio with the full `uvx.exe` path |
| 3 | **Serena** | Starts its MCP server with the `claude-code` context |
| 4 | **Language servers** | Connect to Serena for semantic code tools |
| 5 | **Model** | In LM Studio chat, calls Serena's tools when you ask for coding work |

LM Studio owns Serena's lifetime: it starts Serena when LM Studio starts, and kills it when LM Studio closes. There is no separate process to manage. Full detail: [docs/architecture.md](docs/architecture.md).

**Open LM Studio, Serena is already there.**

---

## Quick start

**1. Install uv** — so `uvx.exe` exists on the machine.

**2. Add the server to LM Studio's `mcp.json`** — full path to `uvx.exe`, forward slashes, `--context claude-code`:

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

Replace `Arin-Mn` with your own Windows username. Use the full path — LM Studio could not find bare `uvx` in its PATH.

**3. Set the dashboard interface in `serena_config.yml`** (`C:\Users\Arin-Mn\.serena\serena_config.yml`):

```yaml
web_dashboard: true
web_dashboard_open_on_launch: false
web_dashboard_interface: tray_manager
```

**4. Fully quit and relaunch LM Studio** — close the window **and** right-click the tray icon → Quit, then start LM Studio again.

**5. Check the tray.** The Serena tray icon appears. Click it to open the dashboard; closing the browser returns to the tray.

Full install, restart rules, and the rejected standalone setup: [docs/install.md](docs/install.md).

---

## Setup reference

### `1 — Install uv`

- Serena runs through `uvx`, so `uvx.exe` must exist on the machine.
- On the reference PC it lives at `C:\Users\Arin-Mn\.local\bin\uvx.exe`. Your Windows username will differ — confirm the full path to `uvx.exe` on your machine.

---

### `2 — Add the MCP entry`

- Add only the `serena` entry to LM Studio's `mcp.json` — the exact block in [Quick start](#quick-start).
- **Full path to `uvx.exe`.** LM Studio could not find bare `uvx` in its PATH, even though a terminal could. The full path fixes it. This was root cause #1 — see [docs/fix-history.md](docs/fix-history.md).
- **Forward slashes in the path.** `C:/Users/Arin-Mn/.local/bin/uvx.exe` is valid JSON. Backslashes break: `\.` in a Windows path is an invalid JSON escape once a backslash is stripped in a copy. Python and Windows both accept forward slashes.
- **`--context claude-code`.** Use this context. `--context ide-assistant` is deprecated — do not use it.

> [!WARNING]
> **Publish only the `serena` entry from `mcp.json`.** A full working `mcp.json` can contain other servers and, in at least one case on the reference PC, an authorisation token in a header. Never commit a full `mcp.json`, a token, or any other credential.

---

### `3 — Set the tray manager`

- Edit `C:\Users\Arin-Mn\.serena\serena_config.yml` so it contains the three lines in [Quick start](#quick-start). A copy of this exact config is in this repo at [`serena_config.yml`](serena_config.yml).

| Setting | Value | Why |
|---|---|---|
| `web_dashboard` | `true` | Enables the web dashboard |
| `web_dashboard_open_on_launch` | `false` | Does not pop a browser window open on launch — the dashboard opens from the tray instead |
| `web_dashboard_interface` | `tray_manager` | Puts Serena in the system tray; the tray icon opens the dashboard |

- `web_dashboard_interface` was unset on the reference PC, and that was root cause #2 — without it, there was no tray manager. See [docs/fix-history.md](docs/fix-history.md).

---

### `4 — Fully quit and relaunch LM Studio`

- Close the LM Studio window **and** right-click the tray icon → Quit, then start LM Studio again. A plain window close is not enough — LM Studio keeps running in the tray, and the new MCP entry is only picked up on a full restart.
- There is nothing else to start. Serena starts with LM Studio; there is no separate server to launch and no PowerShell window to keep alive.

---

### `5 — Check the tray`

- After relaunch, the Serena tray icon appears in the Windows system tray. Click it to open the dashboard in the browser. Closing the browser returns to the tray — Serena keeps running. Closing LM Studio kills Serena.

![Serena Starts With LM Studio — Setup Sequence, 5 steps](https://raw.githubusercontent.com/ArinMn/serena-mcp-lm-studio/main/docs/images/setup-steps.svg)

---

### The rejected standalone setup — do not use it

- A standalone streamable-HTTP setup on port 9121 was tried and it worked. Arin rejected it: it needs a PowerShell window kept open and babysat, and he will not babysit a PowerShell window. Do not recommend it, and do not set it up. The LM Studio-spawned stdio setup above is the supported one.

### LM Studio's local server controls

- LM Studio's local server controls are under **Local Server** in the left sidebar. Do not call it a "Developer tab" — that is not what it is called in LM Studio.

---

## Works with

This is **not LM Studio-only in principle** — Serena is a standard MCP server over stdio, so any host that supports stdio MCP servers can run it the same way. But only one host has been tested live here, and this repo documents that setup exactly.

| Host | Status |
|---|---|
| **LM Studio** | ✅ Tested — confirmed live 2026-12-03 |
| **Bionic** | Not running Serena — Serena was set `"enabled": false` in Bionic's `ng-mcp.json` on 2026-11-28 as a diagnostic test, so Bionic is not running Serena. That was Bionic, not LM Studio. |
| **Any other stdio MCP host** | Should work — standard MCP over stdio, same entry with that host's config path |

LM Studio is the host tested live. Bionic is the most certain of the untested hosts in general — it shares LM Studio's MCP runtime — but Serena is currently disabled there, so do not expect it to work in Bionic until it is re-enabled and tested.

---

## Lifetime

| When | What happens |
|---|---|
| LM Studio starts | Serena starts — automatic, every time |
| Tray icon clicked | Web dashboard opens in the browser |
| Browser closes | Back to the tray — Serena keeps running |
| LM Studio closes | Serena stops with it |

Serena never runs on its own. If LM Studio is not running, Serena is not running. That is the whole point of this setup — nothing to babysit.

---

## Verified

Verified live 2026-12-03, confirmed by Arin 2026-12-03 21:48 PST, on the reference PC (Windows 11, LM Studio):

| Check | Result |
|---|---|
| Serena starts with LM Studio | ✅ Yes — no manual start, no PowerShell window |
| Tray icon opens the dashboard | ✅ Yes |
| Closing the browser returns to the tray | ✅ Yes |
| Closing LM Studio kills Serena | ✅ Yes |

> ⚠️ **Not yet verified:** the in-chat Serena tool-call test in LM Studio — asking the model in chat to actually call a Serena tool and watching it work. That test is still open. See [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1). Do not treat Serena tool calls in LM Studio chat as verified until that issue closes.

More results: [docs/measured-results.md](docs/measured-results.md).

---

## How to ask

Once Serena is running, ask the model in LM Studio chat for coding work in the project Serena knows about — for example, ask it to find where a function is defined, or to list the references to a symbol. Serena's tools are semantic: they use the language server, not text search.

> ⚠️ **The in-chat tool-call test is still unverified.** Asking the model to call a Serena tool in LM Studio chat and confirming it works has not been done yet. Until [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1) closes, treat Serena-in-chat as setup-verified, not tool-call-verified.

---

## Example output

There is no model output to show yet — Serena's startup is the verified part, and it shows up outside the chat: the tray icon, and the dashboard it opens. What you see after a successful setup:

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

Full example: [docs/example-output.md](docs/example-output.md).

---

## Docs

| Page | What's in it |
|---|---|
| [📥 Install](docs/install.md) | Full setup, `mcp.json`, `serena_config.yml`, restart rules, the rejected standalone setup |
| [🏗️ Architecture](docs/architecture.md) | How it works, the startup sequence, the lifetime rules, what Serena does and does not do |
| [📋 Example output](docs/example-output.md) | What a working setup looks like — tray, dashboard, shutdown |
| [📊 Measured results](docs/measured-results.md) | Live verified behavior on the reference PC, and what is still unverified |
| [🛠️ Troubleshooting](docs/troubleshooting.md) | Every common failure and its exact fix |
| [🕘 Fix history](docs/fix-history.md) | What broke, what changed, why the setup looks the way it does |
| [🚀 Posting](docs/posting.md) | Repo layout and pre-push checklist |

---

*Serena v1.0.0 via LM Studio, verified 2026-12-03. Built for a Windows 11 workstation running LM Studio, after one too many PowerShell windows to babysit. Open LM Studio, Serena is already there.*
