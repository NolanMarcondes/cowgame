# 🐄 CowGame: Nolan's Farm

A 2D farm game written in C++17 with [raylib](https://www.raylib.com/). I made it as the final project for a C++ class at IFSP Campos do Jordão.

You run a small dairy farm: milk the cows, feed them, deliver the milk to the tank before your bucket overflows, and keep the wolves away from the herd. Coins from each day buy upgrades at the barn.

<!-- Screenshot: add an image of the game here, for example ![CowGame](docs/screenshot.png) -->

## Game modes

- **Fun mode:** no game over. Each day ends when you reach the milk goal or the clock runs out, and you get coins either way.
- **Challenge mode:** if the clock runs out before you deliver the day's milk, it's game over. Milking is a timing minigame, and a perfect hit gives extra milk, even past the bucket's limit.

In both modes the milk goal goes up every day and the wolves get faster. Rain slows you down and leaves mud puddles that slow you even more. You can play as a farmer or a farm girl.

## Controls

| Key | Action |
| --- | --- |
| W A S D or arrow keys | Move |
| C | Milk a cow (stand next to it) |
| V | Feed a cow |
| Space | Deliver milk at the tank / pick up feed at the silo |
| U | Open the barn shop (then 1 for faster boots, 2 for a bigger bucket) |
| B / L | Quick buy: boots / bucket upgrade |
| X | Shout to scare off a nearby wolf |
| R | Restart |
| F11 | Toggle fullscreen |

## How the code is organized

| File | What it does |
| --- | --- |
| `main.cpp` | Entry point: seeds the random generator and starts the game loop |
| `game.cpp` / `game.h` | Game state machine (menu, character select, tutorial, playing, game over), input, HUD and shop |
| `fazendeiro.cpp` | The player character |
| `vaca.cpp` | Cow behavior |
| `lobo.cpp` | Wolf AI |
| `minigame_ordenha.cpp` | Milking timing minigame |
| `calendario.cpp` | Days, seasons and weather |
| `cenario.cpp` | Farm map and mud puddles |
| `tipos.h` | Shared enums: game modes, seasons, weather, game states |

The code comments are in Portuguese.

## Building (Windows)

1. Install raylib for Windows with the official installer, into `C:\raylib`. It comes with raylib and the w64devkit compiler.
2. Build with CMake from the project folder:

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

3. Run `build/CowGame.exe`.

`CMakeLists.txt` expects raylib at `C:/raylib/raylib/src`. Change that path if you installed it somewhere else.

## Other files

- `Projeto Final - Jogo C++.pdf`: the project report for the class (in Portuguese).
- `QT creator - calqlatr`: a separate Qt Creator exercise from the same class.
