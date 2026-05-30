# 🥟 Isona's Dumpling Unboxing

A mobile-first Progressive Web App game where you collect rare squishy dumpling toys. Draw circles to open mystery pods, squeeze the toys with your finger, and build a collection of increasingly rare finds.

**[Play Now](#getting-started) • [Features](#-features) • [How to Play](#-how-to-play) • [Developers](#-developers)**

---

## 🎮 Features

- ✨ **Mystery Pods** — Floating mystery pods appear on screen; draw circles to open them
- 🎨 **7 Rarity Tiers** — Common, Uncommon, Rare, Epic, Legendary, OG, and ultra-rare Mythic
- 🪀 **Squeeze Mechanic** — Press and hold the revealed toy to squish it; it springs back when you release
- 💕 **Keep or Pass** — Choose which toys to keep in your collection
- 📚 **Persistent Collection** — Your collection is saved automatically and survives browser refreshes
- 📱 **Mobile-First** — Optimized for touch input; works great on phones and tablets
- 🔊 **Tiered Sounds** — Each rarity has its own special reveal sound
- 🎵 **No Timer** — Chill collection gameplay, no rush
- ⚡ **No Dependencies** — Pure HTML, CSS, and JavaScript; plays offline once loaded

---

## 🎯 How to Play

### 1. **Open a Pod**
   - Mystery pods float gently on your screen
   - **Draw a circle** around a pod using your finger (on mobile) or mouse (on desktop)
   - The circle doesn't need to be perfect — be quick and rough!

### 2. **Reveal & Squeeze**
   - The pod opens to reveal a squishy dumpling toy
   - The rarity (Common, Epic, Mythic, etc.) flashes at the top
   - **Press and hold the toy** to squish it
   - **Release** and it springs back

### 3. **Decide: Keep or Pass**
   - Tap **💕 Keep** to add the toy to your collection
   - Tap **👋 Pass** to skip it (a new pod spawns)

### 4. **Collect Them All**
   - Open the **📚 Collection** button to see all your kept toys
   - Watch your rarity counts grow in the sidebar

---

## 🌈 Rarity Tiers

Each rarity has a unique color, appearance, and spawn chance:

| Rarity | Color | Spawn Chance | Special Detail |
|--------|-------|--------------|---|
| 🩶 **Common** | Soft Gray | 40% | — |
| 💚 **Uncommon** | Mint Green | 25% | — |
| 💙 **Rare** | Sky Blue | 15% | — |
| 💜 **Epic** | Lavender | 10% | — |
| ⭐ **Legendary** | Gold | 6% | Crown on head |
| 🌸 **OG** | Coral Pink | 3% | Heart on forehead |
| 💖 **Mythic** | Hot Pink | 1% | Sparkles around body |

---

## 📱 Getting Started

### Play in Browser
1. Open [index.html](index.html) in any modern browser
2. Click **Play**
3. Draw circles around mystery pods to open them

### Install as App (iOS/Android)
1. Open the game in your mobile browser
2. Tap the share button (iOS) or menu (Android)
3. Select "Add to Home Screen" or "Install App"
4. Tap the new app icon to launch in fullscreen

### No Installation Needed
- Works on desktop, tablet, and mobile
- No app store installation required
- Plays offline once the page is loaded
- Collection saves automatically to your device

---

## 🛠️ For Developers

### Project Structure
```
index.html           — Complete game (HTML + CSS + JS)
manifest.json        — PWA configuration
LICENSE              — MIT License
CLAUDE.md            — Technical documentation
CHANGELOG.md         — Version history
```

### No Build Step
This game is a single HTML file. Just open it in a browser or push to GitHub Pages.

### Customization
Edit the `CONFIG` object in `index.html` to tune:
- Pod spawn rate and max count
- Rarity weights and colors
- Circle detection sensitivity
- Squeeze deformation amount
- Particle burst intensity

See [CLAUDE.md](CLAUDE.md) for detailed technical docs.

### Testing Locally
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

---

## 🌐 Deployment

### GitHub Pages
This repo is ready for deployment:

1. Push to GitHub
2. Settings → Pages → Source: `main / (root)`
3. Live at `https://your-username.github.io/isonas-dumpling-unboxing/`

### Other Hosting
- Netlify: Drop `index.html` into the web directory
- Vercel: Connect your repo and deploy
- Any static host: Just serve `index.html`

---

## 🎮 Controls

| Device | Action | Input |
|--------|--------|-------|
| **Touch** | Draw circle | Finger drag |
| **Touch** | Squish toy | Long press |
| **Mouse** | Draw circle | Click + drag |
| **Mouse** | Squish toy | Click + hold |

---

## ✨ What's Inside

- **Canvas 2D Rendering** — Dumplings, toys, and particles drawn at 60fps
- **Pointer Events** — Works with both touch and mouse
- **Web Audio API** — Synthesized sound effects (no audio files)
- **localStorage** — Persistent collection across sessions
- **Responsive Design** — Adapts to any screen size
- **PWA Ready** — Installable as an app with offline support

---

## 🎨 Circle Detection

The circle detection is **generous by design** — it prioritizes fun over precision:

- ✅ Rough, sloppy circles work
- ✅ Doesn't need to be perfectly round
- ✅ Can be any size
- ❌ Path must close (start near end point)
- ❌ Must be at least circle-shaped (not a straight line)

**Tip:** Draw quick, rough circles. The detection is very forgiving!

---

## 📖 Browser Support

- **Chrome/Chromium** — ✅ Full support
- **Firefox** — ✅ Full support
- **Safari** (iOS/macOS) — ✅ Full support
- **Edge** — ✅ Full support
- **IE 11** — ❌ Not supported (use a modern browser)

---

## 🚀 Future Ideas

- Seasonal rarities (Halloween, winter themes)
- Export collection as image
- Dumpling trading between players
- Special events (2× rarity rates, etc.)
- Achievement badges
- Sound settings toggle
- Dark mode

---

## 📜 License

MIT © 2026 Isona

You're free to:
- ✅ Play the game
- ✅ Modify and remix it
- ✅ Use it as a base for your own projects
- ✅ Share it with friends

See [LICENSE](LICENSE) for details.

---

## 🤝 Credits

Built with 💜 using:
- HTML5 Canvas
- Web Audio API
- Pointer Events
- localStorage

No external dependencies. Pure web standards.

---

**Happy collecting! 🥟✨**
