# Tetris: Computer Graphics Course Project

Classic Tetris in Python and pygame, with three difficulty levels, a persistent high score and animated menu screens, built as a team project for the Computer Graphics course in my B.Tech (Computer Science) at Government Engineering College, Gangavathi.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pygame](https://img.shields.io/badge/pygame-2D_graphics-1f2937)

**Completed:** 29 July 2024.

<img alt="Tetris main menu with difficulty options and project credits" src="assets/main-menu.png" width="520">

## Features

- **Three difficulty levels:** Easy, Medium and Difficult set how fast the pieces fall.
- **Full Tetris controls:** move left and right, rotate, soft drop and hard drop.
- **Scoring:** full rows clear and add to the score, and the high score is saved between sessions.
- **Next-piece preview** beside the playing field.
- **Animated menus:** falling, rotating tetromino shapes drawn with 2D rotation transforms behind the menu, instructions and game-over screens.
- **Background music** during play.

## Screenshots

| | |
|---|---|
| ![Playing field](Tetris%20Game.png) | ![Instructions](Tetris%20Controls.png) |
| *Playing field with score, high score and next piece* | *Controls and instructions* |
| ![Game over](Tetris%20Gameover.png) | ![The seven tetrominoes](shapes.png) |
| *Game over* | *The seven tetromino shapes* |

## How It Works

```mermaid
flowchart LR
    Menu["Main menu<br/>Easy · Medium · Difficult"] --> Loop["Game loop<br/>gravity · input · collision"]
    Menu --> Help["Instructions"]
    Help --> Menu
    Loop --> Clear["Clear full rows<br/>update score"]
    Clear --> Loop
    Loop -->|"stack reaches the top"| Over["Game over<br/>save high score"]
    Over -->|"play again"| Menu
```

The board is a 10 × 20 grid. Each frame, the active piece falls according to the chosen difficulty, keyboard input moves or rotates it if the new position is free, and a piece that lands is locked into the grid. Full rows are cleared and scored, and the game ends when the stack reaches the top.

## Controls

| Key | Action |
|---|---|
| ← / → | Move left / right |
| ↑ | Rotate |
| ↓ | Move down faster |
| Space | Hard drop |
| Q | Quit |

## Run It

```bash
pip install pygame
python CG_TETRIS.py
```

## Team

Built by a team of four students, guided by faculty of the Computer Science department; the full credits are on the main menu.

## Contact

**Zayed Makandar** | [zayedmakandar03@gmail.com](mailto:zayedmakandar03@gmail.com) | [LinkedIn](https://www.linkedin.com/in/zayed-makandar-642536422/) | [Portfolio](https://zayedmakandar.com)
