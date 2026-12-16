# SnakeGame

A classic **Snake** game written in Python using [PyGame]
It includes a main menu, pause state, game-over overlay, and persistent high-score tracking in a plain text file.

---

## Table of Contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Installation and Running](#installation-and-running)
4. [Controls](#controls)
5. [Game Rules](#game-rules)
6. [Project Structure](#project-structure)
7. [Code Architecture](#code-architecture)
8. [Game Flow (States)](#game-flow-states)
9. [Configuration](#configuration)
10. [Score Persistence](#score-persistence)
11. [Known Limitations](#known-limitations)

---

## Features

- Main menu displaying the current high score
- Smooth grid-based movement using Arrow keys or **W A S D**
- Food spawns at random grid-aligned positions and increases snake length when eaten
- Pause toggle with **P**
- Semi-transparent **Game Over** overlay over the final game board
- High score saved across sessions in `score.txt`
- 180-degree reversal guard to prevent instant self-collision on opposite direction input

## Requirements

| Item | Requirement |
|------|-------------|
| Python | 3.7 or newer (`enum` is in the standard library; all dependencies are built-in except PyGame) |
| PyGame | 2.x (`pip install pygame`) |

Standard library modules used: `sys`, `random`, `os.path`, `enum`.

## Installation and Running

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/PySnakeGame.git
cd PySnakeGame

# 2. (Recommended) Create and activate a virtual environment
python -m venv .venv

# Windows:
.venv\Scripts\activate
# Linux / macOS:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the game
python SnakeGame.py
```

> **Note:** Run the script from the project root directory. `score.txt` is read from and written to the *current working directory*, so running from another folder creates or reads a separate score file.

## Controls

### Main Menu

| Key | Action |
|-----|--------|
| `N` | Start a new game |
| `Q` or `Esc` | Quit the game (saves high score) |

### During Gameplay

| Key | Action |
|-----|--------|
| `←` / `A` | Turn left |
| `→` / `D` | Turn right |
| `↑` / `W` | Turn up |
| `↓` / `S` | Turn down |
| `P` | Pause / resume |
| `Esc` | Return to the main menu |

### Game Over Screen

| Key | Action |
|-----|--------|
| `Esc` | Return to the main menu |

Closing the window (`X`) at any time calls `Window.Quit()`, which saves the high score before exiting.

## Game Rules

- The snake starts near the center of the screen (`400, 300`) and remains **stationary** until a direction key is pressed.
- Each tick moves the snake by one block (`10 px`) along its current direction.
- Eating food (light-blue square) increases `Length` by `1` and spawns a new food block.
- **Score equals the snake's `Length`** (number of food items eaten).
- A round ends when the snake:
  - hits the window boundary, or
  - collides with its own tail.
- If the final score beats `HighScore`, the high score is updated and written to `score.txt`.

## Project Structure

```text
PySnakeGame/
├── SnakeGame.py       # Complete game implementation (classes + main loop)
├── README.md          # Project documentation
├── requirements.txt   # Python dependencies (pygame)
├── .gitignore         # Ignored files and local artifacts
└── score.txt          # Generated on exit; stores the high score
```

## Code Architecture

All logic resides in `SnakeGame.py`, structured around constants, an `Enum`, three classes, and `main()`.

### Global Constants and Enum

**`Colors`** – dictionary mapping color names to RGB tuples:

| Key | RGB | Role |
|-----|-----|------|
| `MintyGreen` | `(40, 210, 180)` | Active gameplay background |
| `Red` | `(255, 0, 0)` | Snake head and tail segments |
| `LightBlue` | `(0, 128, 255)` | Food block and menu text |
| `Black` | `(0, 0, 0)` | Menu background and translucent overlay |
| `Purple` | `(109, 0, 204)` | In-game score display |

**`DIRECTIONS`** (`Enum`) – movement states: `NONE`, `LEFT`, `RIGHT`, `UP`, `DOWN`.

### `Window` Class

Manages the display surface, rendering, state flags, menu screen, and score persistence.

**Attributes**

| Attribute | Description |
|-----------|-------------|
| `X`, `Y` | Window width and height in pixels (default `800 × 600`) |
| `Title` | Window title bar text |
| `Screen` | PyGame display surface (`pygame.display.set_mode`) |
| `Background`, `FontColor` | Default background and text colors |
| `Menu` | List of main menu prompt strings |
| `MenuFont` | PyGame font (`microsoftsansserif`, size `25`) |
| `MenuLoop` | Keeps the outer menu loop running |
| `GameState` | `True` while an active game is running |
| `GameOver` | `True` when the player has lost the round |
| `Pause` | `True` when gameplay is paused |
| `HighScore` | Highest recorded score |
| `BlockSize` | Grid unit size in pixels (default `10`) |
| `RefreshRate` | Target frames/ticks per second (default `15`) |

**Methods**

| Method | Description |
|--------|-------------|
| `ReadScore()` | Loads `HighScore` from `score.txt` if the file exists |
| `WriteScore()` | Writes `HighScore` to `score.txt` |
| `Update()` | Refreshes the display via `pygame.display.update()` |
| `GetBackground()` | Returns the active background color based on game state |
| `MainMenu()` | Renders menu options and current high score |
| `DrawGame(snake, food)` | Draws snake, tail, food, score, and pause/game-over overlays |
| `Quit()` | Saves the high score and exits the application |

### `Snake` Class

| Member | Description |
|--------|-------------|
| `X`, `Y` | Head coordinates (starts at screen center) |
| `Direction` | Current movement direction (`DIRECTIONS`) |
| `Color` | Snake fill color (`Red`) |
| `Length` | Number of eaten food blocks (also serves as score) |
| `Tail` | List of `[x, y]` coordinates representing body segments |
| `Move(Blocksize)` | Shifts head position by `Blocksize` along `Direction` |

### `Food` Class

Generates random coordinates within the playable bounds and rounds to the nearest ten (`round(..., -1)`) to align with the `10 px` grid.

### `main()` Function

Instantiates `Window` and `pygame.time.Clock()`, then coordinates the application loops:

1. **Menu loop** (`while display.MenuLoop`) – listens for `N` to start a game or `Q`/`Esc` to quit.
2. **Game loop** (`while display.GameState`) – handles input, updates movement, renders frames, checks collisions and food pickup, and manages `Pause` and `GameOver` sub-loops.

Per-tick execution order during active play:

```text
input → Move() → DrawGame() → (pause loop?) → collision check → food check → tail update → (game over loop?) → clock.tick()
```

## Game Flow (States)

```text
          N                        wall or tail collision
 [MENU] ───────▶ [IN GAME] ──────────────────────────────▶ [GAME OVER]
   ▲               │  ▲                                        │
   │               ▼  │ P                                      │
   │            [PAUSED]                                       │
   │               │ Esc                                       │ Esc
   └───────────────┴───────────────────────────────────────────┘
```

State transitions are driven by `GameState`, `Pause`, and `GameOver` on `Window`.

## Configuration

Adjustable parameters are defined directly in code:

| Setting | Location | Default |
|---------|----------|---------|
| Window size | `Window.__init__(ScreenX, ScreenY)` | `800 × 600` |
| Game speed (FPS) | `self.RefreshRate` in `Window.__init__` | `15` |
| Grid block size | `self.BlockSize` in `Window.__init__` | `10` |
| Color palette | `Colors` dictionary | See table above |
| Font family & size | `pygame.font.SysFont(...)` in `Window.__init__` | `microsoftsansserif`, `25` |

Increasing `RefreshRate` speeds up gameplay. Keep window dimensions divisible by `BlockSize` so grid alignment stays consistent.

## Score Persistence

- `score.txt` stores a single integer representing the high score.
- Loaded on startup via `ReadScore()` and written on exit via `WriteScore()`.
- Force-closing or crashing before exit can discard unsaved changes from the current session.
- `score.txt` is ignored in Git so local scores do not pollute the repository.

## Known Limitations

1. **Malformed `score.txt`:** Empty or non-numeric contents can raise `ValueError` during parsing.
2. **Rapid double key presses:** Pressing two valid perpendicular keys within a single tick can allow an accidental self-turn before movement applies.
3. **Food on snake body:** Random food placement does not check whether `(X, Y)` already belongs to the snake's head or tail.
4. **Platform-specific font:** `microsoftsansserif` is primarily a Windows font; other systems fall back to PyGame's default font.
5. **Relative score path:** `score.txt` depends on the current working directory rather than the script's directory.
