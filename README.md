# Board Game Suite | Eight Tic-Tac-Toe Variants in C++

A modular console application that uses a reusable, templated board-game framework to implement eight different games and challenge modes.

## What it implements

- Pyramid, Connect Four, 5×5, Word, Numerical, Misère, 4×4 and Ultimate Tic-Tac-Toe.
- Separate board, player and random-player implementations for each game.
- Generic Board, Player, RandomPlayer and GameManager abstractions coordinate move validation and game state.
- Menu-driven selection with human and random opponent options where implemented.

## Source layout

- [`main8games.cpp`](main8games.cpp) — Main menu and game dispatch.
- [`BoardGame_Classes.h`](BoardGame_Classes.h) — Shared template interfaces and game loop.
- [`UTTT.h`](UTTT.h) — Ultimate Tic-Tac-Toe.
- [`WTTT.h`](WTTT.h) — Word-based game.
- [`connect4.h`](connect4.h) — Four in a row.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "main8games.cpp" -o board-games
./board-games
```

## Scope and limitations

Educational C++ project. Word mode expects an external word-list file referenced by its header; it is not bundled. The included Windows executable is optional; prefer building from source.
