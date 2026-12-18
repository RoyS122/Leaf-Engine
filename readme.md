# Leaf-Engine

Lightweight 2D game engine written in **C** using **SDL2**, with embedded **Lua 5.4** scripting.

Designed with a minimal, modular core: rooms, game objects, animated spritesheets, menus/buttons, basic AABB collision detection, and a Lua API (`Engine.*` and `GameObject` methods) for driving game logic externally via `game.lua`.

## Features

* **Core C / SDL2 engine**: Window management, accelerated renderer, fixed-delay game loop (60 FPS default), and optional collision box debug rendering (`DisplayCollideBoxes`).
* **Lua 5.4 scripting**:
  * Executes `game.lua` on startup.
  * Exposes `Engine.create_room`, `Engine.create_gameobject`, `Engine.load_script` (with relative `include` closure), and `Engine.log`.
  * Exposes `GameObject` userdata with properties (`x`, `y`) and methods (`setSprite`, `setStep`).
* **Rooms & GameObjects**: Dynamic arrays for managing scenes (`Room`) and entities (`GameObject`) with `setup`, `step`, `draw`, and cleanup callbacks.
* **Sprites & Animations**: PNG/image loading via `SDL2_image`, horizontal spritesheet slicing, frame-based animation updates.
* **Menus & UI**: Basic menu system (`Menu` / `Button`) with keyboard navigation (`Up`/`Down`/`Left`/`Right`, `Enter`/`Space`, `Escape`) and `SDL2_ttf` text rendering.
* **Collision helpers**: AABB overlap check (`is_collide`) and normalized direction vector (`dir_to`).

## Project Structure

```text
roys122-leaf-engine/
├── Makefile                 # Default Windows (MSYS2/UCRT64) build
├── Makefile.linux           # Linux build (gcc + SDL2 + lua5.4)
├── Makefile.windows         # Windows build (MSYS2/UCRT64 + DLL copy)
├── include/
│   ├── buttons.h
│   ├── game.h
│   ├── gameobjects.h
│   ├── lua_engine.h
│   ├── menus.h
│   ├── rooms.h
│   ├── sprites.h
│   └── types.h
├── src/
│   ├── main.c               # Entrypoint, SDL2/TTF/Lua init, runs game.lua
│   └── engine/
│       ├── buttons.c
│       ├── game.c
│       ├── gameobjects.c
│       ├── lua_engine.c
│       ├── menus.c
│       ├── rooms.c
│       └── sprites.c
└── output/
    └── game.lua             # Example generated Lua entrypoint
```

## Dependencies

* **GCC**
* **SDL2**, **SDL2_ttf**, **SDL2_image**
* **Lua 5.4**

### Linux (Debian/Ubuntu example)

```bash
sudo apt install gcc libsdl2-dev libsdl2-ttf-dev libsdl2-image-dev liblua5.4-dev
```

### Windows (MSYS2 / UCRT64)

```bash
pacman -S --needed \
  mingw-w64-ucrt-x86_64-lua \
  mingw-w64-x86_64-SDL2 \
  mingw-w64-x86_64-SDL2_ttf \
  mingw-w64-x86_64-SDL2_image
```

## Build & Run

### Linux

```bash
make -f Makefile.linux
cd output && ./game
```

### Windows (MSYS2 / UCRT64)

```bash
make -f Makefile.windows
# Executable and DLLs are placed in output/
```

To clean build artifacts:

```bash
make -f Makefile.linux clean   # or Makefile.windows
```

## Lua API Overview

On startup, the engine loads `game.lua` from the working directory (`output/`).

```lua
local room = Engine.create_room()

local player = Engine.create_gameobject(room, 280, 125)
local playerStep = Engine.load_script("./Scripts/player/step.lua")

player:setStep(playerStep)
player:setSprite("./assets/spr_player-sheet.png", 160, 32, 5, 1, 2)
```

### Global `Engine` Functions

* `Engine.create_room()` — Creates a room, registers it, switches to it, and returns a room handle.
* `Engine.create_gameobject(room, x, y)` — Allocates a `GameObject` inside `room` at `(x, y)` and returns its Lua userdata.
* `Engine.load_script(path)` — Loads and executes a Lua script, passing a relative `include(filename)` closure resolved from the script's directory.
* `Engine.log(msg)` — Logs a message through `SDL_Log`.

### `GameObject` Properties & Methods

* `go.x`, `go.y` — Read/write position coordinates.
* `go:setSprite(path, sheetWidth, sheetHeight, cols, rows, animSpeed)` — Loads a spritesheet texture and configures animation parameters.
* `go:setStep(fn)` — Binds a Lua function called every frame with `go` as its argument.

## Notes & Known Limitations

* `draw_sprite` currently samples only the first row (`srcRect.y = 0`) of a spritesheet.
* `lua_create_gameobject` rejects `x == 0` or `y == 0` (`if (!x || !y)`).
* `output/game.lua` in the repo contains an example absolute sprite path from a test project; update it to point to your local assets.
* Debug `SDL_Log` calls are enabled in the main loop (which can grow `error_log.txt` quickly on Windows).
* Collision checks (`is_collide`) and `dir_to` are implemented in C but not yet exposed to the Lua API.
