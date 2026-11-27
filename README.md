# math123
Ai math
<p align="center">
  <img src="design/omnisolve-logo.png" width="110" alt="OmniSolve logo" />
</p>

<h1 align="center">OmniSolve</h1>
<p align="center"><b>Snap it · Translate it · Solve it.</b><br/>
A cross-platform app that combines Photomath-style step-by-step math solving with Google-Translate-style language translation.</p>

<p align="center">
  <img src="design/v8-desktop.png" width="820" alt="OmniSolve desktop" />
</p>

## 🚀 Quick start

**No install. No build. No internet.** Grab [`omnisolve.html`](omnisolve.html) and double-click it —
the whole app (solver, graphs, camera, OCR-free samples, themes, boot screen) is one 384 KB file.

```bash
git clone https://github.com/dadadad38331/math123.git
cd math123
open omnisolve.html          # macOS   (Linux: xdg-open, Windows: start)
```

Prefer a local server, or want to hack on it?

```bash
npm run serve      # static server -> http://localhost:3000
npm run build      # rebuild the single file from standalone/v8/ sources
npm run verify     # CI guard: copies in sync, no placeholders, all scripts parse
npm test           # backend solver suite (18 tests)
```

## 📦 What's in the repo

| Path | What it is |
|---|---|
| **`omnisolve.html`** | ⭐ The app — one self-contained offline file |
| `docs/` | The same file — this is the folder GitHub Pages serves |
| `standalone/v8/` | Current sources: `engine.js` (solver) + `app.template.html` (UI) |
| `standalone/v2…v7/` | Earlier versions, kept as reference/fallback |
| `scripts/` | `build`, `verify-build`, `serve` |
| `backend/` | Optional Express API — server-side OCR, translation, AI proxy ([docs](backend/README.md)) |
| `mobile/` | Expo / React Native starter ([docs](mobile/README.md)) |
| `design/` | Logo + screenshots used in this README |
| `.github/workflows/` | `pages.yml` (deploy) and `ci.yml` (verify + test) |

## 🌍 Live site

**<https://dadadad38331.github.io/math123/>** — served straight from the `docs/` folder.

To (re)enable it: **Settings → Pages → Build and deployment → Source: Deploy from a branch →
Branch `main` → Folder `/docs` → Save.** No command line and no Actions run required.
The included `.github/workflows/pages.yml` is an optional alternative (set Source to
*GitHub Actions* instead). See [`PUSH-TO-GITHUB.md`](PUSH-TO-GITHUB.md) for the
browser-only upload walkthrough.

Because the app is a single file with no external requests, it works identically hosted,
offline, or opened straight from disk.

## 🧩 How the single file is built

```
standalone/v8/app.template.html   ← UI, styles, interactions  (__ENGINE__ / __LOGO__ slots)
standalone/v8/engine.js           ← the math engine
standalone_logo_b64.txt           ← the app icon, inlined as a data URI
        └── npm run build ──>  omnisolve.html  +  docs/index.html
```

`npm run verify` fails CI if the two shipped copies drift apart, if a placeholder survives the
build, or if any inline `<script>` stops parsing.

---

---

## ⭐ NEW — v8: levels & badges removed

The gamification layer (XP, levels, badges, streaks, the header level pill, the mobile `⚡ Lv` chip and the *Level & badges* rows) has been **fully removed** — markup, styles, logic, ⌘K command and stored data. Any `omnisolve_xp` value saved by an earlier version is cleared on load. Solving is now quiet again: no XP popups, no level-up toasts, no badge notifications.

The mobile action bar is now just **Solve →** and **⌘**, and the header is back to sound · accent · history · settings · theme · AI.

Verified: **19/19 checks, 30/30 sample problems on desktop AND mobile, zero console errors, zero leftover references.**

---

## v7: properly built for phones

OmniSolve is now a real mobile app experience, not a shrunk desktop page.

| Home | Touch graph |
|---|---|
| ![mobile](design/v7-mobile-hero.png) | ![graph](design/v7-mobile-graph.png) |

| Quick controls sheet | Fullscreen graph |
|---|---|
| ![more](design/v8-mobile-more.png) | ![fullscreen](design/v7-mobile-fullscreen.png) |

