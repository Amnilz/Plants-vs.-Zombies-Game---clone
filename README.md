# Plants vs. Zombies

A 2D tower-defense game written in C++ with SFML as part of an object-oriented programming course. Place plants on a 5×9 grid, collect sun and defend against waves of zombies.

## Gameplay

- Different plants, zombies, projectiles, traps and power-ups.
- 18 levels with scripted waves and unlock progression.
- Day and night stages, level selection, pause screens and an in-game almanac.

## Implementation

The controller uses a fixed-timestep update loop. A state stack handles screen transitions, while a game object manager handles active entities.

| Component | Responsibility |
| --- | --- |
| [Controller](src/Controller.cpp) | Main loop, events and fixed-timestep updates |
| [StateMachine](src/States/Controller/StateMachine.cpp) | Menu and gameplay states |
| [Factory](src/Factory/Factory.cpp) | Registration-based object creation |
| [GameObjectManager](src/Managers/GameObjectManager.cpp) | Object updates, drawing and lifecycle |
| [LevelScripter](src/LevelManagment/LevelScripter.cpp) | Timed level scripts |
| [Strategies](include/Strategy) | Movement, targeting, attacks and effects |

The project uses Strategy, State, Command, Factory and Observer patterns. Smart pointers manage ownership of game objects, states and commands.

Level scripts in [resources/Levels](resources/Levels) define starting resources, level types, spawn events, delays and wave announcements separately from the game code.

## Build and run

Requirements: CMake 3.26+, a C++23-capable compiler, Ninja and SFML 2.6.1 matching the compiler and architecture.

From an x64 Native Tools Command Prompt for Visual Studio on Windows:

```bat
git clone https://github.com/Amnilz/Plants-vs.-Zombies-Game---clone.git
cd Plants-vs.-Zombies-Game---clone
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSFML_LOCATION=C:/path/to/SFML-2.6.1
cmake --build build
cd build
oop2_project.exe
```

Replace the SFML path with your installation directory. Run from the build directory so relative resource paths resolve. The build configuration is intended for Windows; other platforms are not verified.

## Controls

Left-click to select and place plants, collect sun and interact with the UI. Right-click to cancel a selection.

## Project notes

See [PROJECT_NOTES.md](PROJECT_NOTES.md) for the original documentation, including detailed class descriptions and the level script format.

This is an academic project. The original README lists Amnon Yaakov; the CMake metadata also names Roi Mazon and Shachar Ben Senior. This is an educational remake, not an official Plants vs. Zombies release. Third-party game assets belong to their respective rights holders.
