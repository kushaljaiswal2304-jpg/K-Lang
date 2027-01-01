# K-Lang (v28.4)

> **Status:** Under active development — feedback, bug reports, and ideas are welcome via GitHub Issues.
>
> **Try it live in your browser:** https://kushaljaiswal2304-jpg.github.io/K-Lang/

**K-Lang** is a self-contained, beginner-friendly, plain-English programming language, mobile-first IDE, and in-browser Android APK builder that runs directly inside a single HTML file (`K_Lang-v28.html`) with no build step or installation required.

---

## Features

- **Easy plain-English syntax:** Statements end with `.`, optional filler words (`Firstly.`, `So.`, `Now.`, `Then.`), one-line `If` / `OrIf` / `While` / `Until` (`If Score>5 Then.`), inline `Make` calls everywhere, curly-quote normalization for mobile keyboards, and clear typo hints (`"Did you mean...?"`).
- **Inline math & clear text joining:** Write math directly (`Score=(Score + 5).`, `Print((Score + 5) * 2).`), use `&` or `JoinText(a, b, Out)` when you always want text joined, and `AddNums(a, b, Out)` for guaranteed numeric addition.
- **Nested data & JSON:** Built-in `FromJSON`, `ToJSON`, `NestList`, `NestBook`, and 1-based dot-path `Pick(Root, "players.1.name", Who)`.
- **Control flow, functions & simple OOP:** `If`/`OrIf`/`Otherwise`, `Check`/`When`, `While`, `Until`, `For`, `Repeat`, `Try`/`IfError`, `Make`/`Do`/`Give`, `Class`/`Extends`/`New`/`Method`/`Tell` (with optional `Start()` constructor hook).
- **Built-in 2D & 3D Physics Engines:**
  - **2D (`Include("physics").`):** Drop one line into any 2D game for gravity, bouncing, friction, mass, solid floors/platforms, box & circle collisions, world walls, grounded `Hop()`, `OnGround()`, and `Colliding()` — works 100% offline & in exported HTML5/APKs.
  - **3D (`Include("physics3d").`):** One-line 3D physics with zero JavaScript! `Box3D` and `Sphere3D` automatically get real 3D gravity, bouncing, friction, mass, stacking, rolling spin & grounded `Hop3D()` (`Floor3D` is solid), rendered via `Show3D()`. Also exposes `usePhysics3D()` inside `JS.` + `use3D()`.
- **UI controls, 2D Canvas, Sprites, Audio & 3D:** 225+ built-in commands including `Choice(...)` dropdown menus, HTML5 Canvas 2D drawing, sprites, keyboard/touch controls, Web Audio retro SFX/beeps, and optional Three.js r128 3D.
- **In-browser Android APK Builder (`My Apps`):** Export signed Android `.apk` files (RSA-2048, APK Signature Scheme v2) with custom name, version, icon, splash screen, persistent signing keys, update builds, backup/restore, and delete with Undo.
- **IDE built right in:**
  - Multi-file project tabs (`main.klang`, `+ File`) with `Include("file").`
  - Pinned **Import** and **Export** buttons (`.klang` files, add as tab, `.apk` Android app, `.html` apps, `.json` backups, paste code, copy to clipboard)
  - Live autocomplete bar with parameter hints
  - Step debugger (tap line numbers for breakpoints, click 🐞 to step & inspect variables)
  - High-capacity IndexedDB storage (with `localStorage` fallback), automatic version history snapshots, and JSON backup/restore
  - Two-way **K-Lang ↔ HTML5** converter (auto-run, theme parity, in-page `Ask` dialog, multi-file round-trip, `:root` CSS variable resolution, and readable `Screen.` conversion for full 3D/WebGL & multi-canvas apps like *Sky Fleet*)
- **Escape hatches:**
  - `Screen("Title"). ... EndScreen.` for readable, isolated full-screen apps (combining `Library`, `FontLink`, `Style.`, `Canvas`, `Section`, `Title`, `Label`, `Button`, `Choice`, `Class`, `Css`, `Attr`, and `JS.`)
  - `JS. ... EndJS.` for full browser JavaScript APIs (`fetch`, WebSockets, WebGL, `use3D()`, `usePhysics3D()`, etc.)
  - `Page. ... EndPage.` for full-screen HTML/CSS/Canvas apps inside a sandboxed `iframe`

---

## Quick Example

```text
Include("physics3d").
World3D(420, 280).
Floor3D("ground", 0, 0, 0, 14, 1, 14, "#22c55e").
Sphere3D("ball", 0, 6, 0, 0.75, "#38bdf8").
Bounce3D("ball", 0.85).
Repeat(99999).
  Show3D().
EndRepeat.
```

