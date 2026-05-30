# Isona's Dumpling Unboxing — Claude Code Project Guide

## Overview

A mobile-first PWA game where players collect rare squishy dumpling toys. Draw circles to open mystery pods, squeeze the toys, and build a collection of different rarities.

**Live:** [GitHub Pages deployment](https://github.com/your-username/isonas-dumpling-unboxing)

## Project Structure

- **index.html** — Single-file game (HTML + CSS + JS, no build step)
- **manifest.json** — PWA manifest for app installation
- **.nojekyll** — GitHub Pages config (disables Jekyll)
- **LICENSE** — MIT license
- **README.md** — User-facing documentation

## Tech Stack

- **Rendering:** HTML5 Canvas 2D
- **Input:** Pointer Events API (touch + mouse)
- **Audio:** Web Audio API (synthesized sounds, no audio files)
- **Storage:** localStorage (collection persistence)
- **PWA:** Web manifest + standalone display mode

## Code Structure (inside `index.html`)

```
CONFIG              — Game constants (rarities, pod params, detection thresholds)
STATE               — Single game state object (pods, collection, drawing, phase)
AUDIO               — Web Audio synthesis (pop, rarity chimes, squish sounds)
CANVAS UTILS        — Drawing functions (drawPod, drawSquishyToy, drawUI)
CIRCLE DETECTION    — Path validation (validateCircle, findTargetDumpling)
GAME LOGIC          — Core systems (spawnPod, openPod, keep/pass handlers)
INPUT HANDLING      — Pointer events (circle drawing, toy squishing)
RENDER LOOP         — requestAnimationFrame + tick
INIT                — DOMContentLoaded bootstrap
```

## Key Mechanics

### Circle Detection
- Player draws freehand circles around mystery pods
- Validation checks: closure distance, aspect ratio, path length
- Generous thresholds — prioritizes fun over precision

### Rarity System
7 tiers with weighted spawn rates:
- **Common** (40%) → **Mythic** (1%)
- Each rarity has a unique color, sleepy face details, and special accents
- Legendary/Mythic get crown; Mythic gets sparkles; OG gets heart

### Squeeze Mechanic
- After reveal, player can press-hold the toy to squish it (scale transform)
- Spring animation returns it to normal when released
- Soft sine blip sound on press

### Collection
- Keep button adds to collection (persisted in localStorage as JSON)
- Pass button discards and respawns a new pod
- Collection modal shows grid of kept toys with rarity colors
- Live rarity sidebar updates count badges

## Development Workflow

### Run Locally
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### Test on Mobile
- Use Chrome DevTools device emulation (F12 → mobile view)
- Or: Share via local IP for real device testing

### Build for Production
No build step needed — just push to GitHub. Pages deployment is automatic.

## Configuration

All tunable values are in the `CONFIG` object at the top of the script:

- `POD_RADIUS` — Mystery pod size (px)
- `MAX_PODS` — Max pods visible at once
- `POD_SPAWN_RATE` — Pods spawned per second
- `SQUEEZE_MAX` — Max squish deformation (0–1)
- `RARITIES` — Rarity tier definitions (name, color, accent, weight)
- `CIRCLE_*` — Circle detection thresholds (adjust if detection feels off)
- `PARTICLE_COUNT` — Burst particles on open
- `PARTICLE_LIFETIME` — How long particles fade (ms)

## Customization

### Change a Rarity's Color
```js
{ name: 'Epic', color: '#D0A8F8', accent: '#A66FE8', weight: 10 }
//                      change this color
```

### Adjust Circle Detection Sensitivity
```js
CIRCLE_CLOSE_THRESHOLD: 60,              // How close endpoints must be
CIRCLE_MIN_POINTS: 20,                   // Minimum path points
CIRCLE_ASPECT_RATIO_TOLERANCE: 0.5,      // How "square" shape must be (0-1)
```

### Change Game Balance
- Increase `MAX_PODS` for more challenge
- Decrease rarity weights to make rare tiers more common
- Adjust `POD_SPAWN_RATE` for faster/slower pod respawning

## Testing Checklist

- [ ] Start screen loads, Play button works
- [ ] Mystery pods appear and float gently
- [ ] Circle drawing renders in real-time
- [ ] Opening a pod shows reveal overlay with toy
- [ ] Toy squishes on press, springs back on release
- [ ] Keep/Pass buttons work, update count + sidebar
- [ ] Collection modal displays all kept toys with correct colors
- [ ] Collection persists after page reload
- [ ] Works on mobile (touch input, responsive layout)
- [ ] No console errors

## Deployment (GitHub Pages)

1. Create GitHub repo: `isonas-dumpling-unboxing`
2. Push this folder to `main` branch
3. Go to repo Settings → Pages → Source: `main` / `/ (root)`
4. Live at: `https://github.com/your-username/isonas-dumpling-unboxing/`

## Future Ideas

- Seasonal rarities (Halloween, holiday themes)
- Export/share collection as image
- Dumpling trading between players (multiplayer via localStorage + sync)
- Special events (double rarity week)
- Achievement badges (collect all 7 rarities, etc.)
- Sound settings toggle
- Dark mode

## Known Limitations

- **Canvas rendering:** High-DPI scaling not optimized (may appear slightly blurry on Retina)
- **Storage:** Collection limited to browser localStorage (no cloud sync)
- **Audio:** No fallback if Web Audio unavailable (graceful fail, game still playable)
- **Offline:** PWA structure prepared, but service worker not implemented

## Questions or Issues?

See the [README](README.md) for user documentation.
