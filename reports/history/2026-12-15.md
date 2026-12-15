# Chess report: swed45

Generated 2026-12-15T08:34+00:00 UTC · Stockfish depth 12 · time classes: all

Games on disk: **6702** (2022-01-18 → 2026-12-15). Engine-analyzed: **2563** (2025-10-30 → 2026-12-15). Failed to parse: 0. Under 10 plies (skipped): 37.

> Thresholds below are conventions, not measurements (see `summary.json → assumptions`). Any rate on fewer than 10 observations prints as **short**.

## Record by time control

| Time class | Games | W / D / L | Score | Rating first → last (peak) |
|---|---|---|---|---|
| rapid | 6687 | 3174 / 306 / 3207 | 49.8% | 1342 → 1012 (1457) |
| daily | 14 | 4 / 0 / 10 | 28.6% | 1006 → 1002 (1178) |
| blitz | 1 | 1 / 0 / 0 | 100.0% | 1031 → 1031 (1031) |

## 1. Chaos: do scrambles pay you or them?

A position is *sharp* when the best move beats the second-best by ≥15 win-chance points (miss it and you're in trouble). Chaos index = share of positions after move 8 that are sharp.

- Median chaos index of your games: **0.07**
- Score in your most chaotic third of games: **46.6%** (n=844) vs calmest third: **50.1%** (n=844). Overall: 49.4%.
- Error rate (mistake or blunder) on sharp moves: **you 23.5%** (n=6466) vs **opponents 23.0%** (n=5991)
- Error rate on non-sharp moves: you 3.5%, opponents 3.8%
- **Chaos dividend**: -0.06 per game (opponent sharp-move errors minus yours; positive = chaos favors you)
- Score in opposite-side castling games: 47.4%; n=398
- Score in imbalanced-material games: 51.8%; n=515
- Reached a lost position (≤20% win chance) in 1745 games; saved (drew or won) 31.3%
- Opponent blunders: 2526. Times you answered one with a mistake of your own (missed punish): **834**

## 2. Precision: finishing like Fischer

- Reached a winning position (≥80% win chance) in 1611 games. Converted to a win: **69.5%**. Went on to lose: 25.5%.
- Per game: 0.96 blunders, 0.88 mistakes, 2.72 inaccuracies (opponents: 0.99 blunders)
- Average move accuracy (lichess formula, not chess.com CAPS): you 84.7, opponents 85.2

| Phase | Your moves | Your error rate | Opp error rate |
|---|---|---|---|
| opening | 30420 | 3.0% | 3.5% |
| middlegame | 54264 | 6.2% | 6.1% |
| endgame | 11818 | 3.6% | 3.4% |

## 3. Clock

- Error rate under time pressure (<10% of starting clock): **6.9%** (n=650) vs otherwise 4.9%
- Average seconds per move on sharp moves: **5.44** (n=6465) vs other moves: **6.3** (n=90002)
- Losses on time: 62 of 3217 losses (all games). Wins on time: 329.

## 4. Openings (all games; families with ≥10 games ranked)

| Color | Opening family | Games | Score | Opening-phase errors / game (analyzed) |
|---|---|---|---|---|
| white | Kings Pawn Opening | 1846 | 54.3% | 0.31 (n=602) |
| black | Kings Pawn Opening | 1382 | 49.6% | 0.34 (n=487) |
| black | Queens Pawn Opening | 532 | 41.7% | 0.45 (n=206) |
| white | Scandinavian Defense | 296 | 45.6% | 0.44 (n=109) |
| black | Bishops Opening | 278 | 47.8% | 0.4 (n=111) |
| white | Sicilian Defense | 236 | 47.7% | 0.41 (n=93) |
| white | Caro Kann Defense | 227 | 48.0% | 0.26 (n=82) |
| white | French Defense | 218 | 50.7% | 0.29 (n=83) |
| black | Vienna Game | 158 | 52.2% | 0.37 (n=57) |
| black | French Defense | 150 | 48.0% | 0.47 (n=57) |
| black | Philidor Defense | 127 | 56.7% | 0.33 (n=120) |
| white | Ruy Lopez Opening | 113 | 46.9% | 0.25 (n=106) |
| black | Center Game | 105 | 50.0% | 0.57 (n=28) |
| white | Pirc Defense | 103 | 43.2% | 0.35 (n=40) |
| black | English Opening | 81 | 49.4% | 0.42 (n=36) |

38 other families have fewer than 10 games each (in summary.json, not ranked).

## 5. Tilt (next game started within 15 min)

- After a loss: 50.3% (n=1335)
- After a win: 50.5% (n=1580)
- After a draw: 52.9% (n=139)

## 6. Your drill deck

`puzzles.csv` holds **4713** of your own mistakes/blunders with the engine's move (1519 in sharp positions; by phase {'opening': 912, 'middlegame': 3378, 'endgame': 423}). Paste a FEN into chess.com → Analysis board to drill it.

