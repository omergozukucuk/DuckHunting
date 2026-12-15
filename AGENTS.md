# AGENTS.md

Guide for AI agents and developers working on **Ördek Fırtınası**, a canvas-based duck shooting game. The UI copy is in Turkish.

## Architecture

The whole game lives on the home route (`/`). It has two layers:

1. **Canvas engine** (`src/game/`): plain TypeScript with no React. It runs its own `requestAnimationFrame` loop, simulates ducks, bosses, projectiles and particles, and draws everything procedurally (no image assets).
2. **React overlays** (`src/components/game/`): HUD, menu, pause, boss reward, game over and shop. They sit absolutely positioned over the canvas.

The engine talks to React through the callbacks in `EngineEvents` (`onHud` about 10×/s, `onBossDefeated`, `onGameOver`, `onLevelUp`, `onPauseRequest`). React controls the engine with `newRun()`, `pause()`, `resume()` and `toIdle()`.

Player progress is a small external store (`src/game/save.ts`). React reads it with `useSyncExternalStore`, and the engine reads `saveStore.get()` directly on every shot, so purchases and weapon switches take effect immediately.

## Key files

| File | Purpose |
| --- | --- |
| `src/game/config.ts` | **All balance data**: weapons, weapon finishes (tiers), XP curve, upgrades, duck types, bosses and boss rewards. Tune the game here. |
| `src/game/engine.ts` | Game loop, input (pointer + keyboard), spawning, collisions, boss AI, rewards, HUD events, rendering order. |
| `src/game/draw.ts` | Procedural art: background (cached to an offscreen canvas on resize), ducks, boss gear, hunter, guns per weapon and tier, coin and gem icons. |
| `src/game/save.ts` | Save data, schema validation on load, `localStorage` persistence (debounced), derived `playerStats()`. |
| `src/game/audio.ts` | Web Audio synthesized SFX. |
| `src/components/game/DuckGame.tsx` | Top-level component: owns the phase state machine (`menu` / `playing` / `paused` / `reward` / `over`) and the shop overlay. |
| `src/components/game/Shop.tsx` | Weapons, upgrades and finishes tabs, with purchase logic. |
| `src/components/game/Screens.tsx` | Menu, pause, boss reward and game over screens. |
| `src/components/game/Hud.tsx` | In-game HUD: HP, level/XP, kill counter or boss HP bar, currency, weapon bar. |

## Conventions and decisions

- **Virtual coordinates**: the engine scales so that at least 900×640 virtual units are visible (`scale = min(w/900, h/640)`). The ground sits at `vh * 0.8` and the hunter always stands at `vw / 2`.
- **Weapon finishes come from the level**, not from purchases. `tierForLevel(level)` sets both the visuals and a damage bonus. This is how "weapons get better as you level up" works.
- **Boss cadence**: `BOSS_EVERY = 50` kills. Kills made while a boss is alive don't count toward the next boss. Killing a boss clears the field, then after about 1.1 s the reward screen pauses the game.
- Level, gold, gems, weapons and upgrades **persist across runs**. HP, kill count and boss count reset every run. Duck HP and speed scale with kills in the current run.
- Progress lives in `localStorage` under `ordek-firtinasi-save-v1`. If the save shape changes, bump the key or extend the validation in `load()`.
- Custom game UI classes (`game-btn`, `game-panel`, `hud-chip`, `bar-track`, ...) live in `@layer components` in `src/styles.css`, so Tailwind utilities can override them. Fonts are Lilita One (display) and Nunito (body), loaded in `__root.tsx`.
- The canvas is created only in a `useEffect`. Nothing in `src/game/` touches `window` at import time, so SSR is safe.
- `src/components/ui/` holds the template's shadcn components. Only the sonner `Toaster` is used right now.
