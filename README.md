# ChessForge

a chess engine written from scratch in pure Python. no Stockfish, no python-chess, no `pip install`, just rules, search and a lot of tests

**[writeup](https://sheheryar.xyz/chessforge/)** · [Lichess bot: @ChessForge_Bot](https://lichess.org/@/ChessForge_Bot) · [architecture docs](docs/ARCHITECTURE.md) · [all my projects](https://sheheryar.xyz/projects)

<img src="assets/demo.gif" width="700" alt="ChessForge playing a game in the terminal">

*ChessForge in the terminal*

## What is it?

every rule, every search trick and every evaluation term is written by hand in Python: full FIDE legality, a real alpha-beta search, a handcrafted evaluator, a [UCI](https://www.chessprogramming.org/UCI) interface so it plugs into chess GUIs, and a research side for running tournaments and experiments on the engine itself.

```mermaid
flowchart LR
  F["FEN / position"] --> MG["legal move gen<br/>(pseudo-legal + king safety)"]
  MG --> S["PVS alpha-beta<br/>iterative deepening"]
  S --> Q["quiescence search"]
  S <--> TT["transposition table<br/>(Zobrist keys)"]
  Q --> E["evaluation"]
  S --> U["UCI / CLI"]
```

## Features

| part | what it does |
|---|---|
| **full FIDE rules** | castling, en passant, promotion, checkmate, stalemate, threefold repetition, the 50-move rule |
| **legal move gen** | pseudo-legal moves + a king safety filter, so pins and discovered checks just work |
| **[Zobrist hashing](https://www.chessprogramming.org/Zobrist_Hashing)** | immutable positions with deterministic repetition keys |
| **[PVS](https://www.chessprogramming.org/Principal_Variation_Search) search** | aspiration windows, iterative deepening, and counters for everything |
| **pruning** | null-move pruning, late move reductions, check extensions, SEE-assisted move ordering, killer and history heuristics |
| **evaluation** | material + piece-square tables, mobility, bishop pair, pawn structure, passed pawns, rooks on open files, outposts, king tropism, king safety, space, tempo, endgame opposition and fortress scaling |
| **transposition table** | exact / lower / upper bound entries |
| **research platform** | tournaments, ablations, Elo estimates, [SPRT](https://www.chessprogramming.org/Sequential_Probability_Ratio_Test), parameter sweeps |
| **ML tooling** | self-play data, sparse features, a quantized evaluator |
| **visualization** | attack maps, PV reports, evaluation heatmaps |
| **CLI** | human vs human, human vs engine, engine vs engine |
| **UCI** | drop it into [Arena](http://www.playwitharena.de/), [Cute Chess](https://github.com/cutechess/cutechess) and friends |
| **[perft](https://www.chessprogramming.org/Perft) checked** | move gen matches the known node counts |

<img src="assets/eval-heatmap.png" width="520" alt="Heatmap over a chessboard after 1. e4 e5 2. Nf3 Nc6, showing how much moving to each square changes White's static evaluation. Nxe5 scores +164, Nc3 +45, d4 +29">

*the evaluation heatmap from [`visualization.py`](chessforge/visualization.py) after 1. e4 e5 2. Nf3 Nc6. the static eval loves Nxe5 (+164) cuz it grabs a pawn and doesnt look one move ahead to Nxe5 back. thats what the search is for*

## Running it

needs Python 3.10+. nothing to install.

```bash
git clone https://github.com/hexa3/chessforge.git
cd chessforge

# u vs the engine
python -m chessforge.cli --mode human-ai --human-color white --depth 3 --time 2

# two humans, one board
python -m chessforge.cli --mode human-human

# watch it play itself
python -m chessforge.cli --mode ai-ai --depth 2 --time 1 --max-plies 80
python examples/ai_vs_ai.py --depth 2 --time 0.5 --max-plies 40
```

inside a game:

| command | what it does |
|---|---|
| `e2e4` | play a move (promotions are `e7e8q`, `e7e8n`, `e7e8r`, `e7e8b`) |
| `legal` | list every legal move |
| `fen` / `board` | print the position |
| `eval` | the static evaluation |
| `perft N` / `divide N` | count positions at depth N |
| `undo` | take back one ply |
| `quit` | leave |

<img src="assets/features-board.png" width="700" alt="The CLI command list and a FEN being printed in the terminal">

### UCI

```bash
python -m chessforge.uci
```

```text
uci
isready
position startpos moves e2e4 e7e5
go depth 4
quit
```

<img src="assets/uci-protocol.png" width="700" alt="The UCI handshake and a search trace in a terminal">

## How it works

**the board** is a 64-square array, `a1 = 0` to `h8 = 63`. pieces are signed numbers: positive for white, negative for black, and the size is the piece type (P=1, N=2, B=3, R=4, Q=5, K=6).

**move gen** makes every pseudo-legal move, plays it on a throwaway copy, and throws it out if the king is attacked. that one check covers pins, en passant discovered checks, walking into check, and castling through attacked squares. attack tables for pawns, knights and kings are precomputed in [`attacks.py`](chessforge/attacks.py).

**positions are immutable**: every move returns a new `Position`. inside the legality filter it uses a cheaper transient copy, so the hot path doesnt make a ton of objects.

| file | what it is |
|---|---|
| [`core.py`](chessforge/core.py) | FEN, rules, legal moves, state transitions, perft |
| [`search.py`](chessforge/search.py) | PVS, quiescence, pruning, the TT, instrumentation |
| [`evaluation.py`](chessforge/evaluation.py) | the evaluator |
| [`attacks.py`](chessforge/attacks.py), [`bitboards.py`](chessforge/bitboards.py) | attack geometry and bitboard views |
| [`benchmark.py`](chessforge/benchmark.py) | reproducible perft / search / eval benchmarks |
| [`experiments.py`](chessforge/experiments.py), [`research.py`](chessforge/research.py) | tournaments, ablations, Elo, SPRT, sweeps |
| [`ml.py`](chessforge/ml.py) | self-play data, sparse features, quantized evaluator |
| [`visualization.py`](chessforge/visualization.py) | attack maps, PV reports, heatmaps |
| [`cli.py`](chessforge/cli.py), [`uci.py`](chessforge/uci.py) | the two ways to talk to it |

more in [ARCHITECTURE.md](docs/ARCHITECTURE.md), [SEARCH.md](docs/SEARCH.md), [EVALUATION.md](docs/EVALUATION.md) and [RESEARCH_PLATFORM.md](docs/RESEARCH_PLATFORM.md).

## Tests

```bash
python -m unittest discover -s tests -v
```

```text
Ran 40 tests in 3.329s

OK
```

the perft counts it checks against:

| position | depth 1 | depth 2 | depth 3 |
|---|---|---|---|
| starting position | 20 | 400 | 8,902 |
| [Kiwipete](https://www.chessprogramming.org/Perft_Results#Position_2) | 48 | 2,039 | 97,862 |
| en passant / endgame | 14 | 191 | 2,812 |

plus rule tests for castling edge cases, en passant discovered checks, all four promotions, mate and stalemate, threefold repetition, the 50-move rule, and the search only ever returning legal moves.

## Benchmarks

```bash
python -m chessforge.benchmark --repeats 1 --eval-iterations 20
python -m chessforge.research --depths 1,2 --max-plies 8
```

<img src="assets/benchmark-chart.png" width="900" alt="Bar charts comparing baseline and post-evolution search on four positions: nodes searched and nodes per second">

*from [`benchmarks/baseline.csv`](benchmarks/baseline.csv) and [`benchmarks/post_evolution.csv`](benchmarks/post_evolution.csv). after the evaluation got smarter, the search needs way fewer nodes on the start position and the endgame, but each node is slower cuz theres more to evaluate. on Kiwipete and the tactical position it searches more. pure Python is not fast, its a few hundred nodes a second*

## To be implemented

- an NNUE evaluator instead of the handcrafted one
- an opening book (polyglot) and endgame tablebases (Syzygy)
- bitboard move generation, for speed
- proper time management for tournament play
- a web board

## License

[MIT](LICENSE)

## Contact

if u have any questions (or beat it) [email me](mailto:hello@sheheryar.xyz) or open an issue :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/chessforge)
