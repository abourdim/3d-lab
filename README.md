# Workshop DIY — 3D Maker Lab

> A kid-friendly 3D modeling playground with interactive electronics, circuit wiring, and gamified learning. Built as a single-file web app with Three.js.

---

## Overview

Workshop DIY 3D Maker Lab is an interactive browser-based tool where kids (ages 7–14) can build 3D scenes, place electronic components, wire circuits, and watch them come alive. It combines the creative freedom of TinkerCAD with the fun of a video game — themed workshops, animated feedback, sound effects, and a full progression system with tutorials, challenges, badges, and scores.

The app ships as a **single HTML file** (inline CSS + JS), following the same architecture as the Workshop DIY Puppeteer Playground. It reuses the existing design system: CSS variables, pill buttons, radial-gradient cards, gamified Learn/Play pages, i18n with RTL support, and 5 switchable themes.

---

## Features

### 3D Scene (Three.js)

- **6 primitive shapes**: Cube, Sphere, Cylinder, Cone, Torus, Star
- **SVG import**: Upload `.svg` files, extruded into 3D geometry with adjustable depth slider
- **DXF import**: Upload basic 2D `.dxf` profiles, extruded into 3D
- **Camera controls**: Left-click drag to orbit, scroll to zoom, right-click drag to pan
- **Touch support**: Single-finger orbit, two-finger pinch-to-zoom
- **Shadow-mapped lighting**: Ambient + directional + fill lights with soft shadows
- **Grid floor**: Themed grid overlay for spatial reference

### Electronic Components (~18 parts)

**Electronics:**
- 💡 LED — toggles ON/OFF with emissive glow + real PointLight
- 🌈 RGB LED — same as LED but with user-selected color
- 🔘 Push Button — animated press-down, triggers connected outputs
- 🔀 Toggle Switch — lever flips with indicator light (grey/green)
- 🔋 Battery — power source for circuits
- 🔊 Buzzer — plays a tone via Web Audio API when triggered
- ⚙️ Motor — shaft spins when powered
- 📏 Resistor — decorative with color bands
- 🎛️ Potentiometer (Knob) — rotary dial
- 🔢 7-Segment Display — cycles 0–9 on click

**Boards:**
- 🟢 Arduino — simplified Uno-style board (green PCB + USB + chip + pin headers)
- 🧱 Breadboard — white board with red/blue power rails
- 👁️ Sensor — ultrasonic-style with blue "eye"

**Mechanical:**
- ⚙️ Gear — procedural toothed gear with center hole
- 🛞 Wheel — torus tire + hub
- 🌀 Fan — 4-blade fan that spins when powered

All components are built procedurally from Three.js primitives — no external 3D model files needed.

### Wiring System

- Switch to **⚡ Wire** mode
- Click a component to start a wire, click another to complete the connection
- Red catenary-curve wires drawn between components
- **Circuit validation**: Console log shows connection status
- **Signal propagation**: Flipping a switch or pressing a button propagates power to connected LEDs, buzzers, motors, and fans
- Simple rule: every circuit needs a **Battery** as power source

### 3 Interaction Modes

| Mode | Icon | Function |
|------|------|----------|
| **Build** | 🔧 | Place, select, move, rotate, scale, color, duplicate, delete objects |
| **Wire** | ⚡ | Click-to-connect wiring between components. Console validates circuits |
| **Play** | ▶️ | Interact! Click buttons, flip switches, watch LEDs glow, fans spin, buzzers beep |

### Transform Controls

- **Move**: X/Y/Z axis sliders
- **Rotate**: Y-axis rotation (0–360°)
- **Scale**: Uniform scale (0.2–4x)
- **Color**: 16-color candy palette (click to recolor selected object)
- **Actions**: Duplicate, Delete, Clear All

### Import (SVG / DXF)

- File picker accepts `.svg` and `.dxf` files
- Adjustable extrude depth slider (0.2–5 units)
- Imported shapes behave like any other object (move, scale, rotate, recolor, delete)

---

## Internationalization (i18n)

