---
name: dashboard-mod
description: The user's Vietnamese dashboard mod for Claude Code (/bang): where it lives, how to update it, design asked for
metadata:
  type: project
---

`bang-dieu-khien` is the user's own Claude Code mod, installed at user scope (whole computer). Command: `/bang`. UI text is Vietnamese.

- Source: `C:\Users\azzce\Documents\mods\bang-dieu-khien` (marketplace `mod-cua-toi`, type: directory).
- To ship a change: bump `version` in plugin.json, run `claude plugin test`, then `claude plugin marketplace update mod-cua-toi` and `claude plugin update bang-dieu-khien@mod-cua-toi`; restart the app.
- `claude` is not on PATH; use the `claude.exe` under `%LOCALAPPDATA%\Claude-Data\...\claude-code\<version>\`.
- Design asked for on 2026-12-26: white plus several colours, high-end, not raw-looking. Version 1.2.0 did this.

See [[design-taste-american-editorial]].

Version 2.0.0 (2026-12-26) added a "liquid glass" theme over a vector redraw of the user's terracotta picture (`hooks/look.ts`); `/kinh` toggles it.

Version 2.1.0 (2026-12-31): the user asked to delete the theme, so the liquid glass look, `/kinh` and `look.ts` were removed; the dashboard stays. Old copy: `C:\Users\azzce\Documents\mods\bang-dieu-khien-backup-2.0.1`.
