# Chess report: swed45

Generated 2026-12-08T00:41+00:00 UTC · Stockfish depth 12 · time classes: all

Games on disk: **6612** (2022-01-18 → 2026-12-07). Engine-analyzed: **2368** (2025-12-08 → 2026-12-07). Failed to parse: 0. Under 10 plies (skipped): 32.

> Thresholds below are conventions, not measurements (see `summary.json → assumptions`). Any rate on fewer than 10 observations prints as **short**.

## Record by time control

| Time class | Games | W / D / L | Score | Rating first → last (peak) |
|---|---|---|---|---|
| rapid | 6597 | 3128 / 303 / 3166 | 49.7% | 1342 → 965 (1457) |
| daily | 14 | 4 / 0 / 10 | 28.6% | 1006 → 1002 (1178) |
| blitz | 1 | 1 / 0 / 0 | 100.0% | 1031 → 1031 (1031) |

## 1. Chaos: do scrambles pay you or them?

A position is *sharp* when the best move beats the second-best by ≥15 win-chance points (miss it and you're in trouble). Chaos index = share of positions after move 8 that are sharp.

- Median chaos index of your games: **0.07**
- Score in your most chaotic third of games: **46.7%** (n=781) vs calmest third: **49.9%** (n=781). Overall: 49.5%.
- Error rate (mistake or blunder) on sharp moves: **you 23.8%** (n=6044) vs **opponents 22.8%** (n=5552)
- Error rate on non-sharp moves: you 3.5%, opponents 3.8%
- **Chaos dividend**: -0.07 per game (opponent sharp-move errors minus yours; positive = chaos favors you)
- Score in opposite-side castling games: 46.0%; n=363
- Score in imbalanced-material games: 52.0%; n=474
- Reached a lost position (≤20% win chance) in 1606 games; saved (drew or won) 31.1%
- Opponent blunders: 2351. Times you answered one with a mistake of your own (missed punish): **784**

## 2. Precision: finishing like Fischer

- Reached a winning position (≥80% win chance) in 1490 games. Converted to a win: **69.5%**. Went on to lose: 25.4%.
- Per game: 0.97 blunders, 0.87 mistakes, 2.7 inaccuracies (opponents: 0.99 blunders)
- Average move accuracy (lichess formula, not chess.com CAPS): you 84.7, opponents 85.2

| Phase | Your moves | Your error rate | Opp error rate |
|---|---|---|---|
| opening | 28114 | 3.0% | 3.5% |
| middlegame | 50273 | 6.2% | 6.1% |
| endgame | 10830 | 3.7% | 3.5% |

## 3. Clock

- Error rate under time pressure (<10% of starting clock): **7.3%** (n=601) vs otherwise 4.9%
- Average seconds per move on sharp moves: **5.43** (n=6043) vs other moves: **6.27** (n=83139)
- Losses on time: 61 of 3176 losses (all games). Wins on time: 326.

## 4. Openings (all games; families with ≥10 games ranked)

| Color | Opening family | Games | Score | Opening-phase errors / game (analyzed) |
|---|---|---|---|---|
| white | Kings Pawn Opening | 1839 | 54.4% | 0.31 (n=562) |
| black | Kings Pawn Opening | 1379 | 49.7% | 0.34 (n=459) |
| black | Queens Pawn Opening | 526 | 41.8% | 0.43 (n=193) |
| white | Scandinavian Defense | 289 | 45.0% | 0.43 (n=99) |
| black | Bishops Opening | 277 | 48.0% | 0.41 (n=107) |
| white | Sicilian Defense | 233 | 47.9% | 0.44 (n=82) |
| white | Caro Kann Defense | 227 | 48.0% | 0.26 (n=80) |
| white | French Defense | 218 | 50.7% | 0.29 (n=82) |
| black | Vienna Game | 155 | 51.9% | 0.39 (n=51) |
| black | French Defense | 149 | 48.3% | 0.51 (n=51) |
| black | Philidor Defense | 112 | 56.7% | 0.31 (n=105) |
| black | Center Game | 105 | 50.0% | 0.64 (n=25) |
| white | Pirc Defense | 102 | 43.1% | 0.33 (n=36) |
| white | Ruy Lopez Opening | 98 | 44.4% | 0.25 (n=91) |
| black | English Opening | 80 | 48.8% | 0.44 (n=34) |

38 other families have fewer than 10 games each (in summary.json, not ranked).

## 5. Tilt (next game started within 15 min)

- After a loss: 50.1% (n=1309)
- After a win: 50.6% (n=1544)
- After a draw: 52.9% (n=137)

## 6. Your drill deck

`puzzles.csv` holds **4366** of your own mistakes/blunders with the engine's move (1440 in sharp positions; by phase {'opening': 850, 'middlegame': 3119, 'endgame': 397}). Paste a FEN into chess.com → Analysis board to drill it.