### 🐛 The bug that broke everything on phones
The header's action row had a **465 px minimum width**, so a 390 px phone rendered the whole page zoomed out (and the header wrapped to 143 px tall). The header is now a single **61 px** row and the layout viewport is exactly the device width — **no horizontal overflow at 390 px, 360 px, or in landscape**.

### 👆 Real touch support
- **Graphs respond to fingers** — rewritten from mouse-only events to **Pointer Events**: one-finger **drag to pan**, **two-finger pinch to zoom**, **tap to inspect** a point, double-tap/dbl-click to reset. `touch-action` is scoped to the canvas so the page still scrolls normally around it.
- **Fixed a latent crash** present since v3: the hover/inspect branch referenced an undefined `v`, throwing `v is not defined`. It never fired on desktop tests but crashed on the first touch inspect.
- The inspect tooltip is now **clamped inside the canvas** instead of floating off-screen, and the fullscreen button uses a real **SVG icon** (the `⛶` glyph rendered as a tofu box).

### 📱 App-like chrome
- **Sticky bottom action bar** — **Solve →** · `⌘` quick actions, always reachable with your thumb. It mirrors the solve button's spinner/✓ state and hides behind a fullscreen graph.
- **“⋯” Quick controls sheet** — sound, five accent swatches, Connect AI, focus mode, shortcuts, replay intro. Slides up from the bottom with a grab handle.
- **Bottom sheets everywhere** — command palette and shortcut sheet dock to the bottom edge; history goes full-width.
- **Collapsible samples** — the 30 chips fold to ~150 px with a fade and a *Show all samples ▾* toggle, instead of eating two screens.

### ✅ Mobile correctness
- **Every visible button ≥ 40 px tall** (chips 42, icon buttons 40, primary actions 48–52).
- **All inputs at 16 px** so iOS Safari doesn't zoom on focus.
- **Safe-area insets** (`viewport-fit=cover`) for notches and home indicators; `theme-color` follows light/dark.
- Tighter drop zone, panels and typography; answer-action buttons become a 2×2 grid; long expressions wrap instead of overflowing.
- Desktop is untouched — two columns, full header, no bottom bar.

Verified in a real headless browser with touch emulation: **27/27 mobile tests, 30/30 sample problems on mobile AND desktop, boot replay on both, zero console errors.**

---

## v6 “cool pass”: the site feels alive

OmniSolve went from a clean tool to something that feels like a product you want to play with.

| Light | Dark (glass + constellation) |
|---|---|
| ![hero](design/v6-hero.png) | ![dark](design/v6-dark.png) |

| Focus mode | Shortcut sheet |
|---|---|
| ![zen](design/v6-zen.png) | ![shortcuts](design/v6-shortcuts.png) |

| Settings | Mobile |
|---|---|
| ![settings](design/v6-settings.png) | ![mobile](design/v8-mobile.png) |

### 🌌 A living interface
- **Ambient constellation** — a canvas particle field drifts behind the app, links nearby nodes, and **reaches toward your cursor**. Colours follow your accent theme; it pauses when the tab is hidden and switches off for reduce-motion.
- **Cursor spotlight** — a soft glow tracks the pointer across the page.
- **Glass panels** — translucent surfaces, an animated neon top strip, a cursor-tracked sheen and a neon outline on hover.
- **Magnetic buttons** — the solve button and icon buttons lean toward your cursor; chips lift on hover; cards raise on hover.
- **3D demo card** — the idle preview tilts in perspective as you move over it.

### 🎬 Live solver reel
When the solution panel is empty it **types a real problem and solves it** with the actual engine — `2x + 5 = 13` → `x = 4`, then quadratic, derivative, definite integral, tangent, trig… ten in rotation. Hover to pause; it stops the moment you solve something yourself.

### 🧘 Focus mode & shortcuts
- **Alt+Z** hides the capture column and centres the solution for distraction-free reading; a floating exit pill (or Esc) brings it back.
- **?** opens a keyboard-shortcut sheet; new **Alt** combos for replay, theme, save-image, print and clear.
- **Answer shockwave** — a light ring bursts out of the final answer alongside the confetti, and the solve button flashes green ✓.
- New ⌘K commands: *Focus mode, Keyboard shortcuts, Quick controls, Toggle visual effects, Toggle demo reel*.
- Everything is switchable in **Settings → Visual effects / Live demo reel**, and respects reduce-motion.

