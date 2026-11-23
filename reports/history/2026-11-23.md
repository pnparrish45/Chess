# Chess report: swed45

Generated 2026-11-23T22:46+00:00 UTC · Stockfish depth 12 · time classes: all

Games on disk: **6469** (2022-01-18 → 2026-11-23). Engine-analyzed: **1972** (2026-01-09 → 2026-11-23). Failed to parse: 0. Under 10 plies (skipped): 28.

> Thresholds below are conventions, not measurements (see `summary.json → assumptions`). Any rate on fewer than 10 observations prints as **short**.

## Record by time control

| Time class | Games | W / D / L | Score | Rating first → last (peak) |
|---|---|---|---|---|
| rapid | 6454 | 3059 / 293 / 3102 | 49.7% | 1342 → 919 (1457) |
| daily | 14 | 4 / 0 / 10 | 28.6% | 1006 → 1002 (1178) |
| blitz | 1 | 1 / 0 / 0 | 100.0% | 1031 → 1031 (1031) |

## 1. Chaos: do scrambles pay you or them?

A position is *sharp* when the best move beats the second-best by ≥15 win-chance points (miss it and you're in trouble). Chaos index = share of positions after move 8 that are sharp.

- Median chaos index of your games: **0.07**
- Score in your most chaotic third of games: **46.2%** (n=650) vs calmest third: **50.9%** (n=650). Overall: 49.1%.
- Error rate (mistake or blunder) on sharp moves: **you 24.0%** (n=4981) vs **opponents 22.5%** (n=4601)
- Error rate on non-sharp moves: you 3.5%, opponents 3.8%
- **Chaos dividend**: -0.08 per game (opponent sharp-move errors minus yours; positive = chaos favors you)
- Score in opposite-side castling games: 45.6%; n=297
- Score in imbalanced-material games: 52.8%; n=393
- Reached a lost position (≤20% win chance) in 1330 games; saved (drew or won) 30.2%
- Opponent blunders: 1929. Times you answered one with a mistake of your own (missed punish): **649**

## 2. Precision: finishing like Fischer

- Reached a winning position (≥80% win chance) in 1237 games. Converted to a win: **69.7%**. Went on to lose: 25.4%.
- Per game: 0.97 blunders, 0.87 mistakes, 2.65 inaccuracies (opponents: 0.98 blunders)
- Average move accuracy (lichess formula, not chess.com CAPS): you 84.7, opponents 85.3

| Phase | Your moves | Your error rate | Opp error rate |
|---|---|---|---|
| opening | 23402 | 3.0% | 3.6% |
| middlegame | 41882 | 6.2% | 6.0% |
| endgame | 8648 | 3.6% | 3.4% |

## 3. Clock

- Error rate under time pressure (<10% of starting clock): **7.6%** (n=500) vs otherwise 4.9%
- Average seconds per move on sharp moves: **5.44** (n=4981) vs other moves: **6.22** (n=68951)
- Losses on time: 59 of 3112 losses (all games). Wins on time: 319.

## 4. Openings (all games; families with ≥10 games ranked)

| Color | Opening family | Games | Score | Opening-phase errors / game (analyzed) |
|---|---|---|---|---|
| white | Kings Pawn Opening | 1832 | 54.4% | 0.3 (n=478) |
| black | Kings Pawn Opening | 1371 | 49.7% | 0.36 (n=394) |
| black | Queens Pawn Opening | 506 | 41.6% | 0.46 (n=145) |
| white | Scandinavian Defense | 283 | 45.2% | 0.45 (n=77) |
| black | Bishops Opening | 273 | 47.6% | 0.39 (n=89) |
| white | Sicilian Defense | 227 | 47.8% | 0.49 (n=65) |
| white | Caro Kann Defense | 221 | 47.7% | 0.24 (n=67) |
| white | French Defense | 214 | 50.2% | 0.3 (n=73) |
| black | Vienna Game | 152 | 51.6% | 0.43 (n=47) |
| black | French Defense | 149 | 48.3% | 0.51 (n=43) |
| black | Center Game | 104 | 50.5% | 0.62 (n=16) |
| white | Pirc Defense | 102 | 43.1% | 0.35 (n=34) |
| black | Philidor Defense | 89 | 59.6% | 0.27 (n=81) |
| black | English Opening | 79 | 48.1% | 0.48 (n=31) |
| black | Van t Kruijs Opening | 73 | 42.5% | 0.53 (n=17) |

39 other families have fewer than 10 games each (in summary.json, not ranked).

## 5. Tilt (next game started within 15 min)

- After a loss: 49.8% (n=1264)
- After a win: 50.6% (n=1494)
- After a draw: 53.1% (n=129)

## 6. Your drill deck

`puzzles.csv` holds **3619** of your own mistakes/blunders with the engine's move (1196 in sharp positions; by phase {'opening': 712, 'middlegame': 2598, 'endgame': 309}). Paste a FEN into chess.com → Analysis board to drill it.

