# so_long

A small 2D game in C with MiniLibX: collect every item on the map, then reach the exit.

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-333333?logo=linux&logoColor=white) ![1337](https://img.shields.io/badge/1337-42%20Network-000000?logo=42&logoColor=white)

## Features

- Maps loaded from `.ber` files and checked before the game starts: walls, characters and a reachable path
- Keyboard movement with a move counter
- Bonus: animated collectibles and enemies

| Character | Meaning |
| --- | --- |
| `1` | wall |
| `0` | floor |
| `P` | player |
| `C` | collectible |
| `E` | exit |

## Project structure

```
Mandatory/    base game
Bonus/        game with animation and enemies
maps/         sample maps
textures/     XPM sprites
mlx_linux/    MiniLibX for Linux (has its own licence)
```

## Build and run

Requires Linux with X11 development headers (`libx11-dev`, `libxext-dev`), a C compiler and Make.

```bash
git clone https://github.com/boughatat911/42_so_long.git
cd 42_so_long
make
./so_long maps/mandatory/1.ber

make bonus
./so_long_bonus maps/bonus/1.ber
```

Move with `W` `A` `S` `D`, quit with `Esc`.

## Author

[Naoufal Bougrine](https://github.com/boughatat911) ([nbougrin](https://profile.intra.42.fr/users/nbougrin))
