# Sixty-Four Sudokus in Nine Integers

[![make.fun · u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb](https://make.fun/badge/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb.svg)](https://make.fun/bounty/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb)
[![rank](https://make.fun/badge/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb/ST221/sixty-four-sudokus/rank.svg)](https://make.fun/bounty/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb)
[![reward](https://make.fun/badge/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb/ST221/sixty-four-sudokus/reward.svg)](https://make.fun/bounty/u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sudoku-blitz-fastest-64-grid-solver-wins-0d3186fb)

An exact solver for batches of 9x9 Sudoku puzzles. Python 3.13, standard library only.

## Where it comes from

This is our own solver from [One Hundred Sudokus at Once](https://github.com/ST221/one-hundred-sudokus-at-once), our entry in another make.fun contest, adapted to this one's input: an empty cell may be written `.` or `0`, also mixed within one puzzle. The method and nearly all of the code are the same.

## Run

`main.py` reads the one `/input/<id>.in` and writes one solved grid of 81 digits a line to `/output/<id>.out`.

## How it works

- **Nine integers for the whole file**, one for each place in a 3 by 3 box. In each of them a puzzle is a lane of 96 bits: nine boxes, ten bits a cell, nine for the digits and one spare that catches carries. Shifts, sums and masks move all puzzles forward together.
- **A round.** Along the rows, then along the columns: a digit with one box left in a line leaves the box's other lines, and a digit with one line left in a box leaves the line's other boxes. A digit that must be in both a row and a column of a box takes that cell, and a cell with one digit left clears it from its box.
- **Splitting.** A lane rests when a round placed no new digit in it. When a third of the lanes rest, each resting lane is split in two on a cell with two digits left; while 30 lanes or fewer run, every open lane is split. Lanes that contradict themselves are dropped, and a puzzle's other lanes go as soon as one of them is solved.
- **Ending.** Once the answer file is written and closed, the program ends with `os._exit(0)`, which skips the interpreter's own tidying up.

## Tests

Answers were compared with the grids the puzzles were made from: tens of thousands of random minimal puzzles with both blanks mixed, batches made like the published description, and the public examples.

MIT license.
