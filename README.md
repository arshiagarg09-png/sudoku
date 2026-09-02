
### `sudoku/README.md`

```md
# Sudoku Solver

A small, dependency-free browser application that accepts a 9×9 Sudoku puzzle and solves it using backtracking.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Defines the Sudoku grid, Reset and Calculate buttons, error area, and links to the stylesheet and solver script. |
| `style.css` | Styles the page header, 9×9 grid, 3×3 sub-grids, inputs, and buttons. |
| `sudoku.js` | Reads the puzzle, validates it, solves it with recursive backtracking, writes the solution into the grid, and resets the board. |

## Use the app

1. Open `index.html` in a modern browser.
2. Enter the known digits of a Sudoku puzzle; leave unknown cells blank.
3. Click **Calculate** to validate and solve the puzzle.
4. Click **Reset** to clear the board.

If the starting grid contains conflicting values, the app shows an error and clears the inputs.

## How the solver works

The `solver()` function builds a two-dimensional board from the inputs. `outsource()` finds an empty cell and tries digits 1–9. A digit is retained only when it is valid for its row, column, and 3×3 box; otherwise the algorithm backtracks and tries the next digit. Once every cell is filled, `blender()` copies the solution back into the page.

## Run locally

No installation is needed. Open `index.html` directly, or run:

```bash
python -m http.server 8000
