scarlettabbott • Pitch Quest
============================

A tiny replayable browser game for EX/IC folks to practice good pitch habits.
Players start with 100 health and face **3 randomized scenarios** drawn from a wider pool.
Each choice either keeps their health the same or reduces it (-5 meh, -10 bad, -20/-30 really bad).
Finish with health > 0 to win. Hit 0 and you lose.

How to run
----------
1) Open `index.html` locally in your browser — or
2) Upload the folder to a new GitHub repo and enable GitHub Pages (`Settings -> Pages -> Deploy from branch`).

Files
-----
- index.html – markup
- style.css – styles (light/dark, responsive)
- script.js – game logic + scenario bank
- assets/favicon.png – beige tile with a red disc
- assets/heart.svg – used in the health bar

Customize
---------
- Add/edit scenarios in `script.js` under `SCENARIO_BANK`.
- Tweak brand colors in `style.css` `:root` variables.
- You can increase rounds by changing `ROUNDS_TO_PLAY` in `script.js` (default 3).

Keyboard shortcuts
------------------
- 1/2/3/4 to choose an option
- R to restart after a win/lose
- D to toggle dark mode

License
-------
MIT — do whatever, attribution appreciated.