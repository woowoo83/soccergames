# Mini Match – notes for changes

Phone soccer game for an 8-year-old (club: Varsenare, royal blue shirts, black shorts and socks, red keeper). Three games, each one self-contained HTML file: `index.html` (Mini Match), `blok.html` (Blokkenveld) and `hoog.html` (Hooghouden). No build, no dependencies except the Google Font "Russo One". Hosted with GitHub Pages from `main` (root).

## Opening screen

`index.html` opens on `#home` ("Kies je spel"), like Baanracer in `woowoo83/laneracer`: a `.pick` card **Mini Match** (`#pMatch` → shows the settings `#menu`) a `.pick` link **Blokkenveld** (`blok.html`) and a `.pick` link **Hooghouden** (`hoog.html`), with icons `.ic` drawn in CSS gradients, plus a language switch. The settings menu has a `‹ Spellen` button (`#toHome`). `blok.html` and `hoog.html` link back to `index.html`, which always starts on `#home`. To add a game: new self-contained HTML file, a `.pick` card in `#home`, strings in `L`.

## Ground rules

- Keep each game one self-contained HTML file. Test on a phone-sized portrait viewport (about 390×780).
- Big touch targets (44px+), short words; the player is 8.
- Dutch (`nl`) is the default language, English (`en`) is the alternative. Every visible string lives in the `L` object; add both languages.
- Use the club colors, never the club crest or other logos.
- `localStorage` key `minimatch-v1` holds settings and stats. Keep that key and its fields, or migrate them, so saved stats survive updates.

## Code map (inside the single `<script>` block)

- **Constants:** pitch `W=240, H=380` (logical units, portrait; our team attacks up toward y=0), `GW` goal width (72 in 3v3, 54 in 1v1), `PR` player radius, `BR` ball radius, `BOX_W/BOX_D` penalty box.
- **Kits:** `HOME`, `HOMEGK`, `AWAY[]` (opponent color choices; `gk` is their keeper color).
- **Difficulty:** `DIF[]` for matches (AI speed, steal rate, keeper save chance, shooting range, keeper speed) and `PKD[]` for penalties (keeper guess, shooter miss chance, ball flight time, how often a fake works, how honest the keeper's lean and the shooter's look are).
- **Settings `S`:** `name, num, team, diff (0-2), len (minutes), opp (0-2), lang, snd, mode (3 = 3v3, 1 = 1v1, 0 = penalties), st {w,d,l,g}`.
- **State machine `state`:** `menu` (also while `#home` is shown), `kickoff`, `play`, `goal`, `pause`, `end`, `pk`.
- **Match:** `startMatch()`, `kickoff(team)`, `step(dt)` → `humanCtl`, `ai`, `keeper`, `movePlayer`, `separate`, `steals`, `holdLogic`, `ballFree`, `pickups`, `goal(team)`, `endMatch()` (a draw starts penalties via `pkStart(true)`).
- **Ball:** `kick()` is the single place a ball is struck; `pass()` and shots use it. `ball.owner` is the player dribbling or holding it.
- **Penalties:** `pkStart`, `pkStep` (phases: `ready → aim → kick → flight → result` when we shoot, `ready → runup → flight → result` when we keep), `resolvePK`, `pkOver` (5 each, early finish, sudden death), `pkEnd`. Goal is 3 columns × 2 rows: `zoneOf(u)` and `rowOf(v)`, with `u` from -1 to 1 across the goal and `v` from 0 (ground) to 1 (crossbar). Fake: `feint()`. Keeper lean: `pk.lean`/`pk.leanH`. Shooter tell: `pk.tell`, `pk.stut` (stutter = bluff).
- **Drawing:** `render()` draws the top-down pitch; `renderPK()` draws the behind-the-shooter penalty view, with the static stands, pitch and goal cached by `makeCrowd()`. `drawFig()` draws the large front/back-view players; `drawPlayer()` draws the small top-down ones; `drawShirt()` draws the shirt in the menu.
- **Input:** floating joystick in `#jz`, buttons `#shootB` / `#passB`, keyboard (arrows/WASD, space = shoot, X = pass, P/Esc = pause). Penalties: swipe on `#app`, fake buttons `.fk`, dive buttons `.dv` or tapping in the goal.
- **Sound:** WebAudio tones and noise in `snd` (no audio files).


