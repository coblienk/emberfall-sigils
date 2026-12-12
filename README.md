# Emberfall Sigils

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![make.fun rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/coblienk/emberfall-sigils/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![make.fun reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/coblienk/emberfall-sigils/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

Entered in the make.fun bounty [Make the best roguelike deckbuilder game](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

An original roguelike deckbuilder that runs offline in a desktop browser from
static files — no build step, no network requests, no external assets (all art
is inline SVG, all sound is WebAudio).

Climb the ember-lit spire one room at a time: choose a path on a branching map
of battles, elites, campfires, merchants, treasure and mystery events; fight
with a hand of sigil cards against enemies whose next move is always
telegraphed as an intent; draft a new card after every victory; gather relics
and potions; upgrade and thin your deck; and face **The Cinder Wyrm** at the
summit.

## How to play

- Open `game/index.html` in a desktop browser (or serve the folder with any
  static file server).
- **Map:** click a glowing room to enter it.
- **Battle:** you draw 5 cards per turn and have 3 Energy. Click a card to play
  it; targeted cards then ask you to click an enemy. Read the intent badges —
  Attack / Defend / Buff / Debuff — and answer with Block, Weak and Vulnerable.
  Statuses include Strength, Poison, Thorns and Regen.
- **Keys:** `1`–`9` play cards, `E` or `Space` ends the turn, `D` views your
  deck, `Esc` cancels a target or closes a panel.
- **Deckbuilding:** 27 draftable cards across common/uncommon/rare, upgrades at
  campfires, card removal and relics/potions at the merchant, 10 relics,
  5 potions, and 4 branching mystery events. Every run's map, enemies and
  drafts are freshly generated.

## Entry layout (make.fun game bounty)

- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json` via `vendor/makefun-game.ts`
  (the kit's library, unchanged).
- `game/index.html` — the complete game.
- `screenshots/` — real renders of the game (`?shot=battle|map|reward|boss`).
- `LICENSE` — MIT.
