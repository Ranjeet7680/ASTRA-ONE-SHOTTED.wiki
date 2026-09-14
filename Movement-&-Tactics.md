# Movement & Tactical Combat — ASTRA: ONE SHOTTED

Master the advanced Call of Duty-style omni-movement engine, slide cancel mechanics, 10-second auto-fill health system, and killstreak rewards.

---

## 🏃 Omni-Directional Movement

ASTRA implements a comprehensive physics-based character controller with high-precision velocity damping, ground friction, and airborne momentum preservation.

### 1. Tactical Sprint & Sprint Sliding
- **Tactical Sprint**: Double-tap <kbd>Shift</kbd> (or push the touch joystick into the upper sprint-lock gate) to enter high-speed tactical sprint.
- **Sprint Slide**: Press <kbd>C</kbd> while sprinting. Your operator drops low, sliding across the floor with reduced hitbox profile while maintaining forward momentum.
- **Slide Canceling**: During a slide, pressing <kbd>Space</kbd> (Jump) or releasing crouch immediately cancels the slide animation, resetting sprint acceleration and snapping your weapon into instant hip-fire or ADS readiness.

### 2. Aim Down Sights (ADS)
- Holding <kbd>Right Click</kbd> (or toggling the touch optic button) transitions the camera into weapon sights:
  - Decreases weapon spread by up to 90%.
  - Zooms the camera field-of-view for optical clarity.
  - Dampens camera rotation for precision crosshair adjustments.
  - Applies subtle breathing sway and aim inertia.

### 3. Bunny Hopping
- Chaining jumps right as your boots contact the ground conserves horizontal inertia, allowing skilled operators to traverse open sightlines with erratic, evasive trajectory.

---

## 💉 10-Second Auto-Fill Health Regeneration

ASTRA features an automated battlefield recovery system designed for intense, sustained engagements:

1. **Damage Vignette**: Taking damage displays an authentic red ink splatter and radial vignette on the screen borders.
2. **Pulse Feedback**: If health falls below 35%, a procedural heart-rate audio monitor beats rapidly in your ears.
3. **Auto-Fill Cooldown**: If you avoid incoming fire for the designated cooldown period (6s on Recruit, 10s on Regular, 14s on Veteran), your operator's health continuously recharges until full (100 HP).
4. **Visual Aura**: A subtle soothing cyan-white blueprint healing aura pulses at the screen perimeter while health is recovering.

---

## 💣 Frag Grenades & Ballistics

- **Arc Trajectory**: Press <kbd>G</kbd> (or the touch grenade icon) to pull the pin and toss an M67 blueprint fragmentation grenade.
- **Physics Bounce**: Grenades reflect off concrete walls, bus shelters, and container sides with physical coefficient of restitution.
- **Obstacle Occlusion AoE**: The explosion calculates distance falloff ($0$ to $120$ damage within a 6.5m blast radius) and uses raycast geometry checks so players behind solid brick cover are shielded from lethal blast lines.

---

## 🎖️ Call of Duty Scorestreaks & Medals

Rack up consecutive eliminations without dying to unlock devastating tactical support assets:

| Streak | Name | Requisite Kills | Tactical Function |
| :--- | :--- | :--- | :--- |
| 🛰️ | **UAV Reconnaissance** | 3 Kills | Sweeps the radar map, revealing all hostile bot positions as red directional blips for 30 seconds. |
| 📦 | **Care Package** | 5 Kills | Air-drops a tactical blueprint crate providing armor plating and instant score bonus. |
| 🛡️ | **Sentry Gun** | 7 Kills | Deploys an automated rapid-fire 360-degree blueprint turret that shreds incoming hostiles. |
| 🚁 | **Chopper Gunner** | 10 Kills | Summons an overhead blueprint gunship unleashing 30mm explosive rounds across the arena. |

---

## 💀 Tactical Kill Feed & Elimination Banner

- **Live Kill Feed**: Located below the minimap, logging every elimination in real time:
  - Format: `[Killer Name] 🔫 [Weapon] 💀 [Victim Name] [DEAD]`
  - Highlights headshots with a glowing crimson skull indicator.
  - Distinguishes friendly (Blue) and hostile (Red) combatants.
- **Tactical Elimination Banner**: When eliminated, an authentic Call of Duty death banner displays the killer's identity, fatal weapon caliber, and a live respawn countdown timer.