Verified in a real headless browser: **30/30 sample problems, boot screen intact, zero console errors.** Fullscreen graphs still render above the sticky header (no new stacking contexts were introduced).

---

## Cinematic boot screen

OmniSolve now opens with an animated intro instead of dropping you straight onto the form.

| Light | Dark |
|---|---|
| ![boot light](design/v5-boot-mid.png) | ![boot dark](design/v5-boot-dark.png) |

| “Power-on” completion | Mobile |
|---|---|
| ![boot complete](design/v5-boot-complete.png) | ![boot mobile](design/v5-boot-mobile.png) |

**What happens on startup**
- 🪐 **Orbiting logo** — the app icon inside three counter-rotating rings, with `π`, `√` and `∫` satellites and a breathing glow.
- ✍️ **An equation that solves itself** — `2x + 5 = 13` → `2x = 13 − 5` → `2x = 8` → `x = 4 ✓`, flipping in time with the progress bar.
- 📊 **Staged progress** — *Waking the solver → Loading 30 sample problems → Calibrating the graph engine → Loading 4 languages → Restoring your history → Ready*, with a live percentage.
- 💥 **Completion pulse** — the spinner ring locks, the logo pops, and a light ring expands outward before the screen blurs away and the app rises into place.
- 🌌 Drifting math glyphs over a masked grid, all tinted by your **accent colour** and **light/dark theme**.

**Built properly, not just pretty**
- 🎨 **No theme flash** — a tiny pre-paint script applies your saved theme, accent, motion and text-size settings *before* first paint, so the intro is never the wrong colour.
- ⏭ **Skippable** — click anywhere, press <kbd>Esc</kbd>/<kbd>Enter</kbd>/<kbd>Space</kbd>, or use the *Skip intro* button. A 9-second failsafe means the intro can never trap the app.
- ⚡ **Really waits for load** — the bar completes only once the document has actually finished loading, not on a fake timer.
- ♿ **Accessible** — `role="status"`, `aria-busy` while booting, a screen-reader "ready" announcement, and a short calm version under **reduce-motion** (~1 s, no animation).
- ⚙️ **Yours to control** — Settings → **Boot animation** on/off, plus **▶ Replay**; also in ⌘K as *Replay intro* and *Toggle boot animation*.
- 📦 **Only +14 KB** — the intro reuses the header's embedded logo instead of duplicating the image data.

Verified in a real headless browser: **20/20 boot tests, 30/30 sample problems, zero console errors.**

---

## v4 “perfection pass” (`omnisolve.html`)

The flagship is a **single, self-contained HTML file** (~353 KB) that runs fully offline in any browser — just double-click it. v4 closes the remaining gaps and adds the polish that makes it feel complete. Verified in a real headless browser: **30/30 sample problems, 31/31 new engine unit tests (plus the full v3 regression), zero console errors**.

| ⌘K command palette | Definite integral (shaded area) |
|---|---|
| ![cmdk](design/v4-cmdk.png) | ![defint](design/v4-defint.png) |

| Unified settings | Word problem → algebra |
|---|---|
| ![settings](design/v4-settings.png) | ![word](design/v4-word.png) |

### 🧮 Even more math (new in v4)
- 📝 **Word problems → equations** — “the sum of a number and 5 is 13”, “twice a number plus 3 is 11”, consecutive integers, and more, translated to algebra then solved.
- ⚖️ **Proportions** — `3/x = 6/8` via cross-multiplication.
- √ **Radical equations** — `sqrt(x+1) = 3`, with an extraneous-solution check.
- ∫ **Definite integrals** — `∫ from 0 to 2 of x² dx`, with the **area shaded** on the graph and the Fundamental Theorem of Calculus steps.
- 📐 **Tangent lines** — `tangent to x² at x=1` using the derivative, plotted with the curve.
- ⬜ **Completing the square** — vertex form `a(x−h)²+k` with the vertex marked.

### ✨ Perfection-pass polish (new in v4)
- ⌘K **Command palette** — fuzzy-search every sample and action (theme, accent, sound, history, print, share…) with full keyboard navigation.
- 🖱️ **Graph pan + fullscreen + wheel-zoom** on top of hover-inspect and zoom buttons.
- 🖼 **Save solution as an image** — a clean, branded PNG of the whole worked solution; plus 🖨 **Print** with a dedicated print stylesheet.
- ⚙️ **Unified settings** — sound, auto-scroll, **reduce-motion**, **text size**, and accent theme in one panel.
- ♿ **Accessibility** — ARIA live announcements of the answer, visible focus rings, keyboard control, and `prefers-reduced-motion` support.
- 🌗 **System-theme sync** and 💡 **“Did you mean?”** suggestions when a problem can’t be parsed.

