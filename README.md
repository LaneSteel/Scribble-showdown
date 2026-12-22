# Scribble Showdown

A turn-based stick figure battle on notebook paper. Each turn you get 2 actions, normally **defend** (or move) and then **attack**, by drawing whatever you can think of: armor, walls, a helicopter to hide in, a bazooka that shoots a net, a bear that charges the other player. Bullets take a few turns to cross the page, so you can see what's coming and react.

Ways to play:
- **1 player vs computer**
- **2 to 4 players** on one device (pass it around), any mix of people and computer players
- **4 players in 2 teams** (each player picks Blue or Red)
- **Battlefield map**: every player's area gets a building, a tree, a trench to duck into and a parked helicopter to fly, in a random order

## How to play it from this folder

No install needed. Double-click `index.html` and it opens in your web browser.

To play it on a phone, or to send a link to someone, turn on **GitHub Pages** for this repository (Settings › Pages › Deploy from branch › `main` › `/ (root)`). GitHub gives you a link like `https://<your-username>.github.io/scribble-showdown/`.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The page itself: the game board (a `<canvas>`), the bottom button bar, and links to the two files below. |
| `style.css` | How the page looks: colors, fonts, buttons, the paper and desk. |
| `game.js` | All of the game: rules, physics, drawing, turns, buttons. Plain JavaScript, no libraries. |

## How the code is built

Everything happens in `game.js`, split into labeled sections (search for `/* ----------`):

| Section | What it does |
|---|---|
| **Item recipes** (top of file: `ATK`, `DEF`, `DRAFT`) | Every weapon and defense is a "recipe": a small list of settings like `damage`, `blast`, `speed`, `effect`. The Gun, Bazooka and Grenade buttons are just built-in recipes. **This is the easiest place to start changing things.** |
| **recipe cleanup and balance** (`normA`, `normD`, `guess`) | Makes sure every recipe has sensible numbers, scales down anything overpowered, and has the backup keyword guesser (for example, "net" in a description means a net). |
| **asking Claude** (`askClaude`) | Sends your drawing and description to Claude and gets a recipe back. See the note below. |
| **game setup and state** (`newGame`, `normSet`) | Player count, people vs computer, teams, map size. Teammates stand next to each other. |
| **battlefield map** (`genMap`) | Places the buildings, trees, trenches and parked helicopters. |
| **combat** and **creatures** | Damage, armor, explosions, knockback, status effects (net, fire, freeze, poison), and the animals and people that walk across the board. Shots and explosions don't hurt teammates. |
| **simulation** (`step`) | The physics. Time only runs for a moment after each turn (`sim` seconds); bullets, rockets and creatures freeze in between. |
| **turn flow** | The order of a turn: hand off › defend › attack › simulate › next player. |
| **input** and **UI** | Mouse and finger drawing, and the buttons in the bottom bar. |
| **computer player** (`botAct`, `planShot`) | The computer uses the same buttons a person would. It decides to defend or attack, "draws" its item, and aims by testing shots ahead of time. `DIFF` sets how accurate Easy, Normal and Hard are. |
| **zoom (camera)** | Zooming in while drawing: + and − buttons, mouse wheel, pinch. |
| **drawing** | Paints everything on the canvas each frame: paper, stick figures, walls, explosions, health bars. |

### Things that are easy to tweak

- **Weapon stats:** change numbers in `ATK` (for example, make the Gun do `damage:20`).
- **How tough defenses are:** the `TOUGH` table. Each entry is `[weak, normal, strong]`.
- **Creature speed:** `PACE` (how many turns to cross the board).
- **Map size:** `setWorld()` (how wide the page is for 2, 3 or 4 players).
- **Computer accuracy:** `DIFF`.
- **Starting settings:** `newGame()` sets `turns` (bullet travel), `draw` (seconds to draw) and `sim` (seconds of action after each turn).

## Important: Claude only reads drawings inside Claude

The **Draw anything** button asks Claude to look at your drawing. That only works when the game is opened as an artifact on claude.ai, because the page uses Claude's built-in `claude.use("sample")` connection.

When you open the game from this folder or from GitHub Pages, that connection isn't there, so the game automatically uses the **keyword guesser** instead. Typing "a bazooka that shoots a giant net" still gives you a net bazooka; it just reads your words, not your drawing.

For the App Store version, the plan is a small server that sends drawings to the Claude API with your own API key. (Never put an API key inside `game.js`: anyone could copy it out of the page.)

## Working on it together

1. Each person **pulls** the latest version before starting.
2. Make a change, test it by opening `index.html`, then **commit** with a short message ("make grenades bouncier").
3. **Push**. If GitHub says the other person pushed first, pull, then push again.

Most of the game lives in one file, `game.js`, so try to avoid both editing the same part at the same time. Say who's working on what.
