# Ördek Fırtınası

A browser arcade shooter. The hunter stands in the middle of a lakeside field while ducks waddle in from the left and right and swoop down from the sky. Players click or tap to aim and fire. As the hunter levels up, every weapon moves to a better-looking and stronger finish. A boss arrives every 50 kills and drops gold and gems, which buy new weapons and upgrades in the shop (Cephanelik).

## Features

- **Center-stage shooting**: ducks come in a straight line from both sides on the ground, and flying ducks dive from above toward the hunter. Tap or click to aim and fire. `A`/`D` or arrow keys auto-target the nearest duck on that side.
- **Duck types**: regular mallards, fast white ducks, armored "tombul" tanks, sky divers and rare golden ducks that drop lots of loot.
- **Levels and weapon finishes**: XP raises the hunter's level. Weapons go through 8 finishes (Wood → Iron → Bronze → Silver → Gold → Emerald → Diamond → Cosmic), each with new colours, glow and bonus damage.
- **Bosses every 50 kills**: Koca Gıdık, Zırhlı Paşa, Fırtına Kanadı, Kral Vakvak and Robo-Ördek 3000. Each has its own ability. They cycle back stronger and give bigger treasure chests.
- **Shop**: 7 weapons (pistol, shotgun, SMG, sniper, rocket launcher, laser rifle, plasma cannon) and 7 upgrades (damage, fire rate, max HP, gold gain, regen, crit, multishot).
- **Progress saving**: gold, gems, level, weapons and upgrades are saved in the browser.
- Sound effects are synthesized with the Web Audio API, so there are no audio files.

## Tech

- TanStack Start + React 19, deployed on Netlify
- HTML5 Canvas 2D for the game. All art is drawn procedurally in code.
- Tailwind CSS 4 for the UI overlays (HUD, menus, shop)
- `localStorage` for player progress

## Running locally

```bash
pnpm install
netlify dev   # or: pnpm dev
```

Then open the printed URL and click **Ava Başla**.

## Ideas for later

- Global leaderboard (would need Netlify Database)
- Cloud save tied to a user account
- More boss types and a daily challenge mode