---

## v3 single-file edition

v3 was a major leap in **both** math power and visual polish (**24/24 sample problems, 54/54 engine unit tests, zero console errors**).

| Hero | Interactive graph (light) |
|---|---|
| ![hero](design/v3-hero.png) | ![graph](design/v3-quadratic.png) |

| Trig solutions plotted | Statistics dot-plot | Dark + accent theme |
|---|---|---|
| ![trig](design/v3-trig.png) | ![stats](design/v3-stats.png) | ![dark](design/v3-dark.png) |

### 🧮 100× more math (new in v3)
On top of v2 (linear/quadratic equations, inequalities, polynomial calculus, 2×2 systems, percentages, GCD/LCM), v3 adds:
- 📐 **Trigonometric equations** — `sin(x)=0.5`, `cos(x)=0`, `tan(x)=1`, `2sin(x)=1` → exact radian answers + general solution (`+ 2π·n`), plotted with every intersection marked.
- 🎯 **Symbolic calculus** — full **product / quotient / chain rules**: `d/dx(x²·sin x)`, `d/dx(eˣ)`, `d/dx(ln x)`; integrals of **sin, cos, eˣ and 1/x**.
- ↕️ **Absolute-value equations** — `|2x−3|=5` splits into both cases.
- 🚀 **Exponential & logarithmic equations** — `2^x=8`, `3^(x+1)=27`, `log2(x)=3`, `ln(x)=0`.
- 🧩 **Expand & factor** — `(x+2)(x−3)`, `(x+3)²`, `factor x²+5x+6`.
- 🎯 **Function evaluation** — `f(x)=x²+2x, find f(3)`.
- √ **Radical simplification** — `√50 → 5√2`; **exact fractions** — `1/2 + 1/3 → 5/6`.
- 📊 **Statistics** — mean / median / mode / range / sum, with a **dot-plot** and mean line.
- 🔀 **3×3 systems** — Gaussian elimination with row-echelon steps.
- 📏 **Coordinate geometry** — slope, distance & midpoint between two points; **percent change** and "what percent".

### 🎨 100× better looking (new in v3)
- 🌌 **Animated aurora background** + subtle grid, **5 accent themes** (Aurora / Sunset / Forest / Royal / Crimson) via the 🎨 picker.
- 📈 **Truly interactive graphs** — **hover crosshair + live coordinate tooltip**, **zoom in/out/reset**, curves that **draw themselves in**, **gradient fills** and glowing points. Function-aware (trig, eˣ, ln, 1/x…), not just polynomials.
- 🔊 **Synthesised sound effects** (Web Audio, no files) — a soft pop per step and a chime on the answer; toggle in the header.
- ⭕ **Circular reveal progress ring**, a **bigger confetti celebration**, ripple micro-interactions, and a **circular theme transition** (View Transitions API).
- ✨ **Gorgeous hero** with floating math symbols, refined typography, layered shadows and glassy panels.
- 🎬 Keeps the **cinematic auto-scroll reveal** (scanning sweep → step-by-step → glowing answer), **Replay / Show all / Auto-scroll** controls, light/dark themes, history, copy buttons, 10-language translation, keyboard shortcuts and optional AI.

> Source for the single file lives in `standalone/v3/` (`engine.js` + `app.template.html`); v2 is kept in `standalone/v2/` as a fallback. The same v3 UI is served by the live demo.

---

## ✅ What you have right now

This is a **working starter project**, not just a plan:

