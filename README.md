# Sudoku

A Windows console Sudoku game and puzzle solver written in C. Play a randomly generated puzzle, adjust the difficulty, switch themes, or enter a puzzle into the solver.

## Features

- Randomly generated 9 x 9 Sudoku puzzles
- Adjustable number of hidden cells
- Mouse and keyboard controls
- Built-in puzzle solver using backtracking
- Dark and light console themes
- Standalone `launcher.exe` for opening the game in the classic Windows console

## Screenshots

### Main menu

| Dark theme | Light theme |
| --- | --- |
| ![Dark theme menu](screenshots/Menu.png) | ![Light theme menu](screenshots/Light_mode_menu.png) |

### Playing

| Puzzle in progress | Puzzle with a selected cell |
| --- | --- |
| ![Playing Sudoku](screenshots/light_mode_play.png) | ![Selected Sudoku cell](screenshots/play_mouse_shown.png) |

### Solver

| Enter a puzzle | Solved puzzle |
| --- | --- |
| ![Solver interface](screenshots/light_mode_solver.png) | ![Solved puzzle](screenshots/Solver_solved.png) |

## Requirements

- Windows
- A C compiler compatible with the Windows API
- Windows SDK headers and libraries
- `gcc` with Windows support for the included batch file

The easiest way to obtain a compatible Windows C toolchain is to install [Visual Studio](https://visualstudio.microsoft.com/) with the **Desktop development with C++** workload. The MinGW-w64 `gcc` executable must also be available in `PATH`.

## Build

From a Windows Command Prompt in the repository directory, run:

```bat
"compile using gcc.bat"
```

The batch file builds:

- `sudoku.exe` - the game and solver
- `launcher.exe` - a launcher that hides its own console and starts `sudoku.exe`

To build only the game with GCC:

```bat
gcc sudoku.c -static -o sudoku.exe
```

> Run the executable in the classic Windows console (`conhost.exe`) rather than a replacement terminal for the most reliable mouse and console-layout behavior.

## Run

Run `launcher.exe`, or open the repository in a Command Prompt and run:

```bat
conhost sudoku.exe
```

## Usage

### Main menu

- **Play** generates a puzzle. Use **Hide cells** to change the number of blank cells.
- **Solve** opens the grid-entry interface.
- **Exit** closes the application.
- Use the moon or sun control to switch themes.

### Playing

1. Click a blank cell.
2. Press a number from `1` through `9` to enter a value.
3. Press `0` or enter a blank value to clear a writable cell.
4. Use the in-game controls to check for violations or return to the menu.

Green text identifies writable or entered values. Fixed puzzle values use the normal text style.

### Solver

1. Select **Solve** from the menu.
2. Click a cell and enter `1` through `9`, or enter `0` for a blank.
3. Click **Solve** to find a solution.

The solver reports when a grid is invalid or has no solution.

## Project files

| File | Purpose |
| --- | --- |
| `sudoku.c` | Game, menu, puzzle generation, rendering, input, and solver |
| `launcher.c` | Windows launcher for `sudoku.exe` |
| `compile using gcc.bat` | Builds both executables with GCC |
| `screenshots/` | Images used in this README |

## Notes

- This project uses Windows-specific APIs and is not intended to run on Linux or macOS.
- The solver uses a backtracking search and returns the first valid solution it finds.
- Generated puzzles and menu behavior depend on the Windows console font and window size.

## Contributing

Bug reports and pull requests are welcome. For changes, include the Windows version, compiler, and console used during testing.
