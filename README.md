# VECTRA // OPS — 2.5D Tactical UAV Flight Simulator

A zero-dependency, browser-based 2.5D quadcopter flight simulator and tactical operations game built with pure HTML5 Canvas, vanilla JavaScript, and procedural Web Audio.

**[Play Live Demo]((https://github.com/pranshu737/vectra-ops/))**

## Core Engineering & Features
- **True 2.5D Altitude & Collision Physics:** Extruded urban architecture (`10m–26m`) with altitude-aware occlusion, rooftop helipad landings, quadratic drag, ground-effect downwash, and urban wind-shear corridors.
- **Dual Optical Modes (`[V]`):** Instant switching between **Daylight Topo** (elevation contours, dynamic shadows) and **FLIR Thermal** (heat-signature scanning for Search & Rescue).
- **Winch & Pendulum Payload Dynamics (`[G]`):** Tethered cargo pickup and drop-off with real-time sway physics.
- **4 Tactical Operations + Free Flight Lab:** Medevac Delivery, Thermal Search & Rescue, Recon & NFZ Evasion, and Canyon Slalom Time Trial with `localStorage` Best Score/Rank (`S/A/B/C`) tracking.
- **Procedural Audio & Avionics HUD:** Synthesized quadcopter rotor harmonics (Web Audio API), tactical radar, flight modes (`GPS` / `SPORT` / `ACRO`), and post-mission flight-path debrief.

## Quick Controls
| Key | Action |
| :--- | :--- |
| `W A S D` / Arrows | Pitch & Roll |
| `Q` / `E` | Yaw Left / Right |
| `R` / `F` | Ascend / Descend |
| `V` | Toggle Daylight Topo / FLIR Thermal |
| `G` | Deploy / Retract Payload Winch |
| `Space` | Stabilize Hover |

## Tech Stack
HTML5 Canvas (2D HiDPI) • Vanilla ES6+ JavaScript • Web Audio API • Zero External Dependencies
