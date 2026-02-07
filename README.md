# so_long

A 2D game project from the 42 curriculum. Collect all items and reach the exit to win. Built with **MinilibX** (Linux).

![42](https://img.shields.io/badge/42-so_long-00babc?style=flat&logo=42)

---

## Description

**so_long** is a small 2D game where the player must collect every collectible on the map and then reach the exit. The game uses the MinilibX library for graphics and runs in a window.

### Features

- **Mandatory**: Map parsing from `.ber` files, player movement, collectibles, exit, move counter
- **Bonus**: Animated collectibles, moving enemies, additional maps and polish

### Map format (`.ber`)

| Character | Meaning     |
|----------|-------------|
| `1`      | Wall        |
| `0`      | Empty floor |
| `P`      | Player      |
| `C`      | Collectible |
| `E`       | Exit        |

Maps must be rectangular, surrounded by walls, and contain exactly one player (`P`), at least one collectible (`C`), and one exit (`E`). A valid path from the player to the exit and to all collectibles is required.

---

## Requirements

- **Linux** (X11)
- **GCC** with `-Wall -Wextra -Werror`
- **MinilibX** (included in `mlx_linux/`)

---

## Installation & Usage

### Build

```bash
# Mandatory part (default)
make

# Bonus part
make bonus
```

### Run

```bash
# Mandatory
./so_long maps/mandatory/1.ber

# Bonus
./so_long_bonus maps/bonus/1.ber
```

Use any valid `.ber` map from `maps/mandatory/` or `maps/bonus/`.

---

## Controls

| Key   | Action   |
|-------|----------|
| **W** | Move up  |
| **A** | Move left|
| **S** | Move down|
| **D** | Move right |
| **ESC** | Quit   |

---

## Project structure

```
.
├── Mandatory/          # Mandatory source (so_long)
├── Bonus/              # Bonus source (so_long_bonus)
├── maps/
│   ├── mandatory/      # .ber maps for mandatory
│   └── bonus/          # .ber maps for bonus
├── textures/           # XPM sprites (wall, player, collectible, exit, etc.)
├── mlx_linux/          # MinilibX library (Linux)
└── Makefile
```

---

## Makefile targets

| Target   | Description                    |
|----------|--------------------------------|
| `make`   | Build `so_long` (mandatory)    |
| `make bonus` | Build `so_long_bonus`      |
| `make clean`  | Remove object files        |
| `make fclean` | Remove objects and binaries |
| `make re`     | Clean and rebuild          |

---

## License

This project is part of the 42 school curriculum. MinilibX is subject to its own license (see `mlx_linux/`).
