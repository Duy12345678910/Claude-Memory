---
name: dpq-workshop-website
description: DPQ Workshop website (wood interiors for yachts & hotels) — location, stack, current state, how to deploy
type: project
---

The user's website for **DPQ Workshop** (Công ty TNHH DPQ), a Vietnamese wood-interior fit-out company.
On their Windows PC: `C:\Users\azzce\OneDrive\Documents\dpq-workshop-website`; the site itself is in `dpq-workshop/`.
The site is for the user's parents' company. All site text is in Vietnamese.

State as of 2026-12-30: fully rebuilt ("v2"), light and interactive, each section with its own hands-on element:
- Hero yacht with a steel porthole that follows the mouse and grows into the ship on scroll; four sliding cabin doors with real photos; endless draggable photo wall; 3D cabinet with a wood sample deck; carpenter's tape measure for the 5 steps; reviews as swinging door hangers; large tap-to-call number.
- Look: colours from the logo (cobalt, navy, orange) plus mahogany, one font (Archivo, self-hosted). No GSAP or Lenis; own small helpers in `src/core.js`. three.js loads only when the visitor stops at the cabinet.
- Edit in `src/` (one html/css/js per section), never in `dpq-workshop/`, which is build output. Build: `npm i` in a folder outside OneDrive with esbuild and three@0.160.0, set DPQ_TOOLS to it, `node src/build.mjs`, then `python src/zip.py`.
- Deploy: upload `dpq-workshop-deploy.zip` to EdgeOne Pages. The old design is kept in `dpq-workshop-v1-backup.zip`.
- Content focuses on **yachts (du thuyền) and hotels (khách sạn)**. The user removed Liền kề and Penthouse.
- The yacht photos come from https://www.lasenofthebaycruises.com/ (link given by the user; DPQ did that interior). Larger originals from the ship owner would be sharper.
- Speed matters: test scrolling in a real browser on the user's PC (GeForce GT 430), since headless Chrome misses GPU freezes.

**Why:** It is the user's main recent coding project.
**How to apply:** When the user mentions "my website" or "the workshop site", it is this one. Business facts are in [[dpq-company-facts]]; the user's design taste is in [[design-taste-american-editorial]].
