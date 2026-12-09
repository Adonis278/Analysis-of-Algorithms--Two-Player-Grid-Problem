# Chase the Nearest, or Chase What You Can Win?

**A heuristic comparison in a two-player competitive grid-foraging game**

Analysis of Algorithms — Course Project · Jerome _[last name]_ · December 2026

Code: <https://github.com/Adonis278/Analysis-of-Algorithms--Two-Player-Grid-Problem>

---

## 1. Research question

**Question.** In a two-player food-collection game on a grid, does a **contest-aware** agent
(one that only chases food it can reach no later than its opponent) collect more food than a
**greedy** agent that always chases the nearest food, when both play the same opponent on the
same boards?

**Motivation.** The game comes from a two-player grid problem I was given in an Akuna Capital
technical interview; the exact game is not published, so I defined a clean version of it. Chasing
the nearest item is the natural first strategy, but with a competitor on the board it can waste
moves: you walk toward food the opponent reaches first and arrive to nothing. The question is
whether a small amount of reasoning about the opponent (one extra shortest-path search per move)
turns into more food, and on which kinds of boards.

**Connection to algorithms.** Both agents are built on breadth-first search (BFS). The project
compares two decision rules built on the same graph algorithm, measures their cost (time per
move), and tests the difference with a paired experiment.

**Hypotheses.**

- **H0:** the two agents collect the same amount of food on average.
- **H1:** contest-aware collects more food.
- **H1b (secondary):** its advantage is larger on more contested boards (more food, fewer walls).

**Answer in one line.** H1 is supported (sign test p = 0.002), but the gain is small. H1b is only
partly supported: the gain is clearest on open boards and with little food, and there is no
evidence of a gain in dense mazes.

---

## 2. Problem formulation and algorithm design

### 2.1 The game

- **Board:** an N × N grid (N = 15). Each cell is open or a wall. Coordinates are (row, col) with
  (0, 0) in the top-left corner.
- **Players:** YOU (the agent being tested) and RIVAL, on different open cells.
- **Food:** a set of open cells. A player who moves onto a food cell collects it, scoring 1 point,
  and the food disappears.
- **Turns:** YOU moves first, then RIVAL. A move is one of U, D, L, R or S (stay). A move is
  illegal if it leaves the grid, enters a wall, or enters the other player's cell; an illegal move
  is treated as S.
- **End:** when no food is left, when neither player can reach any remaining food, or after 400
  turns (a safety cap; no game in the experiment reached it).
- **Outcome:** each player's food count; a win, loss or tie from YOU's point of view.

### 2.2 Assumptions

1. The RIVAL always plays the greedy policy (§2.4). It is fixed so the two agents face the same
   opponent and can be compared directly.
2. Both players see the whole board every turn.
3. Every move costs one step, so the board is an unweighted graph.
4. When a player computes distances, the other player's current cell is treated as a wall (you
   cannot move onto it). The other player will move, so these distances are estimates.
5. Ties are broken by a fixed move order (U, D, L, R), so every game is deterministic and
   repeatable.

### 2.3 Shortest paths: BFS

Because every move costs 1, BFS finds the exact shortest distance from a start cell to every
reachable cell. It also records the first move to make toward each cell.

```
BFS(board, start, blocked):
    dist[start] = 0;  first_move[start] = S;  queue = [start]
    while queue is not empty:
        cur = queue.pop_front()
        for move in [U, D, L, R]:                    # fixed order = deterministic ties
            nxt = cur + delta(move)
            if nxt already in dist: continue        # dist doubles as the visited set
            if nxt is a wall, off the grid, or in blocked: continue
            dist[nxt] = dist[cur] + 1
            first_move[nxt] = move if cur == start else first_move[cur]
            queue.push_back(nxt)
    return dist, first_move
```

The queue is first-in, first-out, so every cell at distance d leaves the queue before any cell at
distance d + 1. The first time a cell is reached is therefore along a shortest path.
`first_move` is copied from parent to child, so it says which way to step now to follow that path.

### 2.4 The two agents

