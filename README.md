# 🍳 Bastir Sef

A two-player competitive cooking game inspired by **Gaziantep cuisine**, developed by **Kahke Games**. Built with **Python + Pygame** and packaged for web browsers with **pygbag**.

All graphics are rendered procedurally with `pygame.draw`; outside of a small set of audio effects and end-of-round bonus videos, the game requires no external image assets, keeping the web build compact.

Two chefs go head-to-head preparing the same recipe simultaneously — the right ingredients, exact quantities, proper cooking temperature, and fast serving determine the winner.

---

## 🎮 How to Play

1. **Kahke Games** studio splash animation → main menu.
2. Both players enter their names.
3. A **recipe card** appears on screen showing the ingredients, quantities, and preparation steps for a few seconds before closing.
4. Cook and serve the dish within the level time limit (45 / 60 / 75 seconds).
5. When time runs out, the **results** and **leaderboard / badge** screens appear.

### Gameplay Loop
1. Walk to the **ingredient crates** and press the interact key to collect the **exact quantities** required by the recipe.
2. Head to the **stove/pan** and add the ingredients to the pot or pan.
3. **Hold** the interact key to heat the stove and keep the temperature inside the target zone until the progress bar fills and the dish is **cooked**.
4. Pick up the finished dish, take it to the **serving counter**, and serve it.
5. If you forget the recipe, use the limited **"Check Recipe"** option (incurs a score penalty).

### Scoring Summary
| Event | Points |
|---|---|
| Each served dish | **+5** |
| Chef's favorite surprise item | **+5** |
| Adding a wrong ingredient | −1 |
| Missing or excess quantity | −1 |
| Chef's disliked surprise item | −1 |
| Unserved dish left at time up | −1 |
| Zero deliveries completed | −1 |
| Checking the recipe (per peek) | −1 |
| Finishing the round with no actions | **−20** |

> All values can be configured in [`oyun/settings.py`](oyun/settings.py).

---

## 🎛️ Controls

| Action | Left Player | Right Player |
|---|---|---|
| Move | `W A S D` | `← ↑ → ↓` |
| Interact (pick / place / cook / serve) | `E` | `Right Shift` |
| Check Recipe | `X` | `[` (`Ü` on TR layout) |
| Pause | `ESC` | `ESC` |

### 🎮 Gamepad Support
PlayStation and Xbox controllers are supported via the SDL Game Controller API. The first connected controller is assigned to Player 1, and the second to Player 2.

- Left analog stick → move
- **A** (PS: ✕) → interact
- **X** (PS: □) → check recipe
- **B** (PS: ○) → put back item from basket

Keyboard controls always remain active when no controller is connected; gamepad support is purely additive.

---

## 🍽️ Recipes

Dishes are grouped into 3 difficulty levels. Each match randomly picks a recipe (avoiding repeats from the previous round).

| Level | Time Limit | Dishes |
|---|---|---|
| 1 | 45 s | Menemen, Pasta |
| 2 | 60 s | Katmer, Ali Nazik |
| 3 | 75 s | Beyran, Baklava, Siveydiz |

---

## 🖥️ Running on Desktop

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

> If `ffpyplayer` is not installed, end-of-round surprise videos are skipped silently and the game runs normally. Python 3.10–3.13 is recommended.

---

## 🌐 Web Build / Run (pygbag)

```bash
pip install pygbag
# Run from ONE directory above this folder, passing the folder name:
pygbag bastir-sef-main             # serves at http://localhost:8000
# Build static web bundle only:
pygbag --build bastir-sef-main     # output: bastir-sef-main/build/web/
```

> ⚠️ Keep your virtual environment (`.venv`) **outside** the project directory; otherwise `pygbag` will bundle it and bloat the web build.

Upload the generated `build/web/` folder to any static hosting provider (GitHub Pages, Netlify, itch.io, etc.).

---

## 📁 Project Structure

```
bastir-sef-main/
├── main.py                  # Entry point: async main loop (pygbag-compatible) + screen manager
├── requirements.txt
├── player_stats.json        # Player statistics (auto-generated, gitignored)
└── oyun/
    ├── settings.py          # Constants, colors, scoring rules, font helpers
    ├── recipes.py           # Recipes, ingredients, and difficulty levels
    ├── ui.py                # Buttons, text input, transitions, drawing helpers
    ├── kitchen.py           # Player + kitchen + stove/pan mechanics and rendering
    ├── pan.py / oil.py      # Pan and oil mechanics
    ├── states.py            # Screens: Splash, Menu, Name Entry, Gameplay, Results, Leaderboard
    ├── audio.py             # Sound effects and background music (silent fallback if mixer unavailable)
    ├── video.py             # Surprise video player (via ffpyplayer, desktop only)
    ├── surprise.py          # End-of-round surprise item/video logic
    ├── gamepad.py           # PlayStation / Xbox controller support
    ├── player_stats.py      # Persistence for player statistics
    ├── score_badges_screen.py  # Score and badges screen
    └── visuals.py           # Shared visual and drawing helpers
```

> The `sesler/` directory contains sound effects and end-of-round surprise reveal video assets (`.orig.mp4` source files are listed in `.gitignore`).

---

## 🏷️ Credits

Developed by **Kahke Games**.
