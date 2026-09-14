# Mobile Controls & Touch HUD — ASTRA: ONE SHOTTED

A comprehensive guide to mobile gameplay, touch button customization, gyroscope aiming, and the mandatory landscape display protocol.

---

## 📱 Mobile-First Touch Architecture

ASTRA features an ergonomic touch HUD engineered specifically for mobile FPS gameplay on iOS and Android devices:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [SCORE: 002400]  [GYRO ON]                                [MINIMAP: 24m]    │
│                                                                             │
│                                                                             │
│                                   +                                         │
│                              (CROSSHAIR)                                    │
│                                                                             │
│                                                              [ADS]   [FIRE] │
│      (JOYSTICK)                                                             │
│    [MOVE / SPRINT]                                       [RELOAD]  [JUMP]   │
│                                                         [GRENADE] [CROUCH]  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1. Left Thumb Controls
- **Dynamic Floating Virtual Joystick**: Touch anywhere in the left third of the screen to spawn the movement stick.
- **Sprint-Lock Gate**: Pushing the stick upward beyond 80% locks your operator into continuous tactical sprint without having to hold your thumb down.

### 2. Right Thumb Combat Cluster (Icon-Only Buttons)
All combat action buttons use clean vector SVG icons with zero text labels to keep gameplay vision unhindered:
- **FIRE**: Sleek high-velocity bullet cartridge with speedlines.
- **ADS**: Precision optical crosshair reticle.
- **JUMP**: Leaping double-chevron indicating vertical boost.
- **CROUCH / SLIDE**: Low-profile silhouette for sliding and crouching.
- **RELOAD**: Circular dual recycling arrows showing ammo refresh.
- **GRENADE**: Pineapple fragmentation grenade with live inventory count badge.

---

## 🛠️ Drag-and-Drop HUD Customizer

Customize every button on screen to match your natural hand size and grip style (Thumb Player, 3-Finger Claw, or 4-Finger Pro):

1. Tap **CUSTOMIZE HUD** in the 3D Lobby or settings menu.
2. Touch and drag any button to your preferred screen coordinate.
3. Use the **Scale Slider** ($0.6\times$ to $1.8\times$) to enlarge or shrink individual buttons.
4. Tap **SAVE LAYOUT** to persist your layout directly to your device's `localStorage`.
5. Tap **RESET DEFAULTS** anytime to restore the factory tournament layout.

---

## 🎯 Gyroscope Precision Aiming

Harness your mobile device's internal motion sensors for micro-adjustments:
- **DeviceOrientation API**: Reads pitch and yaw changes with zero input lag.
- **Independent Sensitivities**: Configure separate sensitivity sliders for general Hip-Fire and zoomed-in ADS aiming.
- **Invert Y-Axis Option**: Toggle natural or inverted vertical tilt controls.
- **HUD Gyro Indicator**: Real-time status pill at the top-left of the HUD showing `GYRO ON` or `GYRO OFF`.

---

## 🔄 Mandatory Landscape & Fullscreen Protocol

For optimal field of view and tactical comfort, ASTRA incorporates an automatic orientation watcher:

1. **Portrait Detection**: If a player opens the game while holding their phone vertically, an animated blueprint overlay appears instructing:
   ```
   ROTATE YOUR DEVICE 🔄
   ASTRA SPECIAL OPERATIONS // PROTOCOL MANDATORY
   PLEASE ROTATE TO LANDSCAPE ORIENTATION & LOCK FULLSCREEN
   ```
2. **One-Tap Fullscreen Lock**: Tapping `⛶ ENTER FULLSCREEN & LOCK` executes `document.documentElement.requestFullscreen()` and locks the screen into landscape mode via `screen.orientation.lock('landscape')`.
3. **In-Game Toggle**: A persistent `⛶ FULLSCREEN` button is readily accessible in the top-right header of the lobby and menus.
