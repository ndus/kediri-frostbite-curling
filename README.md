# Kediri Frostbite Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/ndus/kediri-frostbite-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/ndus/kediri-frostbite-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original browser curling game built for the make.fun "Make the best curling game" bounty
(best-curling-game-20261228-2125). Team: Kediri Frostbite.

You (red) vs the CPU (blue): 4 stones each per end, 3 ends, hammer to the loser of each end.
Drag back from your stone and release to throw (slingshot aim with a predicted curl path),
A/D or arrow keys set the curl, hold Space to sweep — sweeping cuts friction and keeps the
stone straighter, with a brush and ice trail on screen. Real stone physics: friction, curl
that bites as the stone slows, elastic stone-on-stone collisions and takeouts, hog-line and
back-line removal, and proper curling scoring (only the team closest to the button scores,
one point per stone closer than the opponent's best). The CPU draws to the button and plays
takeouts against your counting stones. WebAudio sound effects, no audio files.

## Run
Static files, no build step, no network: open `game/index.html`, or serve the repo root:

    node serve.ts        # then http://localhost:8080

`main.ts` hands the entry in: it copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored make.fun library.