The agents differ only in **which food they choose to chase**. Movement, collection and BFS are
shared.

```
GREEDY(state, me):
    dist, first = BFS(board, pos[me], blocked = {pos[opponent]})
    target = the reachable food with the smallest dist   (ties: U, D, L, R order)
    return first[target]          (or S if no food is reachable)
```

```
CONTEST_AWARE(state, me):
    my_dist,  my_first = BFS(board, pos[me],       blocked = {pos[opponent]})
    opp_dist, _        = BFS(board, pos[opponent], blocked = {pos[me]})
    winnable = { f in foods : f reachable by me and
                 (f not reachable by opponent  or  my_dist[f] <= opp_dist[f]) }
    pool   = winnable if winnable is not empty else all foods
    target = the food in pool with the smallest my_dist   (same tie rule)
    return my_first[target]       (or S if no food is reachable)
```

**The key idea.** For each food, contest-aware compares two numbers: how many steps it needs, and
how many steps the opponent needs. It only chases food where it is not slower.

- **Why `<=` and not `<`:** the agent is deciding on its own turn, so it moves first. If both
  players need 3 steps, it lands on the food on its third move, before the opponent's third move.
  A tie is a win for the player about to move.
- **Why the fallback:** if every race looks lost, the agent still heads for the nearest food
  instead of standing still. The opponent may go elsewhere and leave it.
- **Re-planning:** both agents take only one step, then recompute everything on the next turn. A
  race that looked lost can become winnable later, as in the example below.

### 2.5 Worked example

The 5 × 5 board below shows the difference. It was chosen on purpose, from a search of random
small boards, to show the mechanism clearly; it is an illustration, not evidence. No two foods
are ever tied in distance in either game, so every choice follows from the distances alone.

| Food | YOU's steps | RIVAL's steps | Race |
|---|---|---|---|
| (3,3) | **2** | 1 | lost |
| (0,3) | 3 | 4 | **won** |
| (0,4) | 4 | 3 | lost |

![Race distances on the demo board](../docs/images/demo_race.png)

- **Greedy** chases its nearest food, (3,3), steps down, and arrives one turn late. It then trails
  the rival by one step in the race to both top-row foods. **Final: 0–3.**
- **Contest-aware** sees that (3,3) is lost and heads up toward (0,3), the only food it can win.
  While the rival walks over to eat (3,3), the race to (0,4) changes from lost (4 vs 3) to won
  (3 vs 4). Contest-aware takes both top-row foods. **Final: 2–1.**

![Greedy vs contest-aware paths on the same board](../docs/images/demo_paths.png)

`python demo.py` prints this game move by move, with the race table before each move.

---

## 3. Implementation and correctness

Python 3, using only the standard library plus matplotlib for charts.

| File | Contents |
|---|---|
| `game.py` | Board, BFS, legal moves, move and collection rules, the turn loop `run_game` |
| `agents.py` | `greedy_agent`, `contest_aware_agent`; the rival is `greedy_agent` |
| `boards.py` | Random board generator with a connectivity check |
| `experiment.py` | Runs every board with both agents and writes `results.csv` |
| `analyze.py` | Summary tables, significance tests, charts |
| `demo.py` | Prints the worked example (§2.5) move by move |
| `draw_boards.py` | Draws the board pictures in this report |
| `tests/test_game.py` | 12 automated tests (§5.1) |

![An example experiment board](../docs/images/example_board.png)

**Board generation.** Each cell is a wall with probability *d*. YOU, RIVAL and *k* foods are
placed on random distinct open cells. A board is kept only if the rival and at least 90% of the
food are in the same connected open region as YOU, found by flood fill. Unreachable food is
removed. Rejected boards are redrawn with the next seed. Every board comes from a fixed seed, so
the whole experiment is repeatable.

**Correctness checks.** Besides the unit tests (§5.1), I replayed all 3,600 experiment games
from their seeds. Every replay matched the food counts stored in `results.csv`.

---

## 4. Time and space complexity