| Piece | Status | Where |
|---|---|---|
| 🌐 **Live web demo** | **Running** — camera/upload → OCR → translate → step-by-step solve | `docs/` (static, also served by the backend) |
| 🖥️ **Backend API** | **Running** in demo mode (no API key needed) | `backend/` |
| 📱 **Mobile app (iOS + Android)** | Starter code, ready for `npx expo start` | `mobile/` |
| 🧮 **Step-by-step math engine** | Arithmetic, linear & quadratic equations, derivatives, integrals, 2×2 systems — **15 passing tests** | `backend/lib/solver.js` |
| 🔤 **OCR** | Tesseract, 5 languages (EN/ES/FR/DE/NO) + math-glyph cleanup | `backend/lib/ocr.js` |
| 🌍 **Translation** | Language detection + math phrasebook (demo); any language via AI | `backend/lib/translate.js` |
| 🤖 **AI adapter** | Optional GPT-4o vision: handwriting OCR + any-language translation + any-level math | `backend/lib/ai.js` |
| 🎨 **App icon** | Generated | `design/omnisolve-logo.png` |

> **Demo mode vs AI mode.** With zero configuration the app runs fully offline-style: Tesseract reads printed text, a built-in engine solves common math with real steps, and a phrasebook translates math instructions between EN/ES/FR/DE/NO. Add an `OPENAI_API_KEY` and the *same* endpoints switch to GPT-4o vision — which reads **handwriting**, translates **any** language, and solves **any** level of math.

---

## 🏗️ Architecture

```
 ┌────────────────┐        photo (base64)         ┌──────────────────────────┐
 │  Expo RN app   │ ────────────────────────────▶ │   Node/Express backend   │
 │  (iOS/Android) │        POST /api/analyze      │                          │
 └────────────────                               │  1. OCR   (Tesseract OR  │
 ┌────────────────┐                               │           GPT-4o vision) │
 │  Web demo      │ ────────────────────────────▶ │  2. Detect language      │
 │  (browser)     │        same-origin fetch      │  3. Translate            │
 └────────────────                               │  4. Solve step-by-step   │
                                                 │     (local engine OR AI) │
        API keys live ONLY here ◀────────────────┤  5. Return structured JSON│
                                                 └──────────────────────────┘
```

**Why a backend?** API keys must never ship inside a mobile binary (they can be extracted). The backend also lets you cache results, rate-limit, meter usage for billing, and swap AI providers without updating the app.

---

## 🧰 Recommended tech stack

| Layer | Choice | Why |
|---|---|---|
| **Mobile** | **React Native + Expo (TypeScript)** | One codebase for iOS & Android; `expo-camera` + `expo-image-picker` make capture trivial; EAS builds to the stores; TS types shared with the backend. *(Flutter is a fine alternative — pick it if your team already knows Dart.)* |
| **Backend** | **Node.js + Express** | Same language as the app (shared types), huge ecosystem, easy deploy to Render/Railway/Fly.io. |
| **OCR (free tier)** | **Tesseract.js** (server) / **Google ML Kit** (on-device) | Free, offline-capable, great for printed text. |
| **OCR (math/handwriting)** | **GPT-4o vision** or **Mathpix** | Tesseract can't reliably read handwritten equations or complex layout. A vision LLM or Mathpix (image→LaTeX) is the production answer. |
| **Math solving** | **Vision/chat LLM** (GPT-4o, Claude, Gemini) + optional **WolframAlpha** verification | LLMs produce natural-language steps for *any* level; WolframAlpha gives authoritative answers to check against. |
| **Translation** | **Same LLM call** (cheapest) or **DeepL / Google Cloud Translation** | Doing OCR+solve+translate in one multimodal call minimizes cost & latency. DeepL is best for pure-text quality. |
| **Database / auth** | **Supabase** (Postgres + Auth) | User accounts, solution history, usage metering. |
| **Payments** | **RevenueCat** | Cross-platform subscriptions (free tier + Pro). |
| **Hosting** | Render / Railway / Fly.io | Simple container deploys with HTTPS. |

### API options at a glance

| API | Best for | Notes |
|---|---|---|
| **OpenAI GPT-4o / GPT-4o-mini** | OCR + solve + translate in one call | Handles handwriting; structured JSON output; pay-per-token. |
| **Google Gemini (vision)** | Same, often cheaper | Strong multilingual + math; generous free tier. |
| **Mathpix** | Math image → LaTeX | Best-in-class equation OCR; paid per request; pair with an LLM for steps. |
| **WolframAlpha** | Answer verification | Authoritative computation; steps need the paid Full Results API. |
| **Google ML Kit** | On-device text OCR | Free, offline, fast; printed text only. |
| **DeepL** | Pure-text translation | Top quality; ~30 languages. |