## Blokkenveld (blok.html)

Block puzzle with a soccer theme, the soccer twin of Blokkenbad in `woowoo83/laneracer` (don't use the name "Block Blast" in the UI). Opened from the Blokkenveld card on the opening screen; its `‹` button and end-screen link go back to `index.html`.

- 8×8 grid on a striped pitch; blocks are glossy shirt tiles with a V collar, colors in `COL` (club blue, keeper red, yellow, white, orange, green, navy).
- Three pieces in `tray[]` (`null` = used); drag with pointer events, piece lifted 1.7 cells above the finger, ghost preview, lines that would clear highlighted in yellow. `newTray()` rerolls so at least one piece fits. Game over when nothing fits → `#over`.
- Score: +1 per cell; clearing `n` lines scores `10·n²·(1+0.5·(combo−1))`. Toasts: Mooi!/Nice! (1), Dubbel!/Double! (2), Hattrick!/Hat-trick! (3+), plus Combo xN; GOAL! when the ball goes in. Confetti in club colors.
- **Ball and goal:** `ball = {e, s, r, c}`: a 2-cell goal on edge `e` (0 top, 1 right, 2 bottom, 3 left) starting at cell `s`, and the ball on cell `r,c` in one of the goal's two lanes, 2–6 cells from it (`newBall()`). Clearing the lane line (the column for a top/bottom goal, the row for a side goal) is a goal: +50, an extra player, big cheer. Clearing the other line through the ball is a miss ("Naast!"). Either way a new ball and goal appear. A dashed line shows the way to the goal; while dragging, a piece that would score lights the ball and its lane. Ball flight animation: `bfx`. Drawing: `drawGoal`, `goalR`, `cellC`.
- **Team line-up:** strip of 11 shirts above the board (`drawStrip`): keeper #1 in red, then blue 2–11; the shirt with the player's Mini Match number has a yellow outline (if that number is not 2–11 it replaces #9). Every cleared line adds a player (`addPlayers`), a goal adds one more. 11 players = a trophy (`B.troph[player]`, shown as "x N" next to the cup), then the line-up starts again with any leftover players.
- Name, language and sound are read from Mini Match's `minimatch-v1`; the sound button writes `snd` back there. Own storage: `localStorage['blokkenveld.v1'] = {best:{[player]:score}, troph:{[player]:count}, game:{grid,tray,score,combo,ball,team}}` so a game resumes after closing. Keep both keys compatible.
- Texts live in `TXT` (`nl`, `en`).
- Testing: open `blok.html#test` to get `window.__bv` (`L()` layout, `st()` state); `localStorage` can be preset with a board to test goals.

## Hooghouden (hoog.html)

Keepy-uppy: tap the ball to keep it in the air in a floodlit stadium; the count is the score. Opened from the Hooghouden card; `‹` and the end-screen link go back to `index.html`.

- States `st`: `ready` (ball resting on the grass, hint shown), `play`, `down` (ball hit the ground, short bounce), `over` (`#over` sheet).
- `tap(x,y)`: a hit counts within `1.9 × ball radius` (generous for small fingers). Tapping lower on the ball kicks it higher (`low`), tapping to the side sends it the other way (`side`). Taps closer than 0.12 s apart are ignored.
- Difficulty grows with the count `n`: gravity `grav()` +1.2 % per touch (up to 60), apex height drops up to 12 % by 40 touches, ball radius `R()` shrinks from 9.5 % to 7.3 % of the short screen side by 50. From 15 touches a slowly changing wind (`wind`) pushes the ball sideways, shown by the yellow flag top right.
- Stars: from 5 touches a star can appear for 7 s; flying the ball through it gives +3.
- Cheers at 10, 25, 50 and 100 (`T.ms`) and every other multiple of 10.
- Name, language, sound and team name are read from `minimatch-v1`; the sound button writes `snd` back. Own storage: `localStorage['hooghouden.v1'] = {best:{[player]:count}}`.
- Texts in `TXT` (`nl`, `en`). Testing: `hoog.html#test` gives `window.__hu.st()`.
