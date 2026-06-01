# 🎧 VibeCoder — Code by Mood

> AI-powered code generator that matches your vibe

## What is this?

VibeCoder is a trending-style vibe coding app where you pick your current **mood/vibe** and it generates code that matches that energy — powered by Claude AI.

### Vibes Available:
| Vibe | Energy |
|------|--------|
| 🎧 Lo-Fi | Clean, readable, beginner-friendly code |
| 💀 Dark Hacker | Raw scripts, ASCII art, hacker aesthetic |
| 🚀 Startup Mode | FastAPI, production-ready, ship it fast |
| 🧘 Zen | Minimal, elegant, perfectly documented |
| 🔥 Chaos | Over-engineered spaghetti, no regrets |
| ✨ Aesthetic | Beautiful UI components, glassmorphism |

---

## Setup & Run

### 1. Install dependencies
```bash
npm install
```

### 2. Start the dev server
```bash
npm run dev
```

### 3. Open in browser
```
http://localhost:5173
```

> The app uses the Anthropic API via the Claude.ai artifact proxy — no API key needed when running inside Claude.ai. If running standalone, you'll need to add your API key to `src/api.js`.

---

## Project Structure

```
vibe-coder/
├── index.html          # Entry HTML
├── package.json        # Dependencies
├── vite.config.js      # Vite config
└── src/
    ├── main.jsx        # React entry
    ├── App.jsx         # Main app component
    ├── App.css         # All styles
    ├── index.css       # Global styles + CSS vars
    ├── vibes.js        # Vibe configs & prompts
    ├── api.js          # Claude API calls
    ├── VibeCard.jsx    # Vibe selector card
    └── CodeOutput.jsx  # Code display + copy
```

## Tech Stack
- **React 18** + Vite
- **Lucide React** for icons
- **Claude Sonnet** via Anthropic API
- Pure CSS (no Tailwind) with CSS variables

## Build for production
```bash
npm run build
```
