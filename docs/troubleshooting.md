# 🛠️ Troubleshooting

[← Back to README](../README.md)

**This page: every common failure and its exact fix.**

---

## Setup summary

| Piece | Value |
|---|---|
| MCP entry in LM Studio's `mcp.json` | Full path `C:/Users/Arin-Mn/.local/bin/uvx.exe`, args `--from git+https://github.com/oraios/serena serena start-mcp-server --context claude-code` |
| Dashboard config in `C:\Users\Arin-Mn\.serena\serena_config.yml` | `web_dashboard: true`, `web_dashboard_open_on_launch: false`, `web_dashboard_interface: tray_manager` |
| After any change | Fully quit and relaunch LM Studio (close the window **and** right-click the tray icon → Quit) |

---

### Serena does not start with LM Studio

**Symptom:** No Serena tray icon after relaunching LM Studio.

**Check, in order:**

| # | Check | Fix |
|---|---|---|
| 1 | **Is the `uvx.exe` path right?** | LM Studio could not find bare `uvx` in its PATH. The `command` in `mcp.json` must be the full path, for example `C:/Users/Arin-Mn/.local/bin/uvx.exe`, with your own Windows username. Confirm `uvx.exe` actually exists at that path. |
| 2 | **Are the slashes forward?** | Backslashes in JSON break the path. Use `C:/...`, not `C:\...`. |
| 3 | **Did you fully quit LM Studio?** | Closing the window is not enough — LM Studio keeps running in the tray. Right-click the tray icon → Quit, then start LM Studio again. |
| 4 | **Is the JSON valid?** | A missing comma or bracket in `mcp.json` breaks every server in it. Check the entry against [docs/install.md](install.md). |

---

### No tray icon, no dashboard

**Symptom:** Serena starts, but there is no tray icon and no way to open the dashboard.

**Fix:** `web_dashboard_interface` is unset in `C:\Users\Arin-Mn\.serena\serena_config.yml`. Set it:

```yaml
web_dashboard: true
web_dashboard_open_on_launch: false
web_dashboard_interface: tray_manager
```

Then fully quit and relaunch LM Studio. This was root cause #2 — see [docs/fix-history.md](fix-history.md).

---

### A browser window pops open on launch

**Symptom:** A browser window opens every time LM Studio starts.

**Fix:** `web_dashboard_open_on_launch` is `true` or missing. Set it to `false` in `serena_config.yml`. The dashboard should open from the tray icon, when you click it — not on launch.

---

### Serena keeps running after LM Studio closes

**Symptom:** The Serena tray icon is still there after LM Studio is closed.

**Fix:** You are probably looking at the standalone streamable-HTTP setup on port 9121, not the LM Studio-spawned one. That setup was rejected — it needs a PowerShell window kept open, and closing LM Studio does not stop it. Remove the standalone setup and use the LM Studio-spawned stdio entry in [docs/install.md](install.md). With the supported setup, closing LM Studio kills Serena.

---

### Serena is not in Bionic

**Symptom:** Serena does not appear in Bionic.

**Explanation:** Serena was set `"enabled": false` in Bionic's `ng-mcp.json` on 2026-11-28 as a diagnostic test. That was Bionic, not LM Studio — the LM Studio setup in this repo is unaffected. Do not "fix" Bionic by copying the LM Studio entry blindly; re-enabling Serena in Bionic is a separate decision, and it has not been tested.

---

### The model does not call Serena tools

**Symptom:** You ask the model for coding work and it never calls a Serena tool.

**Status:** The in-chat Serena tool-call test in LM Studio is still unverified — it has not been run yet. See [Issue #1](https://github.com/ArinMn/serena-mcp-lm-studio/issues/1). This is the known open item, not a configuration bug you should work around by changing the setup. Run the test, record the real result, and update the docs with what actually happened.
