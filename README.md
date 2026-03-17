# Rubik Codex — 2×2 Cube Solver

A browser-based solver for the 2×2 Rubik's Cube (Pocket Cube). Enter your cube's current sticker colors, pick a mode, and get step-by-step instructions to solve it.

No installation. No dependencies. Just open `rubik_codex.html` in any modern browser.

---

## Screenshots

| Light mode | Dark mode |
|:---:|:---:|
| ![Light mode screenshot](screenshots/light.png) | ![Dark mode screenshot](screenshots/dark.png) |

---

## Features

- **Two solve modes**
  - **Fastest** — finds the optimal solution using an IDA\* search (≤ 11 moves guaranteed)
  - **Learning** — breaks the solve into human-friendly milestones (Build first layer → Orient last layer → Finish permutation)
- **Interactive sticker input** — click any face sticker to cycle through the 6 colors
- **Color validation** — warns you if any color appears more or fewer than 4 times before solving
- **Scramble button** — generates a random cube state to test the solver
- **Move notation** — solutions displayed in standard WCA notation (U, D, F, B, R, L with `'` and `2` suffixes), plus plain-English descriptions
- **Dark / light theme** — respects your system preference, with a manual toggle
- **Zero dependencies** — everything is in a single `rubik_codex.html` file; works fully offline

---

## How to Use

1. Open `rubik_codex.html` in your browser.
2. Click each sticker on the 6 faces to set it to the correct color.
   - Use the color counts panel on the right to confirm each color appears exactly 4 times.
3. Choose a solve mode:
   - **Fastest** — for the shortest possible solution
   - **Learning** — for a guided, milestone-based walkthrough
4. Click **Solve**.
5. Follow the move list to solve your cube.

---

## Solve Algorithm

The solver uses a **cubie-coordinate representation** — it tracks each corner's position (permutation) and twist (orientation) as compact integer indices.

- **Fastest mode**: IDA\* with precomputed pruning tables for corner permutation (8! = 40,320 states) and corner orientation (3⁷ = 2,187 states). Guaranteed optimal.
- **Learning mode**: A 3-phase approach — first layer → orient last layer (OLL) → permute last layer (PLL) — using the same IDA\* engine per phase with phase-specific heuristics.

---

## Files

```
rubik_codex.html   — the entire app (HTML + CSS + JS, self-contained)
```


