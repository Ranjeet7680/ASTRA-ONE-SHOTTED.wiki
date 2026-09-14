# ASTRA: ONE SHOTTED — Official Wiki

> **Architectural Blueprint FPS // Tactical Combat System // Powered by Three.js WebGL**

Welcome to the central intelligence hub and official documentation for **ASTRA: ONE SHOTTED**. Here you will find comprehensive guides on gameplay mechanics, weapon ballistics, omni-movement techniques, touch HUD customization, multi-language tactical voice chat, and developer architecture.

---

## 📑 Wiki Directory

| Section | Description |
| :--- | :--- |
| 🎮 [Game Modes & Arenas](Game-Modes-&-Arenas) | Complete guide to TDM 4v4/8v8/12v12, Wave Survival, and all 6 tactical arenas |
| 🏃 [Movement & Tactical Combat](Movement-&-Tactics) | Omni-directional movement, slide canceling, 10s auto-heal, and killstreaks |
| 🔫 [Weapons & Gunsmith](Weapons-&-Gunsmith) | Ballistics, damage tables, recoil profiles, scopes, and blueprint camos |
| 📱 [Mobile Controls & Touch HUD](Mobile-Controls-&-HUD) | Landscape touch layout, icon-only buttons, HUD customizer, and gyroscope |
| 🇮🇳 [Multi-Language Voice & Soundtrack](Indian-Multi-Language-Voice-&-Soundtrack) | Tactical voice lines in Hindi, Bhojpuri, Tamil, Bengali, and the 5 BGM tracks |
| 🛠️ [Getting Started & Architecture](Getting-Started-&-Architecture) | Installation, local development, WebGL rendering pipeline, and deployment |

---

## 🌟 Core Highlights

### 🎨 Hand-Drawn Blueprint Sketchbook Aesthetic
ASTRA features a signature visual identity styled after architectural blueprints and drafting notebooks:
- **Warm Parchment / Engineering Grid**: Off-white drafting paper with coordinate lines and millimeter subgrids.
- **Deep Navy Ink Contours**: Procedural outlines rendering all characters, weapons, and environment structures.
- **Crimson Red Warning Ink**: Used for damage indicators, target reticles, kill alerts, and critical headshots.

### 🏃 Call of Duty Inspired Omni-Movement
Fluid movement mechanics modeled after modern tactical shooters:
- **Sprint Slide & Slide Canceling**: Tap crouch while sprinting to execute a fast tactical slide, then cancel directly into weapon fire or jump.
- **Dynamic Aim-Down-Sights (ADS)**: Weapon aligns with camera optics, reducing spread to near-zero with realistic sway inertia and breathing bob.
- **10-Second Auto-Fill Health Recovery**: Downed health triggers ink vignetting; staying out of fire for the cooldown restores full combat vitality.

### 📱 Mobile-First Landscape Staging & Touch Customizer
Engineered from the ground up for phone and tablet browsers:
- **Zero Clutter Icon-Only Buttons**: Action buttons utilize high-definition blueprint SVGs for `FIRE`, `ADS`, `JUMP`, `CROUCH`, `RELOAD`, and `GRENADE`.
- **Drag-and-Drop HUD Customizer**: Scale and reposition any touch button to match your 2-finger, 3-finger, or 4-finger claw grip.
- **Gyroscope Aiming**: Fine-tune crosshairs using device orientation tilt with separate hip-fire and ADS sensitivities.
- **Mandatory Landscape & Fullscreen Request**: Built-in portrait detection prompting optimal widescreen orientation.

### 🇮🇳 Indian Language Voice Chat & Tactical Radio
Communicate with teammates and AI squadmates across India's regional languages:
- Voice lines supported in **Hindi (हिन्दी)**, **Bhojpuri (भोजपुरी)**, **Tamil (தமிழ்)**, **Bengali (বাংলা)**, **Punjabi (ਪੰਜਾਬੀ)**, **Telugu (తెలుగు)**, and **English**.
- Procedural Web Speech synthesis combined with authentic military radio squelch effects.

### 🎶 Authentic Warzone Soundtrack
Integrated background music player loaded with 5 high-energy tracks:
1. *ASTRA (Main Theme)* — एस्ट्रा (थीम)
2. *Antim Mauka (Last Chance)* — अंतिम मौका
3. *Ek Hi Waar (One Strike)* — एक ही वार
4. *Aakhri Nishana (Final Target)* — आखिरी निशाना
5. *Aakhri Nishana (Tactical Mix)* — आखिरी निशाना (रीमिक्स)

---

## ⚡ Quick Start

```bash
# Clone the repository
git clone https://github.com/Ranjeet7680/ASTRA-ONE-SHOTTED.git
cd ASTRA-ONE-SHOTTED

# Install dependencies
npm install

# Launch Vite development server
npm run dev
```

Open `http://localhost:5173` in any modern desktop or mobile browser.