Let V = N² be the number of cells (225 for N = 15), F the number of foods left, and T the number
of turns in a game.

| Operation | Time | Space |
|---|---|---|
| BFS from one cell | O(V): each cell enters the queue at most once and checks 4 neighbours | O(V) for `dist`, `first_move` and the queue |
| Greedy, one move | 1 BFS + one pass over the food: **O(V + F)** | O(V) |
| Contest-aware, one move | 2 BFS + one pass over the food: **O(V + F)**, about 2× greedy's constant | O(V) |
| One game | O(T · (V + F)); the turn loop also runs a reachability BFS for each player every turn | O(V + F) |
| Board generation | O(V) per attempt (draw + flood fill), at most 500 attempts | O(V) |
| Whole experiment | O(B · T · (V + F)) for B boards | `results.csv` grows with B |

Because F ≤ V, both agents are O(V) = **O(N²) per move**: the same order of growth. Doubling the
side of the board roughly quadruples the cost per move for both. Contest-aware does twice the
BFS work, and the measurement matches: **0.665 ms vs 1.338 ms per move (2.01×)**. Absolute times
depend on the machine; the ratio is the meaningful number.

Why BFS rather than Dijkstra or A\*: with every step costing 1, BFS is already exact, and
Dijkstra's priority queue adds cost without changing any distance. A\* is designed for one target,
but each decision needs distances to **every** food, which one BFS gives in a single pass.

---

## 5. Testing and findings

### 5.1 Tests

`python -m pytest` runs 12 tests, all passing:

- **BFS:** distances on an open grid; a wall that forces a 10-step detour, worked out by hand;
  cells that cannot be reached.
- **Rules:** illegal moves (edge, wall, opponent) are rejected; food is collected and scored; an
  illegal move leaves the player in place.
- **Ending:** games finish and never count more food than existed; a game with unreachable food
  ends in a stalemate.
- **Agents:** a hand-built board where greedy must step R and contest-aware must step D; the
  worked example ends exactly 0–3 and 2–1.
- **Boards:** a generated board is connected (rival and all food reachable); 20 random games
  finish correctly for both agents.

### 5.2 Experiment design

- **Conditions:** wall density *d* ∈ {10%, 25%, 40%} × food count *k* ∈ {5, 15, 30}.
- **Boards:** 200 valid boards per condition, so 1,800 boards.
- **Paired design:** every board is played twice, once with each agent, against the same rival
  from the same start. A difference between the two games on a board can only come from the
  agent, not from the luck of the map. 1,800 boards × 2 agents = **3,600 games**.
- **Measures:** food collected, win/tie/loss against the rival, and average time per decision.
- **Statistics:** a two-sided sign test on the boards where the two agents collected different
  amounts of food, and a bootstrap 95% confidence interval (2,000 resamples, fixed seed) for the
  mean food difference over all 1,800 boards.

### 5.3 Results

| Agent | Win rate vs rival | Mean food | ms per move |
|---|---|---|---|
| greedy | 0.499 | 8.28 | 0.665 |
| contest-aware | 0.511 | 8.33 | 1.338 |

**What happened on each board** (found by replaying both games and comparing their move lists):

| On the board… | Boards | Share |
|---|---|---|
| Both agents made exactly the same moves | 1,212 | 67.3% |
| Different moves, but the same amount of food | 321 | 17.8% |
| Contest-aware collected **more** food | 159 | 8.8% |
| Contest-aware collected **less** food | 108 | 6.0% |

**Is the difference real?**

- On the 267 boards where the food counts differ, contest-aware did better 159 times and worse
  108 times. If the two agents were equally good, each of these boards would be a coin flip. The
  sign test gives **z = 3.06, p = 0.002**.
- Mean food difference: **+0.055 per game**, bootstrap 95% CI **[+0.009, +0.103]**. The interval
  excludes zero.
- **Win rate:** 1.2 percentage points higher, but **not significant.** On boards where the game
  result differed, contest-aware won 70 boards that greedy did not, and greedy won 49 boards that
  contest-aware did not (exact sign test p = 0.066). The supported claim is about food, not wins.

