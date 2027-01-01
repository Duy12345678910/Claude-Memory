---
name: huddle-app
description: Huddle, the user's own desktop app that runs several Claude sessions on one map
type: project
---

Built 2027-01-01 as the user's own take on Morphy: a folder on a map, Claude session cards tied to it, token use per card and in total. Windows PC only.
- Source: `C:\Users\azzce\Documents\huddle` (Electron + Claude Agent SDK, not a git repo). `npm run build` writes `dist\Huddle-win32-x64`; the desktop shortcut points there.
- Tests use a mock API and cost no tokens: `npm test` opens no window, `node tests/app.test.js` opens one off-screen.
- Morphy's license forbids unpacking it or copying its code or design, so Huddle is written from scratch with its own look.
- On that day the PC's Claude Code settings sent chats to a local router (127.0.0.1:3456) that was not running. That is why Morphy showed ECONNREFUSED. Huddle's "Claude account" connection skips those settings.

Related: [[windows-pc-specs]], [[design-taste-american-editorial]]
