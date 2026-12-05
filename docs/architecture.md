# 🏗️ Architecture

[← Back to README](../README.md)

How Serena starts with LM Studio, what owns its lifetime, and what Serena does and does not do.

---

## How it works

![Serena Starts With LM Studio — 5 Steps](https://raw.githubusercontent.com/ArinMn/serena-mcp-lm-studio/main/docs/images/how-it-works.svg)

1. **You** — open LM Studio.
2. **LM Studio** — spawns Serena over stdio with the full `uvx.exe` path.
3. **Serena** — starts its MCP server with the `claude-code` context.
4. **Language Servers** — Serena connects to language servers for semantic code tools.
5. **Model** — in LM Studio chat, calls Serena's tools when you ask for coding work.

LM Studio owns Serena's lifetime. It starts Serena when LM Studio starts, and kills it when LM Studio closes. There is no separate process to manage, no port to remember, and no window to keep alive.

---

## The startup sequence

![Serena Starts With LM Studio — 5 Steps](https://raw.githubusercontent.com/ArinMn/serena-mcp-lm-studio/main/docs/images/setup-steps.svg)

1. **Install uv** — so `uvx.exe` exists on the machine.
2. **Add the MCP entry** — full path to `uvx.exe` in LM Studio's `mcp.json`.
3. **Set the tray manager** — `web_dashboard_interface: tray_manager` in `serena_config.yml`.
4. **Fully quit and relaunch LM Studio** — close the window and quit from the tray icon.
5. **Serena starts with LM Studio** — tray icon appears, dashboard opens from the tray.

---

## The two pieces

| Piece | File | What it controls |
|---|---|---|
| MCP entry | LM Studio's `mcp.json` | How LM Studio spawns Serena: full `uvx.exe` path, `--from git+https://github.com/oraios/serena`, `serena start-mcp-server --context claude-code` |
| Dashboard config | `C:\Users\Arin-Mn\.serena\serena_config.yml` | The web dashboard: on, not auto-opening, tray manager interface |

Nothing else is needed. No standalone server, no port, no extra script.

---

## Lifetime rules

- **LM Studio starts → Serena starts.** Automatic, every time.
- **Tray icon → dashboard.** Click the Serena tray icon to open the web dashboard in the browser.
- **Browser closes → back to the tray.** Serena keeps running.
- **LM Studio closes → Serena stops.** Closing LM Studio kills Serena.
- **Serena never runs on its own.** If LM Studio is not running, Serena is not running. That is the whole point of this setup — nothing to babysit.

---

## What Serena does

Serena is an MCP coding toolkit. It exposes semantic code tools — powered by language servers — to the model as MCP tools. The model can ask Serena to find definitions, list references, and navigate code by meaning, not by text search.

## What Serena does not do

- **It does not help models load.** Model loading is LM Studio's job; Serena is not involved.
- **It does not affect GPU offload, KV cache, or speed.** Serena adds tools, not performance.
- **It is not a skill.** LM Studio has no skill system. Serena plugs in via MCP only.
- **It does not run in Bionic right now.** Serena was set `"enabled": false` in Bionic's `ng-mcp.json` on 2026-11-28 as a diagnostic test. That was Bionic, not LM Studio — the LM Studio setup in this repo is unaffected.

---

## The rejected alternative

A standalone streamable-HTTP Serena server on port 9121 worked, but it needs a PowerShell window kept open and babysat. Arin rejected it. The LM Studio-spawned stdio setup is the supported one, because LM Studio owns the process lifetime.