Full trilingual support:

| Language | Code | Direction | Font Override |
|----------|------|-----------|---------------|
| English | `en` | LTR | Rajdhani + Exo 2 |
| French | `fr` | LTR | Rajdhani + Exo 2 |
| Arabic | `ar` | RTL | Noto Kufi Arabic + Amiri |

- All UI labels, button text, tooltips, tutorial content, quiz questions, and challenge descriptions are translated
- Arabic mode flips the entire layout to RTL using `[dir="rtl"]` CSS rules
- French uses informal "tu" (tutoiement) for kid-friendly tone
- Language selector in the header; preference persisted in session

---

## Themes

5 immersive workshop themes, switchable from the header dropdown:

| Theme | Style | Background | Grid Color | Vibe |
|-------|-------|------------|------------|------|
| 🛡️ **Mecha Lab** | Dark gunmetal | `#020617` | Green | Industrial tech |
| 🚀 **Space Station** | Deep indigo | `#0f0e2a` | Gold | Sci-fi |
| 🏜️ **Desert Outpost** | Warm cream | `#fef7ed` | Orange | Tactical |
| ☢️ **Neon Underground** | Deep purple | `#1a0533` | Pink | Cyberpunk |
| 🏴‍☠️ **Steampunk Forge** | Paper/leather | `#f5f1eb` | Amber | Victorian |

Each theme updates:
- Scene background color
- Grid floor color and opacity
- All UI elements via CSS custom properties
- Card backgrounds, borders, button gradients, accent colors

---

## Learn Section

8 guided tutorials organized across 3 progressive tiers:

### 🌟 Beginner
1. **Your First Shape** — place a cube, navigate the scene
2. **Color & Move** — select, recolor, transform shapes
3. **Build a Snowman** — stack spheres with different scales

### ⭐ Builder
4. **Meet the LED** — place and toggle an LED in Play mode
5. **Switches & Buttons** — toggle switches, push buttons
6. **Wire It Up** — connect Battery → Switch → LED

### 🏆 Maker Master
7. **Build a Robot** — freestyle build with shapes + electronics
8. **Import & Extrude** — import SVG/DXF and extrude to 3D

Each tutorial includes:
- Step-by-step instructions (translated to EN/FR/AR)
- Multiple-choice quiz with instant feedback (correct = green, wrong = red)
- Progress bar tracking completion across all lessons
- Score rewards: +10 per quiz, +25 per lesson completion

---

## Play Section (Challenges)

8 challenges with difficulty ratings and point rewards:

| Challenge | Difficulty | Points |
|-----------|-----------|--------|
| First Cube | 🟢 Easy | 10 |
| Snowman | 🟢 Easy | 20 |
| Light It Up | 🟡 Medium | 30 |
| Doorbell | 🟡 Medium | 30 |
| Robot Eyes | 🟡 Medium | 40 |
| Race Car | 🔴 Hard | 50 |
| Traffic Light | 🔴 Hard | 50 |
| Free Build | 🔴 Hard | 60 |

### Gamification
- **Score badge** in header — accumulates across lessons + challenges
- **Rank system**: Beginner (0+) → Builder (100+) → Maker Master (250+)
- **5 badges**: Shape Maker, Wire Master, Circuit Starter, Quick Learner, Challenge King
- Badges light up when earned (green glow + accent border)

---

## Help Section

Modal with 4 tabbed sections:

| Tab | Content |
|-----|---------|
| 🖱️ **Controls** | Mouse/touch gesture guide for rotate, zoom, pan, select, place |
| 🔌 **Components** | Visual encyclopedia of each component with description |
| ⚡ **Circuits 101** | How circuits work: power source → control → output |
| ⌨️ **Shortcuts** | Keyboard shortcuts (Delete, 1/2/3 for modes) |

---

## Sound Design (Web Audio API)