---

## How to Run & Development

1. Download or clone this repository.
2. Open `K_Lang-v28.html` directly in any modern desktop or mobile browser (works offline for core K-Lang & 2D physics).
   - *Tip:* Serving it over a local HTTP server (e.g. `python3 -m http.server 8000`) enables Web Crypto encryption (`PBKDF2` + `AES-GCM`) and Web Workers across all browsers.
3. Optional external features (loaded on demand from CDNs when used):
   - **3D mode (`World3D` / `use3D`):** Three.js r128 (`cdnjs.cloudflare.com`)
   - **HTML → K-Lang converter:** Acorn 8.11.3 (`cdn.jsdelivr.net`)

### Development Notes
- Everything lives in `K_Lang-v28.html` across three sections: HTML/CSS UI shell, `#klang-engine` (compiler & runtime), and `#klang-ui` (editor, storage, debugger, converter).
- Please open an issue before making large changes, and include a small K-Lang snippet when reporting bugs.

---

## Security & Safety Notes

- **Local profiles only:** The sign-in screen creates **local browser profiles** (hashed with PBKDF2 100k iterations and AES-256-GCM encrypted project storage when `crypto.subtle` is available). It is **not** a cloud login or server-side security system. Clearing browser data deletes local projects unless you export a backup from **Home → Export backup**.
- **Do not run untrusted `JS.` or `Library()` code blindly:**
  - `JS.` blocks run in the main browser window if explicitly allowed (and can access browser storage/DOM/network).
  - Imported `.klang`, HTML, and backup files trigger a **Review before running** prompt with a **Safe Worker** option (Web Worker with a 4-second timeout for pure JS).
  - `Library()` only permits `cdnjs.cloudflare.com`, `cdn.jsdelivr.net`, and `unpkg.com`, but still executes remote third-party scripts when allowed.
- **`Page.` & `Screen.` isolation:** Both render inside a sandboxed `iframe` without `allow-same-origin` and validate `postMessage` storage payloads (plain objects only, prototype keys stripped, 1 MB cap, SHA-256 key hash). `Screen.` also restricts `Item` tags, blocks unsafe `on*`/`srcdoc`/`javascript:` attributes & URLs, and only permits `fonts.googleapis.com` for `FontLink()`.
- **No secrets:** Never paste private API keys or real passwords inside K-Lang programs.
- **Reporting vulnerabilities:** Please open a GitHub issue (without sharing private data) or contact the repository owner directly.

---

## Changelog

