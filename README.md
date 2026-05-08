# Arcade — Unblocked Games (Pizza Edition Style)

Modeled after pizzaedition.win — every game opens in a fullscreen iframe modal window, just like Pizza Edition does it.

## How it works

- Click any game card → fullscreen iframe popup opens
- **Fullscreen button** → goes true browser fullscreen inside the modal
- **New Tab button** → opens the game directly in a new tab
- **Escape key or X** → closes the modal
- External games load from `ubg77.github.io` (same host Pizza Edition uses) and direct `.io` game sites
- Local games (Snake, Tetris, etc.) load from the `games/` folder — always work offline

## File Structure

```
arcade2/
├── index.html          ← Full site (single file, no dependencies)
├── README.md
└── games/              ← Self-hosted local games (always work)
    ├── snake/index.html
    ├── tetris/index.html
    ├── breakout/index.html
    ├── flappy/index.html
    ├── asteroids/index.html
    ├── minesweeper/index.html
    ├── pong/index.html
    ├── 2048/index.html
    └── dino/index.html
```

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/USERNAME/REPONAME.git
git push -u origin main
```

Then go to **Settings → Pages → Deploy from branch → main → / (root)** → Save.

Your site will be live at `https://USERNAME.github.io/REPONAME/`

## Ad Slots

All 4 ad containers are in `index.html` with clear comments:

| Element ID | Size | Position |
|-----------|------|----------|
| `#ad-top-inner` | 728×90 | Below header |
| `#ad-sidebar-rect` | 300×250 | Sidebar top |
| `#ad-sidebar-tall` | 300×600 | Sidebar bottom |
| `.ad-infeed-inner` | 728×90 | Between game cards |
| `#ad-footer-inner` | 728×90 | Above footer |

To activate, replace the `<!-- INSERT ADSENSE ... HERE -->` comment with your AdSense `<ins>` tag. Also add your AdSense script to the `<head>`:

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXX" crossorigin="anonymous"></script>
```

## Games (60+ total)

**External iframe games (Pizza Edition style):**
Slope, Subway Surfers, Retro Bowl, Drift Hunters, 1v1.LOL, Geometry Dash, Cookie Clicker, Tunnel Rush, Drive Mad, Snow Rider 3D, Run 3, Vex 7, Only Up, Stickman Hook, Getting Over It, Dreadhead Parkour, Cluster Rush, OvO, Electron Dash, Temple Run 2, G Switch 3, Bad Ice Cream, Krunker.io, Bullet Force, Combat Reloaded, Funny Shooter 2, Masked Forces, Rooftop Snipers, Getaway Shootout, Agar.io, Slither.io, Paper.io 2, Diep.io, Zombs Royale, Hole.io, Skribbl.io, Moto X3M (1/2/Winter), Madalin Stunt Cars (2/3), Highway Traffic, Poly Track, Grand Prix Hero, Basketball Stars, Penalty Shooters 2, Football Legends, Soccer Random, Basketball Random, Volleyball Random, Fireboy & Watergirl, House of Hazards, Gladihoppers, Stickman Climb 2, FNAF, Tiny Fishing, Stack Ball, Parking Fury, Blumgi Ball, Red Ball 4, Suika Game, The Impossible Quiz, Bloxorz, Cut the Rope, Water Color Sort, BitLife, Clicker Heroes, Idle Ants

**Self-hosted local games (always work):**
Snake, Tetris, Breakout, Flappy Bird, Asteroids, Minesweeper, Pong, 2048, Dino Run
