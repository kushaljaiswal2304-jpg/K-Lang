# K-Lang (v27.4)

> **Status:** Under active development — feedback, bug reports, and ideas are welcome via GitHub Issues.
>
> **Try it live in your browser:** https://kushaljaiswal2304-jpg.github.io/K-Lang/

**K-Lang** is a self-contained, beginner-friendly, plain-English programming language and mobile-first IDE that runs directly inside a single HTML file (`K_Lang-v27.html`) with no build step or installation required.

---

## Features

- **Easy plain-English syntax:** Statements end with `.`, optional filler words (`Firstly.`, `So.`, `Now.`, `Then.`), curly-quote normalization for mobile keyboards, and clear typo hints (`"Did you mean...?"`).
- **Inline math & clear text joining:** Write math directly (`Score=(Score + 5).`, `Print((Score + 5) * 2).`), use `&` or `JoinText(a, b, Out)` when you always want text joined, and `AddNums(a, b, Out)` for guaranteed numeric addition.
- **Nested data & JSON:** Built-in `FromJSON`, `ToJSON`, `NestList`, `NestBook`, and 1-based dot-path `Pick(Root, "players.1.name", Who)`.
- **Control flow, functions & simple OOP:** `If`/`OrIf`/`Otherwise`, `Check`/`When`, `While`, `Until`, `For`, `Repeat`, `Try`/`IfError`, `Make`/`Do`/`Give`, `Class`/`Extends`/`New`/`Method`/`Tell` (with optional `Start()` constructor hook).
- **2D Canvas, Sprites, Audio & 3D:** 190+ built-in commands, HTML5 Canvas 2D drawing, sprites, keyboard/touch controls, Web Audio retro SFX/beeps, and optional Three.js r128 3D inside `JS.` blocks.
- **IDE built right in:**
  - Multi-file project tabs (`main.klang`, `+ File`) with `Include("file").`
  - Pinned **Import** and **Export** buttons (`.klang` files, add as tab, `.html` apps, `.json` backups, paste code, copy to clipboard)
  - Live autocomplete bar with parameter hints
  - Step debugger (tap line numbers for breakpoints, click 🐞 to step & inspect variables)
  - High-capacity IndexedDB storage (with `localStorage` fallback), automatic version history snapshots, and JSON backup/restore
  - Two-way **K-Lang ↔ HTML5** converter (auto-run, theme parity, in-page `Ask` dialog, multi-file round-trip)
- **Escape hatches:**
  - `JS. ... EndJS.` for full browser JavaScript APIs (`fetch`, WebSockets, WebGL, etc.)
  - `Page. ... EndPage.` for full-screen HTML/CSS/Canvas apps inside a sandboxed `iframe`

---

## Quick Example

```text
Score=(10).
Score=(Score + 5).
Print("Score: " & Score).

FromJSON("{\"players\":[{\"name\":\"Ada\"}]}", Data).
Pick(Data, "players.1.name", Who).
Print(Who).
```

---

## How to Run & Development

1. Download or clone this repository.
2. Open `K_Lang-v27.html` directly in any modern desktop or mobile browser (works offline for core K-Lang).
   - *Tip:* Serving it over a local HTTP server (e.g. `python3 -m http.server 8000`) enables Web Crypto encryption (`PBKDF2` + `AES-GCM`) and Web Workers across all browsers.
3. Optional external features (loaded on demand from CDNs when used):
   - **3D mode (`use3D`):** Three.js r128 (`cdnjs.cloudflare.com`)
   - **HTML → K-Lang converter:** Acorn 8.11.3 (`cdn.jsdelivr.net`)

### Development Notes
- Everything lives in `K_Lang-v27.html` across three sections: HTML/CSS UI shell, `#klang-engine` (compiler & runtime), and `#klang-ui` (editor, storage, debugger, converter).
- Please open an issue before making large changes, and include a small K-Lang snippet when reporting bugs.

---

## Security & Safety Notes

- **Local profiles only:** The sign-in screen creates **local browser profiles** (hashed with PBKDF2 100k iterations and AES-256-GCM encrypted project storage when `crypto.subtle` is available). It is **not** a cloud login or server-side security system. Clearing browser data deletes local projects unless you export a backup from **Home → Export backup**.
- **Do not run untrusted `JS.` or `Library()` code blindly:**
  - `JS.` blocks run in the main browser window if explicitly allowed (and can access browser storage/DOM/network).
  - Imported `.klang`, HTML, and backup files trigger a **Review before running** prompt with a **Safe Worker** option (Web Worker with a 4-second timeout for pure JS).
  - `Library()` only permits `cdnjs.cloudflare.com`, `cdn.jsdelivr.net`, and `unpkg.com`, but still executes remote third-party scripts when allowed.
- **`Page.` isolation:** `Page.` blocks render inside a sandboxed `iframe` without `allow-same-origin` and validate `postMessage` storage payloads (plain objects only, prototype keys stripped, 1 MB cap, SHA-256 key hash).
- **No secrets:** Never paste private API keys or real passwords inside K-Lang programs.
- **Reporting vulnerabilities:** Please open a GitHub issue (without sharing private data) or contact the repository owner directly.

---

## Changelog

- **v27.4** — Major **HTML → K-Lang** converter upgrade: fixed the 21,000-line `Shared` variable explosion (now emits `Shared` only for globals actually used inside each function), added conversion for `for..of`, `switch`/`case`, `try`/`catch`, objects (`Book`/`Put`), arrow functions, ternaries, `Math.min/max/pow/sin/cos/tan/random`, string methods (`Upper`/`Lower`/`Tidy`/`Includes`/`Swap`/`Split`/`Join`), `JSON.parse`/`JSON.stringify`, inline math, Canvas 2D (`Setup`/`Color`/`Draw`/`Erase`/`Text`), and allowed CDN `<script src>` → `Library()`, while keeping complex WebGL/Three.js code runnable inside clean labeled `JS.` blocks instead of deleting it as `// NOT CONVERTED:`.
- **v27.3** — Smart HTML import (detects full Canvas/WebGL/3D HTML5 apps like *Sky Fleet* and offers 1-tap **Wrap in `Page.`** so they run 100% identically; raises HTML import limit to 5 MB), fixed `Background()` to accept CSS gradients, prevented `fromHtml` from generating variable names that shadow commands (e.g. `size`), and fixed mobile header logo wrapping.
- **v27.2** — Added pinned **Import** and **Export** buttons next to the file tabs bar (`.klang`, add as tab, `.html`, `.json` backup, paste code, copy to clipboard) and fixed multi-file Undo on `Open`.
- **v27.1** — Upgraded **K-Lang → HTML5** converter (auto-run, theme parity, in-page `Ask` dialog, `Page.` close hook, SHA-256 keys, safe storage fallback, responsive 3D canvas) and fixed multi-file round-trip in **HTML → K-Lang**.
- **v27.0** — Fixed 7 minor bugs; added inline math, `&`/`JoinText`/`AddNums`, nested JSON/Lists/Books (`FromJSON`, `ToJSON`, `NestList`, `NestBook`, `Pick`), `Class ... Extends` + `Start()`, multi-file tabs & `Include()`, IndexedDB + backups + history, autocomplete bar, step debugger, PBKDF2/AES-GCM local profiles, untrusted `JS.`/`Library()` trust prompt + Safe Worker, and hardened `Page.` sandbox.

---

## License

No license is granted. **All rights reserved** by the repository owner (`kushaljaiswal2304-jpg`). The repository is publicly viewable on GitHub for reading and feedback only unless explicitly licensed later.
