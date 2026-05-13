# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is a side-by-side comparison workspace for the same prompt — "a 3×3 Rubik's Cube + Tic Tac Toe browser game" — implemented by different models. Each model gets its own subdirectory:

- `cube-tac-toe/index.html` — Claude's implementation (the one you'll typically be editing). `cube-tac-toe/Steps/` holds numbered snapshots of earlier iterations (`index0.html`, `index1.html`, …); `cube-tac-toe/prompts.txt` is the original prompt + the follow-up refinements in the order they were given.
- `qwen-coder/rubiks-tic-tac-toe.html` — Qwen-Coder's independent attempt at the same prompt. Do not modify unless asked.

There is no build system, no package manager, no test framework. Each `*.html` is self-contained: open it directly in a browser, or run `python3 -m http.server` from its directory if `file://` blocks CDN module imports.

## Game rule invariants (from `cube-tac-toe/prompts.txt`)

These are load-bearing — preserve them when making changes:

- Each turn: the active player **first places** a mark on any empty sticker, **then performs exactly one** standard cube move.
- A player wins by getting **three of their marks in a row on a single 3×3 face**.
- **Victory is checked only after the rotation animation completes** (not at placement). `declareIfGameOver` runs post-`performMove`.
- Tie-break (per project decision): if both players have a 3-in-a-row after the rotation, the active player wins. Implemented by checking `currentPlayer` first in `checkWin`.
- Visual style: black cubie bodies, uniformly white stickers (no per-face colors). X = red crossed bars, O = blue ring, winning line highlighted with green rings.
- Player 1 is the human (X). Player 2 is the AI (O), local hot-seat only.

## Architecture of `cube-tac-toe/index.html`

Single ES-module `<script>` in one HTML file. Three.js loaded via `<script type="importmap">` from unpkg. Five conceptual layers:

**1. Logical cube model.** 54 stickers indexed 0–53 (`face * 9 + row * 3 + col`). `FACE_INFO` defines each face's outward normal plus `rowDir` / `colDir` in world space so that `cubiePos = normal + (row-1)*rowDir + (col-1)*colDir` — this is the canonical sticker orientation. `STICKER_LOOKUP` is a `Map` keyed by `"x,y,z|nx,ny,nz"` for fast reverse lookup from `(cubiePos, normal)` to global index.

**2. Move permutations.** `MOVES` defines 27 moves as `{axis, layer, angle}` — 18 face turns (`U/U'/U2`, `D/.../.`, `L`, `R`, `F`, `B`) plus 9 slice turns (`M/E/S` with `layer: 0`). `generatePerm` builds each permutation programmatically by rotating each sticker's `(cubiePos, normal)` and looking up the new global index — **do not hand-edit permutations**; if you add or change a move, the generator handles it. The marks array is updated via `applyPerm` after each animated rotation.

**3. 3D scene.** 27 cubie meshes (single shared `BoxGeometry` + black `MeshStandardMaterial`) parented to `cubieGroup`. Each outward face of each cubie has a white `PlaneGeometry` sticker child with `userData.localNormal` set to the outward direction in the cubie's local frame. X/O marks are added as children of the sticker mesh so they automatically follow the cubie during rotations — never re-render textures, just attach/detach child meshes.

**4. Animated face rotation (`performMove`).** Re-parent the 9 layer cubies into a temporary `THREE.Group` at origin via `Object3D.attach` (preserves world transform), tween `group.rotation[axis]` from 0 to `±π/2` (or `±π`), then `cubieGroup.attach(c.mesh)` each back. Snap `position` to `Math.round(p / SPACING) * SPACING` and snap `quaternion` via `snapQuaternion` (rounds rotation matrix entries to nearest integer) to prevent floating-point drift over many turns. **This bake-and-snap step is essential** — without it, `getStickerGlobalIdx` will eventually misclassify stickers.

**5. Game state machine + AI.** `phase ∈ { mark, rotate, animating, aiThinking, aiRotating, gameover }` plus `currentPlayer`. A `gameId` counter is captured at the start of every async flow (`onMoveClick`, `aiTurn`) and re-checked after each `await`; a mismatch aborts cleanly, which is how "New Game" cancels in-flight AI turns. `chooseAIMove` does a 2-ply lookahead using `Int8Array` buffers and `applyPermFast`/`winFast`: Tier 1 — any (place, move) that wins immediately; Tier 2 — any (place, move) where the human has no winning reply; Tier 3 — random. Cost scales as `N_empty × NMOVES × N_empty × NMOVES`; adding moves multiplies the AI's worst-case thinking time roughly quadratically.

## Interaction notes

- Whole-cube view rotation uses `OrbitControls` (zoom/pan disabled). Click-vs-drag is disambiguated by pointer displacement (≤ 6 px = click). `OrbitControls` is disabled during face animations.
- Sticker raycasting targets only the `allStickerMeshes` array (not the X/O children), so clicking a marked sticker still resolves to the sticker behind and is then rejected by the `marks[idx] !== null` check.
- The viewport-fit camera distance is recomputed in `resize()` from FOV and `CUBE_BOUND_RADIUS`, preserving the current drag direction. Don't hardcode camera positions; if you change cube size, update `CUBE_BOUND_RADIUS`.

## Snapshot convention

Substantial iterations of `cube-tac-toe/index.html` have been preserved as numbered files in `cube-tac-toe/Steps/` (the current `index.html` is always the live version). If a future change is large enough to be worth diffing against, copy the prior `index.html` to `Steps/indexN.html` before editing — but only when the user asks, since they manage this manually.
