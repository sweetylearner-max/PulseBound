<div align="center">

# PULSEBOUND

### *Forge the flesh. Master the pulse. Unlock your vitality.*

A dark, cinematic game that teaches exercise physiology, sleep, nutrition, and recovery through tactical decision-making.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-224_passing-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

[Live Demo](https://pulsebound-nu.vercel.app) · [Report a Bug](https://github.com/sweetylearner-max/PulseBound/issues)

</div>

---

## Overview

PULSEBOUND turns health education into an interactive journey. Players take the role of an **Operative** who investigates physiological scenarios, makes evidence-based decisions, and earns badges while learning how the body adapts to training, sleep, hydration, and nutrition.

Instead of calorie counters and long articles, learners get short scenarios, instant explanations, and quizzes that reinforce what they learned.

> **Note:** PULSEBOUND is an educational game. It is not a medical tool and does not provide medical advice.

## Features

| Section | Description |
|---------|-------------|
| **Main Menu** | Animated biometric core, background video and music, and quick access to every section. |
| **Findings (Vitality Matrix)** | Enter a meal and explore its nutrient synergies on an interactive radial wheel, with no calorie or gram counting. |
| **Explore (Sector Trials)** | 25 progressive levels across five health domains. Solve scenarios, earn XP, and unlock badges. |
| **Learnings (Codex)** | 25 unlockable study dossiers and 25 single-attempt quizzes with score tracking. |
| **Settings** | Audio controls, operative profile, accessibility options, and progress reset. |
| **About** | Project mission, architecture overview, and safety disclaimers. |

### Learning domains

1. **Cardiovascular Conditioning** (Sectors 1–5): Zone 2 training, VO2 max, heart adaptation
2. **Strength & Musculoskeletal Health** (Sectors 6–10): progressive overload, tendon health, posture
3. **Sleep & Neuro-Recovery** (Sectors 11–15): sleep stages, growth hormone, HRV
4. **Hydration & Metabolism** (Sectors 16–20): electrolytes, glycogen, nutrient timing
5. **Mobility & Joint Health** (Sectors 21–25): active mobility, joint lubrication, injury prevention

### How it works

```
Pick a sector  →  Analyze the scenario  →  Choose an intervention
      →  Get an evidence-based explanation  →  Earn a badge
      →  Unlock a study dossier  →  Take the quiz
```

### Accessibility

- Reduced motion mode
- High-contrast mode
- Adjustable text size (small, default, large)

### Offline-first

PULSEBOUND runs entirely in the browser. There is no backend and no account. Progress is saved locally with IndexedDB (Dexie.js), with a localStorage fallback, and all media is bundled with the app.

## Tech Stack

| Category | Technology |
|----------|------------|
| UI | React 19, TypeScript 5.8 |
| Build tool | Vite |
| Styling | Tailwind CSS v4 |
| State | Zustand |
| Storage | Dexie.js (IndexedDB) |
| Animation | Motion |
| Icons | Lucide React |
| i18n | i18next, react-i18next |
| Testing | Vitest, React Testing Library, JSDOM |
| Code quality | ESLint, Prettier |

## Getting Started

### Prerequisites

- Node.js 18 or higher (20+ recommended)
- npm 9 or higher

### Installation

```bash
git clone https://github.com/sweetylearner-max/PulseBound.git
cd PulseBound
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Available scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run test:run` | Run all tests once |
| `npm test` | Run tests in watch mode |
| `npm run lint` | Run ESLint |
| `npm run format` | Format code with Prettier |

## Project Structure

```
pulsebound/
├── public/
│   ├── audio/              # Soundtrack and sound effects
│   └── videos/             # Background video
├── src/
│   ├── app/                # App shell and routing
│   ├── database/           # Dexie.js IndexedDB setup
│   ├── features/
│   │   ├── main-menu/      # Main menu and biometric core
│   │   ├── findings/       # Vitality Matrix
│   │   ├── explore/        # 25-sector game
│   │   ├── learnings/      # Dossiers and quizzes
│   │   ├── settings/       # Audio, profile, accessibility
│   │   └── about/          # Project information
│   ├── i18n/               # Translations
│   ├── styles/             # Global styles and theme tokens
│   └── tests/              # Test setup
├── index.html
├── package.json
└── vite.config.ts
```

## Testing

The project includes **224 unit and component tests across 30 test files**, covering game logic, quizzes, nutrition analysis, settings, and persistence.

```bash
npm run test:run
```

## Roadmap

- [ ] Pose estimation for real-time exercise form feedback
- [ ] Bluetooth heart rate monitor integration
- [ ] Additional sector packs (sports physiology, altitude, heat adaptation)

## Medical Disclaimer

PULSEBOUND is for **educational purposes only**. It does not diagnose, treat, or prescribe. Consult a licensed healthcare professional before starting a new exercise program or changing your diet. Never train through sharp pain, chest pressure, dizziness, or severe discomfort.

## Acknowledgements

- [Lucide](https://lucide.dev/) for icons
- [Google Fonts](https://fonts.google.com/) for Cinzel and Plus Jakarta Sans

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

⭐ If you like this project, give it a star!

</div>
