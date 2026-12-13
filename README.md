# Cover or High Ground? 5 Heroes Across 3 Maps

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Finocchiow/makefun-cover-or-high-ground/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Finocchiow/makefun-cover-or-high-ground/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Take cover or take the high ground? A complete 3-map turn-based tactics
campaign in one static page (`game/index.html`, no network, no build step):
5 heroes (Warden, Longbow, Thornmage, Mender, Duelist) fight across a river
bridge, ruined walls, and a shrine guarded by the Ledger-Keeper boss.

- Terrain is maths you can read: thornwood cover -3 damage, high ground
  +1 range and -1 damage taken, shrine +4 HP per round, walls and river block.
- Every red/purple badge is the exact damage after cover, high ground and
  the Warden's guard — the preview and the hit use one formula.
- Abilities with cooldowns on the button: Shield Wall, Pinning Shot,
  Briar Burst 3x3 (cd 3), Mend +11, Lunge. Enemy AI hunts your weakest hero;
  a red ! marks every enemy who can reach a hero next turn.
- Turn-order strip, blue move overlay, upgrades between maps (keys 1/2/3:
  +6 HP, +2 damage, +1 move), menu/win/lose, WebAudio after first gesture.
- Mouse and keyboard: arrows + Enter, Tab next hero, M move, A attack,
  F ability, Space end turn. Deterministic `?shot=1..4` screenshot scenes.

## Run it

```sh
node serve.ts   # then open http://localhost:8080
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