- **v28.4** — Added built-in **3D Physics Engine** activated with `Include("physics3d").` + plain-English 3D commands (zero JavaScript needed!): `World3D`, `Camera3D`, `Sky3D`, `Hud3D`, `Floor3D`, `Box3D`, `Sphere3D`, `Solid3D`, `Physics3D`, `Physics3DOff`, `Gravity3D`, `Bounce3D`, `Friction3D`, `Mass3D`, `Push3D`, `SetSpeed3D`, `GetSpeed3D`, `Place3D`, `Pos3D`, `Hop3D`, `OnGround3D`, `Colliding3D`, `Delete3D`, `Show3D`, and `PhysicsStep3D`. `Box3D`/`Sphere3D` automatically get 3D gravity, box/sphere collisions, mass-weighted impulses, friction, bounce, stacking & rolling spin (`Floor3D` is solid). Also exposes `usePhysics3D()` inside `JS.` + `use3D()`, adds touch listeners on the 3D canvas, Reference docs, and a playable **3D Physics Demo** example.
- **v28.3** — Added built-in **2D Physics Engine** activated with a single line: `Include("physics").` (works offline, even in single-file projects, exported HTML5, and Android APKs). Includes 15 plain-English commands (`Physics`, `Solid`, `Gravity`, `Walls`, `Bounce`, `Friction`, `Mass`, `Push`, `SetSpeed`, `GetSpeed`, `Hop`, `OnGround`, `Colliding`, `PhysicsOff`, `PhysicsStep`), 4-substep rigid-body solver (box/box, circle/circle, circle/box collisions, mass-weighted impulse, friction, grounded detection, circle rendering in `ShowSprites()`), automatic stepping every `Frame()`, Reference docs, and a playable **Physics Demo** example.
- **v28.2** — Major **HTML → K-Lang** converter fix: fixed the runtime crashes found when running converted *Sky Fleet* (`Cannot read properties of null`, lost `<canvas>`/`<select>` elements, unresolved `var(--...)` CSS variables, `inherit` font values, split `JS.` scopes); added `Choice("id", "val:Label", "val2:Label2*")` dropdowns (in both K-Lang IDE and exported HTML5) and readable **`Screen("Title"). ... EndScreen.`** blocks (with `Style.`, `Library`, `FontLink`, `Canvas`, `Section`, `Title`, `Label`, `Button`, `Choice`, `TextInput`, `TextArea`, `Picture`, `Link`, `Item`, `Class`, `Css`, `Attr`, and `JS.`) running safely inside K-Lang's sandboxed iframe; resolved `:root` CSS custom properties & shorthands; merged consecutive `JS.` fallback lines and added a whole-script coherence guard; upgraded Canvas 2D conversion; skipped empty wrapper clutter; and assigned safe non-colliding DOM `id`s on created UI elements.
- **v28.1** — Fixed all bugs found in `K_Lang-v28`: fixed inline `Make` calls in `OrIf` (now lazy via `Otherwise`/`If`), `While`/`Until` (safe with `Skip()`), case-insensitive matching (without clobbering built-in commands like `Add`), `Circle`/`Draw`/`Give`/`New`/`Do` arguments, and `_kl_rN` temp collisions; added one-line `Until` and `If ... Then <stmt>`; fixed `Shared` warning walk for `Try`/`IfError`, `Check`/`When`, and `Private`; removed silent `wrapAsPage` overrides when choosing **Convert to K-Lang**; hardened `ApkKit` (`crypto.subtle` guard), encrypted `My Apps` storage (protects RSA private signing keys), added `loadApps` error guard, fixed `closeHome()` double-modal bug, fixed splash Quirks Mode & null check, fixed `picture()` URL leak, validated `#a-restore` backups & Android package names, added **Delete** with Undo, Escape/backdrop close, `editingPkg` reset, and bumped version from `27.4` → `28.1`.
- **v28.0** — Added in-browser **Android APK Builder (`ApkKit` + `My Apps`)** with RSA-2048 APK Signature Scheme v2 signing, persistent keys, icon/splash/version customization, one-line `If`/`OrIf`/`While`, inline `Make` calls, and `Shared` warnings inside `Make`.
- **v27.4** — Major **HTML → K-Lang** converter upgrade: fixed the 21,000-line `Shared` variable explosion (now emits `Shared` only for globals actually used inside each function), added conversion for `for..of`, `switch`/`case`, `try`/`catch`, objects (`Book`/`Put`), arrow functions, ternaries, `Math.min/max/pow/sin/cos/tan/random`, string methods (`Upper`/`Lower`/`Tidy`/`Includes`/`Swap`/`Split`/`Join`), `JSON.parse`/`JSON.stringify`, inline math, Canvas 2D (`Setup`/`Color`/`Draw`/`Erase`/`Text`), and allowed CDN `<script src>` → `Library()`, while keeping complex WebGL/Three.js code runnable inside clean labeled `JS.` blocks instead of deleting it as `// NOT CONVERTED:`.
- **v27.3** — Smart HTML import (detects full Canvas/WebGL/3D HTML5 apps like *Sky Fleet* and offers 1-tap **Wrap in `Page.`** so they run 100% identically; raises HTML import limit to 5 MB), fixed `Background()` to accept CSS gradients, prevented `fromHtml` from generating variable names that shadow commands (e.g. `size`), and fixed mobile header logo wrapping.
- **v27.2** — Added pinned **Import** and **Export** buttons next to the file tabs bar (`.klang`, add as tab, `.html`, `.json` backup, paste code, copy to clipboard) and fixed multi-file Undo on `Open`.
- **v27.1** — Upgraded **K-Lang → HTML5** converter (auto-run, theme parity, in-page `Ask` dialog, `Page.` close hook, SHA-256 keys, safe storage fallback, responsive 3D canvas) and fixed multi-file round-trip in **HTML → K-Lang**.
- **v27.0** — Fixed 7 minor bugs; added inline math, `&`/`JoinText`/`AddNums`, nested JSON/Lists/Books (`FromJSON`, `ToJSON`, `NestList`, `NestBook`, `Pick`), `Class ... Extends` + `Start()`, multi-file tabs & `Include()`, IndexedDB + backups + history, autocomplete bar, step debugger, PBKDF2/AES-GCM local profiles, untrusted `JS.`/`Library()` trust prompt + Safe Worker, and hardened `Page.` sandbox.

---

## License

No license is granted. **All rights reserved** by the repository owner (`kushaljaiswal2304-jpg`). The repository is publicly viewable on GitHub for reading and feedback only unless explicitly licensed later.
