# 📊 Measured results

[← Back to README](../README.md)

**This page: live verified behavior on the reference PC (Windows 11, LM Studio), verified 2026-12-03 and confirmed by Arin 2026-12-03 21:48 PST — and what is still unverified.**

---

## At a glance

| Item | Status |
|---|---|
| Startup, tray, dashboard, shutdown | ✅ Verified |
| In-chat Serena tool call | ❌ Not yet tested — [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1) |

---

## Verified

| Check | Result |
|---|---|
| Serena starts with LM Studio | ✅ Yes — no manual start, no PowerShell window |
| Tray icon opens the dashboard | ✅ Yes |
| Closing the browser returns to the tray | ✅ Yes |
| Closing LM Studio kills Serena | ✅ Yes |

The setup does what it claims: Serena's lifetime is LM Studio's lifetime. Open LM Studio, Serena is there. Close LM Studio, Serena is gone.

---

## Still unverified — Issue #1

| Check | Result |
|---|---|
| In-chat Serena tool call in LM Studio | ❌ Not yet tested — asking the model in chat to actually call a Serena tool and watching it work has not been done |

The startup is verified. The tool calls are not. Until [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1) closes, treat Serena-in-chat as setup-verified, not tool-call-verified. Do not claim Serena tools work in LM Studio chat until that test passes.

---

## What was rejected

A standalone streamable-HTTP Serena server on port 9121 worked, but Arin rejected it — it needs a PowerShell window kept open and babysat. It is not the supported setup, and it is not recommended here.

---

## What Serena does not change

Serena does not help models load, and it does not affect GPU offload, KV cache, or speed. Those numbers belong to the model and LM Studio, not to Serena — so there are no load or speed figures in this repo.
