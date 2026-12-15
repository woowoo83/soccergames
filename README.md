# Mini Match

A soccer game for the phone, made for an 8-year-old player of Varsenare. It runs in the browser and can be added to the home screen like an app.

**Play:** https://woowoo83.github.io/soccergames/ (once GitHub Pages is turned on)

The app opens on a game picker: **Mini Match**, **Blokkenveld** or **Hooghouden**.

## Game modes

- **3 tegen 3** – you control your own player, with a computer teammate and keeper. Drag on the left to run, SCHIET to shoot, PASS to pass (or to ask your teammate for the ball).
- **1 tegen 1** – just you against one opponent, no keepers, smaller goals.
- **Strafschoppen** – penalty shoot-out, five each and then sudden death.
  - Shooting: swipe up. At an angle for left or right, longer for high. A fake (Schijnbeweging) can trick the keeper; a yellow "!" means it worked. A keeper who leans early may be giving a clue, or bluffing.
  - In goal: tap one of six zones (or the arrow buttons) to dive. A yellow circle shows where the shooter looks, but he sometimes bluffs, often with a stutter in his run-up.

A match that ends in a draw goes to penalties.

**Blokkenveld** is a block puzzle on a soccer pitch: drag the three pieces onto the 8×8 field, fill rows or columns to clear them, and keep going until nothing fits. A ball and a goal sit on the field: clear the line from the ball to the goal to score (+50). Every cleared line adds a player to your team; a full team of 11 wins a trophy.

**Hooghouden** is keepy-uppy: tap the ball to keep it up. Tap lower to kick it higher, tap the side to send it the other way. It gets faster as the count goes up, wind starts at 15, and stars give +3.

## Settings

Name, shirt number, team name, difficulty (Makkelijk / Normaal / Moeilijk), match length (2, 3 or 5 minutes), opponent color, Dutch or English, sound on or off. Settings and win/loss/goal stats are stored in the phone's browser (`localStorage`).

## Add to the home screen

- **iPhone:** open the link in Safari → Share → *Zet op beginscherm*.
- **Android:** open the link in Chrome → ⋮ menu → *Toevoegen aan startscherm*.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Mini Match: HTML, CSS and JavaScript in one file, no build step |
| `blok.html` | Blokkenveld block puzzle, also one file |
| `hoog.html` | Hooghouden keepy-uppy game, also one file |
| `manifest.webmanifest` | Name, colors and icons for "add to home screen" |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen icons |
| `CLAUDE.md` | Notes on how the code is put together, for future changes |
