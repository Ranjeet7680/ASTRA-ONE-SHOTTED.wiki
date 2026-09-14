# Getting Started & Architecture — ASTRA: ONE SHOTTED

A technical deep-dive into the development setup, browser requirements, rendering pipeline, and software architecture of **ASTRA: ONE SHOTTED**.

---

## 🛠️ System Requirements

- **Supported Browsers**: Google Chrome (v90+), Mozilla Firefox (v90+), Safari (v15+), Microsoft Edge (v90+).
- **Mobile Support**: iOS Safari (iOS 15+) & Android Chrome with WebGL 2.0 and Touch Events.
- **Hardware Acceleration**: GPU acceleration recommended for 60 FPS rendering.
- **Orientation**: Optimized for landscape display ($16:9$, $19.5:9$, and $20:9$ smartphone ratios).

---

## 💻 Local Development Setup

### 1. Clone & Install
```bash
git clone https://github.com/Ranjeet7680/ASTRA-ONE-SHOTTED.git
cd ASTRA-ONE-SHOTTED
npm install
```

### 2. Run Vite Dev Server
```bash
npm run dev
```
By default, the development server will bind to `http://localhost:5173`. To test on mobile phones over your local Wi-Fi network:
```bash
npm run dev -- --host 0.0.0.0
```

### 3. Production Build
Compile and bundle all assets into the production-ready `dist/` directory:
```bash
npm run build
```
Preview the production build locally:
```bash
npm run preview
```

---

## 🏗️ Architecture & Engine Design

ASTRA is built using modular ES6 architecture designed for high performance and clean separation of concerns:

```
src/
├── main.js             # Engine initialization, clock loop & system wiring
├── gameState.js        # State machine (SPLASH -> LOADING -> AUTH -> LOBBY -> MATCH -> GAME_OVER)
├── lobby.js            # 3D tactical staging room, dais, 4-player squad, emotes, camera presets
├── player.js           # Physics character controller, omni-movement, slide, auto-heal
├── combat.js           # Raycasting ballistics, pellet spread, headshot collision, damage
├── weapons.js          # Procedural weapon 3D models, recoil trauma, ammo, ADS sway
├── customization.js    # Gunsmith attachments, skins, operator cosmetics, mini-previews
├── bots.js             # Tactical bot AI (state machine, pathing, difficulty scaling)
├── tdm.js              # Team Deathmatch match coordinator, respawns, score tracking
├── waves.js            # Wave survival mode coordinator, scaling difficulty
├── killstreaks.js      # UAV, Care Package, Sentry Gun, Chopper Gunner logic & HUD
├── hud.js              # Tactical HUD overlay, kill feed, hitmarkers, eliminated banner
├── mobileControls.js   # Touch joystick, icon-only buttons, HUD customizer, orientation
├── bgmManager.js       # Audio playback, soundtrack playlist, volume fade curves
├── voiceChat.js        # Multi-language speech synthesis (Hindi, Tamil, Bengali, English)
├── level.js            # Procedural blueprint map generation, colliders, prop placement
└── materials.js        # Procedural blueprint shaders, ink line outlines, crosshatch fills
```

### Key Technical Pillars:
1. **Procedural Inking & Outlines**: Built with Three.js `EdgesGeometry` and custom `LineSegments` rendered with inverted depth bias to produce sharp blueprint contour outlines.
2. **Deterministic Hit Registration**: Combines precise bounding box hierarchy for level geometry with high-speed sphere-ray collision for operator hitboxes.
3. **Decoupled Audio Synthesizer**: Web Audio API oscillator nodes produce low-latency gunshots, shell clatter, and impact pings without external sound asset dependencies.
4. **Touch & Gyroscope Fusion**: Zero-lag dual-touch processing with direct device orientation Euler angles for gyro crosshair stabilization.
