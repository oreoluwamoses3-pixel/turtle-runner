# 🐢 Turtle Runner

A polished, lightweight, single-file **pixel-art endless runner** — built to finish the game Claude was sketching out for you. Tap to jump, hold to slide, collect coins, unlock skins, and hunt down the secrets. No build step, no libraries, no asset files: every sprite is drawn on canvas and every sound is generated with the Web Audio API.

Plays on desktop (Space / ↑ / ↓) and mobile (tap top of screen to jump, hold bottom to slide). Works offline once loaded. ~60fps on a cheap phone.

---

## ▶ Play

Just open **`index.html`** in any modern browser. That's it.

- Host it free on Vercel / Netlify / GitHub Pages (it's a static file — nothing to build).
- Install it to your phone home screen: open it in the mobile browser, "Add to Home Screen". With `manifest.json` + the icons it's a proper installable PWA.
- **Offline:** `sw.js` (service worker) caches the whole game on first visit — after that it launches and plays with no internet, airplane mode included. If you push an update, bump the `VERSION` string at the top of `sw.js` so players' browsers re-cache the new build.

---

## 🎮 How to play

| Action | Desktop | Mobile |
|---|---|---|
| Jump (hold = higher) | `Space` / `↑` / `W` | Tap **upper** half of screen |
| Slide under obstacles | hold `↓` / `S` | hold on **lower** half of screen |
| Pause | `P` / `Esc` | ⏸ button |
| Mute | `M` | 🔊 button |

Dodge rocks & crates (jump), and birds (slide). Grab coins, snag power-ups, and push your distance. Speed ramps up and the world shifts through **Beach → Forest → Night City** biomes.

---

## ✨ Features

**Core loop** — pixel turtle, hold-to-jump, shell slide, hand-made obstacle patterns (every gap is passable), coin arcs & lines, score/coins/best HUD, instant restart.

**Game feel** — squash & stretch, dust on landing, coin bursts with rising pitch combos, screen shake + brief slow-mo on hit, "CLOSE!" near-miss bonuses, new-best celebration.

**Progression** — a shell shop with **7 skins** drawn entirely in code:
- Classic (free) · R.O.B Hoodie · Golden Shell · Cool Shades · Ruby Shell · Neon City · **Galaxy** (secret)
- Prices tuned so your first unlock lands within 2–3 runs.
- 3 power-ups: 🛡 Shield (absorbs a hit) · ⚡ Speed boost (invincible dash) · 🧲 Coin magnet — each with a visible timer.

**World & difficulty** — 3 biomes with parallax backgrounds, palettes & obstacle looks, smooth fades between them, and a fair difficulty curve (early runs forgiving, harder patterns unlock as speed rises).

**Goals** — 3 daily missions (reset by local date, coin rewards), 15 achievements with unlock popups, a full stats screen, and a **daily challenge** with a seeded track (same for everyone that day) and its own best score.

**Polish** — first-run interactive tutorial hint, pause + auto-pause on tab blur, share-score button (copies "I ran Xm in Turtle Runner 🐢"), reduced-motion respect, object pooling for particles, localStorage save wrapped in try/catch.

**🔊 Web Audio** — all sound effects synthesized at runtime (jump, slide, coin, power-up, hit, near-miss, unlock jingles). No audio files. Mute is remembered.

---

## 🥚 Easter eggs & fun facts

The game ships with **28 real turtle fun facts** that pop up at score milestones, biome changes, and randomly on game over — each one you discover counts toward the *Curious / Scholar / Completionist* achievements.

Hidden secrets to find:

1. **Konami code** (`↑↑↓↓←→←→ B A`) → unlocks the **Galaxy** skin + a secret fact. 🌌
2. **Click the "R.O.B" credit 5 times** → unlocks the **R.O.B Hoodie** skin for free. 👕
3. **Score exactly 1337** → "leet" salute from the turtles.
4. **Idle 20 seconds on the start screen** → a turtle blinks and a secret fact appears.
5. Find every fun fact → *Completionist* achievement. 🏆

---

## 🛠 Tech & structure

One file: **`index.html`** (HTML + CSS + JS, ~1,800 lines, heavily commented). Internally organized into clear sections:

```
CONFIG · STORAGE · AUDIO · INPUT · UTILS · SKINS
PLAYER · OBSTACLES · COINS · POWERUPS · EFFECTS · BIOMES
FACTS · EASTER EGGS · MISSIONS · ACHIEVEMENTS · STATS · DAILY
UI · GAME LOOP · INIT
```

- `requestAnimationFrame` + delta-time game loop → same speed on every device.
- Crisp pixels (`image-smoothing: off`), canvas scaled to fit the screen with **no page scroll**.
- All tunables (gravity, speeds, prices, biome thresholds) live at the top in `CFG`.
- Touch targets ≥ 44px. Restart takes one tap, under a second.
- No ads, no popups, no tracking, no fake urgency.

**PWA:** `manifest.json` (name, theme color, portrait fullscreen, PNG icons incl. a maskable one) + `sw.js` (service worker). Caching is network-first for the HTML so new deploys land on the next online visit, cache-first for everything else; navigation falls back to the cached game offline. Registration lives in `index.html` and is skipped on `file://`, where service workers can't run.

---

## 🚀 Deploy (Vercel, free)

1. Push `index.html`, `manifest.json`, `sw.js` and the `icons/` folder to a GitHub repo.
2. Vercel → Add New → Project → import the repo → Framework preset: **Other** → leave build command empty → Deploy.
3. Every push to `main` updates the live game. Each branch gets a preview link for phone testing.

---

## 📁 Files

- `index.html` — the entire game.
- `manifest.json` — PWA manifest (portrait fullscreen, PNG icons, maskable).
- `sw.js` — service worker: caches the game for offline play.
- `icons/` — 512/192 PWA icons + 180 apple-touch icon.
- `README.md` — this file.

---

**Made by R.O.B** · 🐢 · *Pixel endless runner, finished.*
