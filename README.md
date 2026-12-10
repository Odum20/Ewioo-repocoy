# Ewioo!! 🏃💨🇬🇭

[![Published with Repocoy](./.repocoy/verified-badge.svg)](https://repocoy.com)

> **"Ewioo!!"** — A high-octane, stylized low-poly 3D endless runner set on the vibrant, sun-drenched market streets of Ghana. Dodge oncoming trotro buses, outsmart casually crossing market women, gobble down steaming bowls of **Gob3** for explosive turbo fart boosts, and stay one step ahead of an angry mob hot on your heels!

---

![Ewioo!! Title Screen](public/assets/game/homescreen.png)

---

## 🎮 Game Overview

In **Ewioo!!**, you sprint down a bustling 3-lane asphalt street flanked by corrugated iron kiosks, Mama Africa chop bars, telecom money signs, and lively roadside chatter. 

Running clean lets you pull ahead until the pursuers drop completely off-screen. But make one mistake—clip a barrier or bump into a market woman carrying her plantain pan—and both of you tumble to the pavement as the mob closes in right behind your neck. Bump again before recovering, and the mob swarms you in a classic comic-book dust cloud brawl (`#!@? Paw! Wham!`) before Game Over!

---

## ✨ Key Features

- **⚡ High-Speed 3D Endless Runner**:
  - Three distinct lanes on asphalt highway flanked by raised concrete curbs, dry dirt shoulders, and grass tufts.
  - Golden hour sunset atmosphere with low-poly drifting clouds and glowing sun orb.
  - Overhead wooden utility poles with swaying catenary power cables.

- **🍲 The Legendary Gob3 Power-Up**:
  - Earthenware bowl loaded with beans, gari, and fried plantain chunks.
  - Collecting it triggers an immediate **green fart cloud turbo boost** and fart sound effect that blasts the runner forward at top speed, leaving the mob eating your dust far off-screen.

- **🚌 Authentic Street Hazards & Traffic**:
  - **Oncoming Trotro Buses**: Rapidly approaching commuter minibuses with spinning wheels and Accra destination signs.
  - **Parked Taxis**: Stalled yellow-wing sedans blocking lanes.
  - **Crossing Market Women**: Women carrying produce headpans casually crossing the street. Bumping into them triggers a synchronized tumble-fall mechanic with flying plantains!
  - **Barricades**: Low hurdles to leap over and high barriers to baseball slide underneath.

- **👥 Armed Mob & Roadside Street Life**:
  - **Pursuing Mob**: 8 distinct pursuers armed with crowbars, metal rebar rods, wooden clubs, and stones.
  - **Umbrella Kiosks**: Shaded roadside tables with pedestrians chatting and browsing goods.
  - **Sidewalk Strollers**: Pedestrians pacing the walkways on both sides of the road.
  - **Storefront Visitors**: Shoppers stepping in and out of market shacks.
  - **Chase Onlookers**: Bystanders leaning from the curb, pointing and cheering on the chaos.

- **💥 Comic-Book Scuffle Finale**:
  - On your final fatal collision, the pursuing mob piles onto the runner in an animated scuffle dust cloud with popping comic action bubbles (`POW!`, `WHAM!`, `#!@?`, `BAM!`) before displaying the Game Over screen.

- **🎨 Skeuomorphic & Claymorphic UI**:
  - Tactile, pill-styled glass/clay HUD counters for **Phones**, **Sachet Water**, **Cash**, and **Gob3**.
  - Encapsulated homescreen modal with backdrop blur.
  - Seamless responsive mobile adaptation with dynamic camera FOV adjustment at the `1024px` breakpoint.

- **🎵 Authentic Audio**:
  - Upbeat Ghanaian background track (`ewigametrack.mp3`).
  - Procedural Web Audio SFX for jumps, sliding, item collection chimes, Gob3 fart boosts, mutual tumble thuds, and comic scuffle action.

---

## 🕹️ Controls

The game is universally responsive to all input methods with zero on-screen clutter:

| Action | Keyboard | Touchscreen (Mobile/Tablet) | Mouse / Trackpad |
| :--- | :--- | :--- | :--- |
| **Move Left** | `A`, `←`, `H`, or Numpad `4` | Swipe Left | Drag Left / Two-finger wheel left |
| **Move Right** | `D`, `→`, `L`, or Numpad `6` | Swipe Right | Drag Right / Two-finger wheel right |
| **Jump** | `W`, `↑`, `K`, `Space`, or Numpad `8` | Swipe Up | Drag Up / Two-finger wheel up |
| **Slide** | `S`, `↓`, `J`, or Numpad `2` | Swipe Down | Drag Down / Two-finger wheel down |
| **Pause / Resume** | `Escape` or `P` | Tap Pause Button | Click Pause Button |

---

## 🛠️ Tech Stack

- **3D Graphics**: [Three.js](https://threejs.org/) (Custom low-poly parametric geometries, smooth physiological rigs, instanced particle systems)
- **Frontend Framework**: [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Bundler & Dev Server**: [Vite](https://vitejs.dev/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Audio**: HTML5 Audio streaming + Procedural Web Audio API synthesizers

---

## 📂 Project Structure

```text
├── index.html                   # Entry point with OpenGraph & Schema.org metadata
├── metadata.json                # AI Studio application metadata
├── public/
│   └── assets/
│       └── game/
│           ├── homescreen.webp  # Title screen artwork (compressed WebP)
│           ├── homescreen.png   # High-res social share card (OpenGraph)
│           ├── gob3.webp        # Gob3 meal bowl icon
│           ├── ewigametrack.mp3 # High-energy soundtrack
│           └── sign_*.webp      # Roadside billboard textures
├── src/
│   ├── App.tsx                  # React HUD, claymorphic UI modals & pause system
│   ├── main.tsx                 # React DOM root mounting
│   ├── index.css                # Tailwind CSS v4 root styling
│   └── game/
│       ├── EwiooEngine.ts       # Main game loop, input handlers, state machine
│       ├── types.ts             # Game configurations, lane coordinates, constants
│       ├── materials.ts         # Three.js material palette & shaders
│       ├── textures.ts          # Procedural canvas & WebP texture loader
│       ├── world.ts             # Infinite chunk manager, street life & pedestrians
│       ├── obstacles.ts         # Trotros, cars, barricades, crossing market women
│       ├── audio.ts             # Background music controller & procedural SFX
│       └── meshes/
│           ├── player.ts        # Runner rig, smooth anatomy, matte black beanie
│           ├── mob.ts           # 8 pursuers armed with crowbars, rods, sticks, stones
│           └── collectables.ts  # 3D phones, water bottles, cash notes, Gob3 bowl
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (version 18 or higher recommended)
- [npm](https://www.npmjs.com/)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ewioo-runner.git
   cd ewioo-runner
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the local development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

4. Build for production:
   ```bash
   npm run build
   ```

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

## License

Repocoy documentation and visual artifacts are provided under **All Rights Reserved**.

---
_Curated via Repocoy Builder from a private repository. Proprietary source code remains private and excluded._