# STRATA CHESS

**Strata Chess** is a static, browser-based 3-D chess variant played across three suspended 6×6 boards: **Forge**, **Drift**, and **Crown**. The game is a polished visual prototype made with HTML, CSS, vanilla JavaScript, Three.js, OrbitControls, and optional synthesized Web Audio sound.

## Objective

Ivory moves first. Each side commands twelve pieces and wins immediately by capturing the opposing **Sovereign**. This prototype enforces custom movement, captures, alternating turns, undo, reset, and victory detection; it does not use check, checkmate, castling, en passant, promotion, clocks, or draw rules.

## Piece movement

- **Sovereign**: moves one cell in any three-dimensional direction.
- **Bastion**: moves any distance along one unobstructed row, column, or vertical layer axis.
- **Oracle**: moves along unobstructed spatial diagonals; every changed axis changes by the same distance.
- **Lancer**: leaps in any 2-1 pattern across two axes and may jump over pieces.
- **Warden**: advances forward, may make an opening two-row move from its starting cell, may shift once toward Drift, and captures forward diagonally or forward toward Drift.

## Project files

- `index.html` — static homepage and accessible interface.
- `styles.css` — responsive dark gallery styling.
- `game.js` — game rules, Three.js rendering, animation, UI wiring, and sound synthesis.
- `.nojekyll` — keeps GitHub Pages from applying Jekyll processing.
- `.github/workflows/deploy-pages.yml` — publishes the repository root through GitHub Pages Actions.

## GitHub Pages deployment

The repository is configured for a no-build GitHub Pages deployment. On pushes to the default branch, the workflow checks out the repository, configures Pages, uploads the repository root as the static artifact, and deploys it.

Expected published URL format:

`https://USERNAME.github.io/REPOSITORY-NAME/`

Three.js and OrbitControls load from compatible CDN scripts. The game has no backend, database, accounts, API keys, package installation, or build step.

If Pages is not already set to use Actions:

1. Open the repository’s **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.

## Troubleshooting

If the page shows an error panel, the browser may not support WebGL or the Three.js CDN may be temporarily unavailable. Refresh the page or try a current desktop or mobile browser with WebGL enabled.
