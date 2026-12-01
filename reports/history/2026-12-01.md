# Chess report: swed45

Generated 2026-12-01T00:07+00:00 UTC · Stockfish depth 12 · time classes: all

Games on disk: **6539** (2022-01-18 → 2026-11-30). Engine-analyzed: **2169** (2025-12-27 → 2026-11-30). Failed to parse: 0. Under 10 plies (skipped): 31.

> Thresholds below are conventions, not measurements (see `summary.json → assumptions`). Any rate on fewer than 10 observations prints as **short**.

## Record by time control

| Time class | Games | W / D / L | Score | Rating first → last (peak) |
|---|---|---|---|---|
| rapid | 6524 | 3093 / 299 / 3132 | 49.7% | 1342 → 949 (1457) |
| daily | 14 | 4 / 0 / 10 | 28.6% | 1006 → 1002 (1178) |
| blitz | 1 | 1 / 0 / 0 | 100.0% | 1031 → 1031 (1031) |

## 1. Chaos: do scrambles pay you or them?

A position is *sharp* when the best move beats the second-best by ≥15 win-chance points (miss it and you're in trouble). Chaos index = share of positions after move 8 that are sharp.

- Median chaos index of your games: **0.07**
- Score in your most chaotic third of games: **47.4%** (n=715) vs calmest third: **49.9%** (n=715). Overall: 49.2%.
- Error rate (mistake or blunder) on sharp moves: **you 24.1%** (n=5497) vs **opponents 22.8%** (n=5064)
- Error rate on non-sharp moves: you 3.5%, opponents 3.8%
- **Chaos dividend**: -0.08 per game (opponent sharp-move errors minus yours; positive = chaos favors you)
- Score in opposite-side castling games: 46.2%; n=327
- Score in imbalanced-material games: 53.0%; n=439
- Reached a lost position (≤20% win chance) in 1472 games; saved (drew or won) 30.7%
- Opponent blunders: 2151. Times you answered one with a mistake of your own (missed punish): **727**

## 2. Precision: finishing like Fischer

- Reached a winning position (≥80% win chance) in 1363 games. Converted to a win: **69.5%**. Went on to lose: 25.4%.
- Per game: 0.97 blunders, 0.88 mistakes, 2.68 inaccuracies (opponents: 0.99 blunders)
- Average move accuracy (lichess formula, not chess.com CAPS): you 84.6, opponents 85.2

| Phase | Your moves | Your error rate | Opp error rate |
|---|---|---|---|
| opening | 25740 | 3.0% | 3.6% |
| middlegame | 46103 | 6.3% | 6.1% |
| endgame | 9643 | 3.6% | 3.4% |

## 3. Clock

- Error rate under time pressure (<10% of starting clock): **7.5%** (n=570) vs otherwise 4.9%
- Average seconds per move on sharp moves: **5.46** (n=5496) vs other moves: **6.25** (n=75955)
- Losses on time: 59 of 3142 losses (all games). Wins on time: 323.

## 4. Openings (all games; families with ≥10 games ranked)

| Color | Opening family | Games | Score | Opening-phase errors / game (analyzed) |
|---|---|---|---|---|
| white | Kings Pawn Opening | 1836 | 54.4% | 0.3 (n=514) |
| black | Kings Pawn Opening | 1377 | 49.7% | 0.36 (n=426) |
| black | Queens Pawn Opening | 513 | 41.9% | 0.44 (n=167) |
| white | Scandinavian Defense | 284 | 45.1% | 0.45 (n=88) |
| black | Bishops Opening | 275 | 48.0% | 0.41 (n=103) |
| white | Sicilian Defense | 231 | 47.8% | 0.45 (n=76) |
| white | Caro Kann Defense | 224 | 48.0% | 0.26 (n=77) |
| white | French Defense | 214 | 50.2% | 0.29 (n=76) |
| black | Vienna Game | 155 | 51.9% | 0.39 (n=51) |
| black | French Defense | 149 | 48.3% | 0.51 (n=45) |
| black | Center Game | 105 | 50.0% | 0.56 (n=18) |
| white | Pirc Defense | 102 | 43.1% | 0.34 (n=35) |
| black | Philidor Defense | 98 | 57.7% | 0.28 (n=90) |
| white | Ruy Lopez Opening | 85 | 45.3% | 0.27 (n=78) |
| black | English Opening | 80 | 48.8% | 0.45 (n=33) |

39 other families have fewer than 10 games each (in summary.json, not ranked).

## 5. Tilt (next game started within 15 min)

- After a loss: 49.9% (n=1284)
- After a win: 50.7% (n=1518)
- After a draw: 52.3% (n=133)

## 6. Your drill deck

`puzzles.csv` holds **4022** of your own mistakes/blunders with the engine's move (1326 in sharp positions; by phase {'opening': 784, 'middlegame': 2889, 'endgame': 349}). Paste a FEN into chess.com → Analysis board to drill it.