| Action | Sound | Frequency |
|--------|-------|-----------|
| Place object | Click | 520 Hz |
| Delete object | Low tone | 280 Hz |
| Grid snap | High click | 660 Hz |
| Button click | Mid tone | 440 Hz |
| Success | High chime | 880 Hz |
| Wire connected | Mid-high | 600 Hz |
| Error | Low buzz | 200 Hz |
| Buzzer component | Sawtooth | 120 Hz |

Toggle sound on/off via the 🔊/🔇 button in the header.

---

## Technical Architecture

### Single-File Design
- **0 external dependencies** beyond Three.js r128 (CDN) and Google Fonts
- All CSS inline in `<style>` block
- All JS inline in `<script>` block
- Total: ~1900 lines in one HTML file

### CSS Architecture
- CSS custom properties for theming (27 variables per theme)
- Theme switching via `[data-theme]` attribute on `<html>`
- RTL support via `[dir="rtl"]` selectors
- Pill-shaped buttons (border-radius: 999px)
- Radial gradient card backgrounds with soft-light overlays
- Responsive breakpoints at 900px and 600px

### Three.js Scene
- PerspectiveCamera with manual orbit controls (no OrbitControls dependency)
- PCFSoftShadowMap shadows
- MeshStandardMaterial for all objects (PBR-like rendering)
- Procedural geometry for all components (no .glb/.obj files)
- Raycaster-based click detection with parent traversal for groups

### State Management
- Plain JavaScript variables (no framework)
- `sceneObjects[]` array tracks all placed objects
- `wires[]` array tracks all connections
- `selectedObject` reference for transforms
- `completedLessons` and `completedChallenges` Sets
- Session-based persistence (sessionStorage for onboarding flag)

---

## File Structure

```
workshop-diy-3d/
├── index.html      ← The entire app (CSS + JS + HTML)
├── icon-512.png    ← Workshop DIY logo (512×512)
└── README.md       ← This file
```

---

## Getting Started

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. The welcome overlay appears — click **Start Tour** for a guided introduction, or **Skip** to jump straight in
3. Navigate using the top nav bar: **Home** | **Build** | **Learn** | **Play**
4. In Build mode, click shapes or components in the left sidebar to place them
5. Select objects by clicking them, then use the right panel to transform and recolor
6. Switch to ⚡ Wire mode to connect components
7. Switch to ▶️ Play mode to interact with your circuits!

---

## Browser Support

| Browser | Status |
|---------|--------|
| Chrome 90+ | ✅ Full support |
| Firefox 90+ | ✅ Full support |
| Safari 15+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Mobile Chrome | ✅ Touch controls |
| Mobile Safari | ✅ Touch controls |

Requires WebGL support (available in all modern browsers).

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1` | Switch to 🔧 Build mode |
| `2` | Switch to ⚡ Wire mode |
| `3` | Switch to ▶️ Play mode |
| `Delete` / `Backspace` | Delete selected object |

---

## Roadmap (Future Enhancements)

- [ ] STL/OBJ export for 3D printing
- [ ] Logic gates (AND, OR, NOT) for advanced circuits
- [ ] Multi-select and grouping
- [ ] Mirror/symmetry mode
- [ ] Undo/redo history stack
- [ ] Persistent project save/load (localStorage or cloud)
- [ ] More components: servo motor, relay, capacitor, speaker
- [ ] Animated signal flow dots along wires
- [ ] Snap-to-grid with magnetic alignment guides
- [ ] Skybox options per theme
- [ ] Presentation/fullscreen mode
- [ ] Component search/filter in sidebar

---

## Credits

- **3D Engine**: [Three.js](https://threejs.org/) r128
- **Fonts**: [Rajdhani](https://fonts.google.com/specimen/Rajdhani), [Exo 2](https://fonts.google.com/specimen/Exo+2), [Fira Code](https://fonts.google.com/specimen/Fira+Code), [Noto Kufi Arabic](https://fonts.google.com/specimen/Noto+Kufi+Arabic), [Amiri](https://fonts.google.com/specimen/Amiri)
- **Design System**: Workshop DIY brand (dark navy + green accent + rainbow gradient branding)

---

## License

Workshop DIY — All rights reserved.
