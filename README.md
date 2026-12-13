# Gomoku AI

A Python Gomoku game with a graphical interface and two search-based AI
players. Play on a 15 × 15 board: the first player to make five stones in a
row horizontally, vertically, or diagonally wins.

## Features

- Play human vs. human, human vs. MiniMax, human vs. Alpha-Beta, or AI vs. AI.
- Choose either player independently from the game setup window.
- Use a graphical board with click-to-place moves, turn status, win/draw
  notifications, reset, and return-to-menu controls.
- Load a starting position from `input.txt`, or begin with an empty board.
- Evaluate open five-cell winning lines and prioritize promising moves.
- Compare plain MiniMax with Alpha-Beta pruning. The AI limits its search to
  promising candidate moves to reduce the branching factor.
- **Depth 5:** Alpha-Beta search can be configured for depth 5 and is designed
  to work at that depth with good performance, using pruning and candidate-move
  selection. The GUI currently starts Alpha-Beta at depth 3 and MiniMax at
  depth 2.

## Requirements

- Python 3
- PyQt5

Install the GUI dependency if needed:

```bash
python -m pip install PyQt5
```

## Run

From the repository root:

```bash
python project.py
```

Select a player type for Black and White, optionally enable **Read board from
input.txt file**, then choose **Start Game**. Human players make moves by
clicking an empty intersection on the board.

## Starting positions

When loading a position, `input.txt` must be in the repository root and contain
exactly 15 rows of 15 space-separated cells. Use `X` for Black, `O` for White,
and `-` for an empty cell. The position must have a valid turn count (Black has
made either the same number of moves as White or one more), and must not
already contain a five-in-a-row or fill the board.

Example:

```text
- - - - - - - - - - - - - - -
- - - - - - - - - - - - - - -
- - - - - - - - - - - - - - -
- - - - - - - - - - - - - - -
- - - - - - - - - - - - - - -
- - - - - - - X - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - O - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
- - - - - - - - - - - - - -
```

## Implementation

The main application is in `project.py`. It contains the board rules and
heuristics, both AI players, and the PyQt5 interface. The search depth can be
set through the AI player constructors.