**Recommendation:** start with **one vision LLM** (GPT-4o-mini or Gemini Flash) for the whole pipeline. Add ML Kit as a fast on-device pre-pass and Mathpix later only if equation-OCR accuracy demands it.

---

## 📁 Folder structure

```
OmniSolve/
├── README.md                  ← you are here
├── ROADMAP.md                 ← phased development plan
├── design/
│   └── omnisolve-logo.png     ← app icon
├── backend/                   ← Node/Express API (also serves the web demo)
│   ├── server.js              ← routes: /api/analyze /solve /translate /ocr /health
│   ├── lib/
│   │   ├── solver.js          ← step-by-step math engine (demo mode)
│   │   ├── translate.js       ← language detection + phrasebook
│   │   ├── ocr.js             ← Tesseract + math-glyph cleanup
│   │   └── ai.js              ← optional GPT-4o vision adapter
│   ├── test/solver.test.js    ← 15 tests (node --test)
│   ├── ocr-data/              ← traineddata for eng/spa/fra/deu/nor
│   ├── .env.example
│   └── package.json
├── docs/                      ← published app (GitHub Pages serves this folder)
│   ├── index.html · styles.css · app.js
│   └── samples/               ← 8 sample problem photos
└── mobile/                    ← Expo React Native app (TypeScript)
    ├── App.tsx
    ├── app.json               ← camera permissions, icon, splash
    ├── src/
    │   ├── config.ts          ← API_BASE_URL (set this!)
    │   ├── theme.ts · types.ts
    │   ├── api/client.ts      ← camera-to-API integration
    │   └── screens/
    │       ├── CameraScreen.tsx
    │       └── ResultScreen.tsx
    └── package.json
```

---

## 🚀 Quickstart

### 1. Backend + web demo (already running in this workspace)

```bash
cd backend
npm install
npm start                 # → http://localhost:3000  (web demo + API)
npm test                  # → 15 passing tests
```

Open the live preview to use the demo: capture/upload a photo (or click a sample), check the OCR text, pick a language, and hit **Solve step-by-step**.

To enable AI mode, copy `.env.example` → `.env` and set `OPENAI_API_KEY`, then restart. (The web demo also has a 🔑 **Connect AI** panel that stores a key in your browser only.)

### 2. Mobile app

```bash
cd mobile
npm install
# Edit src/config.ts → API_BASE_URL:
#   iOS simulator:        http://localhost:3000
#   Android emulator:     http://10.0.2.2:3000
#   Physical phone:       http://<your-computer-LAN-IP>:3000
npx expo start            # scan the QR with Expo Go, or press i / a
```

See `mobile/README.md` for device setup and store builds.

---

## 🔌 API reference

| Endpoint | Body | Returns |
|---|---|---|
| `GET /api/health` | — | `{ ok, mode: "demo"\|"ai", ocr, model }` |
| `POST /api/ocr` | `{ image }` (data URL) | `{ text, rawText, confidence, engine }` |
| `POST /api/solve` | `{ text, targetLanguage }` | `{ sourceLanguage, originalText, translatedText, solution }` |
| `POST /api/translate` | `{ text, targetLanguage }` | `{ sourceLanguage, translatedText, translationNote }` |
| `POST /api/analyze` | `{ image?, text?, targetLanguage }` | full pipeline result (used by the mobile app) |

`solution` shape:
```json
{
  "kind": "quadratic-equation",
  "problem": "x^2 - 5x + 6 = 0",
  "steps": [{ "title": "…", "detail": "…", "expression": "…" }],
  "finalAnswer": "x = 3  or  x = 2",
  "tip": "…"
}
```

---

## 🔒 Security & privacy notes

- **Never** put API keys in the mobile app. They live in `backend/.env` (or per-request from the user's own browser key).
- Add authentication + per-user rate limits before production (the starter has a simple IP rate limit).
- Photos may contain personal data — define a retention policy; delete images after processing by default.
- Validate/size-limit uploads (the starter caps JSON bodies at 15 MB).
- For COPPA/GDPR (education apps often have minors), add age gating and a privacy policy.

---

## 🗺️ Roadmap

See **[ROADMAP.md](ROADMAP.md)** for the full phased plan (validation → MVP → handwriting & offline → launch → scale), with tasks, exit criteria, risks, and a monetization sketch.

---

## 🧑‍🏫 Tutor mode