**By condition** (boards where contest-aware got more / less food; exact two-sided sign test per
row, not corrected for six comparisons):

| Condition | More | Less | p | Mean food gain |
|---|---|---|---|---|
| 5 food | 38 | 13 | 0.001 | +0.043 |
| 15 food | 45 | 35 | 0.31 | +0.035 |
| 30 food | 76 | 60 | 0.20 | +0.087 |
| 10% walls | 84 | 50 | 0.004 | +0.155 |
| 25% walls | 57 | 32 | 0.011 | +0.090 |
| 40% walls | 18 | 26 | 0.29 | −0.080 |

![Boards where the two agents ended differently](../docs/images/decisive_boards.png)

With a Bonferroni correction for the six rows (threshold 0.05 / 6 ≈ 0.008), the 5-food and
10%-wall results remain significant; 25% walls does not.

### 5.4 Interpretation: how the results answer the question

1. **Yes, contest-aware collects more food,** and the difference is unlikely to be chance
   (p = 0.002). H0 is rejected.
2. **The gain is small because the agents usually agree.** On 67% of boards they made identical
   moves, because the nearest food was also a winnable one. Contest-aware can only help when the
   nearest food is a race it would lose.
3. **The gain is clearest on open boards.** With 10% walls it did better on 84 boards and worse
   on 50. Open boards have more alternative paths, so skipping a lost race costs little.
4. **No evidence of a gain in dense mazes.** With 40% walls it was worse more often (26 vs 18),
   but not significantly. A likely reason is that in narrow corridors skipping a food means a long
   detour, and the opponent blocks paths that BFS treats as a fixed wall. I did not test this
   explanation.
5. **H1b is only partly supported.** More food did not give a clearer advantage: the only
   significant food level is 5 foods, the least contested one.
6. **Why it sometimes loses (108 boards).** Contest-aware looks at one race at a time. Skipping a
   food can send it on a worse overall route, and the rival may never have gone for that food.

### 5.5 Limitations

- One fixed, known, greedy opponent. A smarter opponent could change the result.
- Distances treat the other player as a fixed wall, but they move.
- One board size (15 × 15) and one tie-break order.
- Both agents look one decision ahead; neither plans a full route.
- The worked example (§2.5) was selected to illustrate the mechanism. Only the 3,600-game
  experiment is evidence.

### 5.6 Future work

- **Look-ahead.** Because the rival is deterministic, an agent can simulate the rest of the game
  for each candidate target and choose the best. An early prototype, not part of the submitted
  code, won about 83% of 180 test boards, but took about 43 ms per move instead of about 1 ms. It
  depends on knowing the rival's exact strategy.
- **Moving food.** If food moved on a known schedule, the race would compare the earliest time
  each player can intercept a food, instead of the distance to its current cell.
- **Other opponents and sizes.** A contest-aware rival (a mirror match), and other board sizes.

---

## 6. Conclusion

Comparing the opponent's BFS distance with your own, and chasing only food you can reach first,
collects significantly more food than chasing the nearest food (159 vs 108 decisive boards,
p = 0.002). It costs one extra BFS per move: twice the constant, the same O(N²) order. The effect
is small, because on most boards both rules pick the same food. It is clearest on open boards,
and there is no evidence that it helps in dense mazes. The main limits are the single fixed
greedy opponent and the one-step-at-a-time decisions. Searching ahead is the natural next step.

---

## Appendix: reproducing the results

```
pip install -r requirements.txt
python -m pytest          # 12 tests
python demo.py            # the worked example, move by move
python experiment.py      # 3,600 games -> results.csv (several minutes)
python analyze.py         # tables, significance tests, charts -> figures/
python draw_boards.py     # board pictures -> docs/images/
```

Board seeds are fixed, so food counts reproduce exactly; timings vary by machine. The
"same moves" counts in §5.3 and the per-condition p-values came from a one-off replay and an
exact sign test on `results.csv`; they are not printed by `analyze.py`.
