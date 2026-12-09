A single-file pixel-art coastal runner — the evolution of Turtle Runner. No build step, no libraries, no external assets: every sprite is drawn on canvas from pixel maps and every sound is synthesized with the Web Audio API.

Deploy it like the old game: drop index.html, manifest.json, sw.js and icons/ into the repo root (Vercel / Netlify / GitHub Pages all work — it is a static site).

What changed from Turtle Runner
New player character — R.O.B: bald, bearded, round shades, black hoodie with drawstrings, front pocket and R.O.B chest lettering, fingerless gloves, olive cargo pants, chunky sneakers, and a sea-turtle shell worn as a backpack with a curling tail. Neon green/cyan rim light. Drawn as 40x56 pixel-map layers composited into run (4-frame), jump up/fall, slide, hurt, swim (2-frame), glide (2-frame) and the signature pointing pose. Squash-and-stretch on landing, shield ring kept.
Three acts instead of palette-swap biomes — Shoreline (run/jump/slide/dive; rocks, driftwood, crabs, tide-pool gaps, seagulls), Open Ocean (hold to rise, release to sink; nets, jellyfish, plastic, mines, air bubbles + air meter), The Storm (heavier flight; lightning with warning flash, storm birds, debris, updraft zones). Each act has its own background, parallax layers, ambience and spawn tables.
Stage structure — 1,200m / 1,500m / 1,800m levels, each ending in a boss moment (outrun the wave / slip the giant net / thread the tempest gate). Clearing a stage unlocks the next. Stage select shows stars (finish / coin goal / no hits) and best distance, saved to localStorage.
Endless Drift cycles all three acts forever; Daily Run is a seeded Shoreline (same course for everyone that day) with its own best score; login streak banks bonus coins.
Missions — the original three plus two per act (gull slides, stage clears, bubble runs, updraft rides).
Full visual overhaul — dusk/teal/storm palettes, pixel obstacles, parallax silhouettes, god rays, fog, rain and lightning flashes, minimal monospace HUD, and every emoji replaced with SVG line icons or plain text.
Same save key as before, so old coins, XP, ranks, lab tiers and owned skins carry over; old skin ids are now outfit/shell variants of R.O.B (same themes: cyber visor, 24k shell, mecha, street cap).
Controls
Desktop: Space / Up / W — jump or rise (hold in water/storm). Down / S — slide, dive, or sink faster. P / Esc — pause. M — mute.
Mobile: hold the top of the screen to jump/rise, hold the bottom to slide/sink.
Hidden dev terminal: type robdev on the menu, or 5 quick taps on the title.
