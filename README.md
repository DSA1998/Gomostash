# GOMOSTASH

Freestyle 15×15 gomoku engine for Piskvork / Gomocup managers.
Single-threaded alpha-beta. Search skeleton and transposition table ported from [Stash](https://github.com/mhouppin/stash-bot); gomoku parts written from scratch.

## Strength

**≈ 2120 Elo** (v0.13.0, 95% CI 2090–2150)

- Opponent: Yixin 2018, rated 2175 (Gomocup 2026, freestyle 15×15)
- 576 games: 36 Gomocup openings × 8 symmetries, both colours
- 2 s per move, 30 s per game, much shorter than Gomocup's time control, so the exact Elo at tournament time control still needs to be confirmed

## Features

- **Board**: incremental pattern board (16-bit line keys → pattern tables)
- **Search**: PVS, iterative deepening, TT, forced four replies, open-three defence filter, four-only quiescence, move-count pruning, LMR
- **Move ordering**: TT move, pattern values, killers, history
- **Eval**: hand-crafted pattern values + 3-3 bonus + tempo
- **Time**: `timeout_turn` / `timeout_match` / `time_left`, 100 ms margin

## Limits

15×15 only · freestyle only (`INFO rule` ignored) · 1 thread · no pondering (Gomocup rules: one CPU core per engine, no pondering)

## Usage

Load `pbrain-gomostash-x86-64-v3.exe` in Piskvork. If your CPU has no AVX2, use `pbrain-gomostash-x86-64-v2.exe`. Keep the `pbrain-` prefix.

`bench 11` prints `nodes 1523575 sig a35d29c0714a77ea` on every build.

## Building

Install GCC from MSYS2 (UCRT64), then run `powershell -File build.ps1`. Both builds go to `bin\`.

| Build | CPUs |
|---|---|
| x86-64-v3 | AVX2 + BMI2 (Haswell, Zen and newer) |
| x86-64-v2 | SSE4.2 + POPCNT |

## Credits

[Stash](https://github.com/mhouppin/stash-bot) by Morgan Houppin · [Gomocup](https://gomocup.org/)

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

<sub>supported by Claude
