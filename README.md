# Cricky
# 🏏 Cricky

> A high-performance, immersive cricket-themed daily gaming platform engineered with a 3D stadium aesthetic.

Cricky brings the electric atmosphere of a cricket stadium directly to the browser, offering a curated suite of daily arcade-style puzzles and strategy mini-games designed for cricket enthusiasts.

---

## 🏟️ Game Suite

Cricky features a rotating selection of daily challenges, balancing trivia, wordplay, and tactical grid mechanics:

*   **Cric-Tac-Toe** – A high-stakes grid matrix game requiring deep knowledge of player stats, teams, and eras to align three in a row.
*   **Cricket Connections** – Group four related cricket concepts, players, or historical events based on subtle, underlying categories.
*   **Cric-Wordle** – The classic word-guessing mechanic, optimized for cricket terminology, fielding positions, and legendary names.
*   **The Pavilion Trail** – A daily progressive trivia journey that challenges your memory of cricket history and match-winning moments.

---

## ⚡ Tech Stack & Architecture

Engineered for fluid interactions, rapid state synchronization, and absolute aesthetic precision.

*   **Frontend & 3D Environment:** React / Next.js with **Spline** for real-time 3D stadium visuals and motion-heavy layouts.
*   **Styling:** **Tailwind CSS** for a sharp, modern, and fully responsive user interface.
*   **Architecture & Syncing:** **Stitch** for micro-frontend handling, reliable state management, and seamless build deployment.

### 📐 Repository Structure

```text
├── public/          # Static assets & Spline 3D design files
├── src/
│   ├── components/  # Reusable UI elements (Stadium wrapper, Cards, Grids)
│   ├── games/       # Core game logic for Cric-Tac-Toe, Connections, etc.
│   ├── hooks/       # Custom React hooks for game state & daily resets
│   ├── styles/      # Global Tailwind layers and custom animations
│   └── main.jsx     # App entry point managed via Stitch
└── stitch.config.json
