# SDL_game

**English** | [Italiano](README.it.md)

<img src="docs/img/book-cover.jpg" width="180" align="right" alt="Cover of the book SDL Game Development by Shaun Mitchell, Packt Publishing">

A small game in C++ with SDL2, built one chapter at a time following the book *SDL Game Development* by Shaun Mitchell (Packt Publishing, 2013, ISBN 978-1-84969-682-1).

The code is by velaro, who compiled it on Windows 10 with Visual Studio 2017; this repository is a copy of [kvelaro/SDL_game](https://github.com/kvelaro/SDL_game). The repository has no license file.

Each `ChapterN` folder is a complete Visual Studio project and contains the game as it is at the end of that chapter: the solution `SDL_game.sln` and, in the `SDL_game` subfolder, the sources, the images and the DLLs.

![Sprite sheet of the player's helicopter](assets/helicopter.png)

<br clear="right">

## The game running

Screenshots taken on 30 December 2026 from the windows of the executables built from this repository (see [Verification](#verification)).

<table>
<tr>
<td align="center"><img src="docs/img/chapter6-menu.png" width="400" alt="Green window with the red Play and Exit buttons"><br>Chapter 6: main menu</td>
<td align="center"><img src="docs/img/chapter6-play.png" width="400" alt="Green window with a red helicopter and a green helicopter"><br>Chapter 6: the game, with the player's helicopter (red) and the enemy (green)</td>
</tr>
<tr>
<td align="center"><img src="docs/img/chapter6-pause.png" width="400" alt="Green window with the blue Main menu and Resume buttons"><br>Chapter 6: pause screen</td>
<td align="center"><img src="docs/img/chapter7-tile-map.png" width="400" alt="Green window with blocks of stone topped with grass and a sign"><br>Chapter 7.1: the tiles of the map <code>map1.tmx</code></td>
</tr>
<tr>
<td align="center"><img src="docs/img/chapter2-animated-sprite.png" width="400" alt="Black window with a small running animal"><br>Chapter 2: the animated sprite <code>animate-alpha.png</code></td>
<td></td>
</tr>
</table>

## The chapters

| Folder | What it adds | New classes |
| --- | --- | --- |
| `Chapter1` | SDL window and game loop | `Game` |
| `Chapter2` | Loading and drawing images, animation | `TextureManager` |
| `Chapter3.1` | Game objects with inheritance | `GameObject`, `Player` |
| `Chapter3.2` | Polymorphism: a list of different objects | `Enemy` |
| `Chapter3.3` | Abstract base classes | `SDLGameObject`, `LoaderParams` |
| `Chapter4.1` | Vectors, velocity and acceleration | `Vector2D` |
| `Chapter4.2` | Mouse | `InputHandler` |
| `Chapter4.3` | Keyboard | |
| `Chapter5.1` | Game states: menu with Play and Exit | `GameState`, `GameStateMachine`, `MenuState`, `PlayState`, `MenuButton` |
| `Chapter5.2` | Pause and game over | `PauseState`, `GameOverState`, `AnimatedGraphic` |
| `Chapter6` | States and objects described in an XML file (`test.xml`) | `GameObjectFactory`, `StateParser`, `MainMenuState`, TinyXML |
| `Chapter7.1` | Tiled background from a Tiled map (`assets/map1.tmx`) | `Level`, `LevelParser`, `Layer`, `TileLayer` |

The project grows from 2 `.cpp` files in `Chapter1` to 27 in `Chapter7.1`.

The `assets` folder at the top of the repository collects the images used in the chapters.

## The game states

From chapter 5 the game is a state machine:

![Game states and the transitions between them (labels in Italian)](docs/img/stati.png)

The diagram reads: from the main menu (Play and Exit buttons), Play starts the game, with the player's helicopter and an enemy; Esc opens the pause screen (Main menu and Resume buttons); hitting the enemy leads to the game over screen (Main menu and Restart buttons) in chapters 5.2 and 6. `GameStateMachine` keeps the states in a stack: pause and game over are pushed on top of the game, going back to the menu replaces the current state.

In chapter 7.1 the check for the collision with the enemy is commented out, so the game over is never triggered.

From chapter 6 the states no longer create their objects in code: they read them from `test.xml`, where each state lists its images and objects.

```xml
<PLAY>
    <TEXTURES>
        <texture filename="assets/helicopter.png" ID="helicopter"/>
    </TEXTURES>
    <OBJECTS>
        <object type="Player" x="500" y="100" width="128" height="55" textureID="helicopter" numFrames="4"/>
    </OBJECTS>
</PLAY>
```

`GameObjectFactory` creates the right object from the name in `type`.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move the helicopter |
| Esc | Pause |
| Enter | Starts the game |
| Mouse | Menu buttons |

## Building

You need Visual Studio with the C++ tools and the development libraries of SDL2 and SDL2_image.

- The projects look for the libraries in `C:\SDL\lib` (`SDL2.lib`, `SDL2main.lib`, `SDL2_image.lib`); `Chapter7.1` also needs `zlibwapi.lib`, with the zlib headers in a personal folder of the author. The paths can be changed in the project properties.
- The projects target the v141 toolset (Visual Studio 2017): a newer version of Visual Studio offers to upgrade them.
- The DLLs needed at run time (`SDL2.dll`, `SDL2_image.dll` and those of the image formats) are already in each chapter's folder.

Open `ChapterN/SDL_game.sln` and run.

## Verification

On 29 December 2026 the twelve solutions were built in a copy of the repository with MSBuild from Visual Studio 2026 (Debug, x86), without changing the project files. Some settings were overridden on the command line, because the computer used has neither the v141 toolset nor the Windows SDK 10.0.17763, and it has no `C:\SDL\lib` folder: the v143 toolset (MSVC 14.44) and the installed Windows SDK were used instead. The headers and the x86 libraries of SDL2 came from the official SDL2 2.28.5 development package; those of SDL2_image, which is not installed on that computer, from the `External` folder of the gameprogcpp_code repository (SDL2_image 2.0.0); zlib 1.4 was compiled from its sources as a static library and linked in place of `zlibwapi.lib`.

- All twelve chapters compile and link without errors, `Chapter7.1` included: each one produces `SDL_game.exe`.
- The compiler gives 74 warnings in all (conversions between numeric types and comparisons between signed and unsigned values); they were left as they are.
- The compiler reported one defect, corrected in this copy: `MenuState::onEnter` in `Chapter5.1` ended without returning a value; it now returns `true`, as it does in the later chapters.

On 30 December 2026 five of the executables built the day before were started (chapters 1, 2, 4.3, 6 and 7.1), each from a copy of its `SDL_game` folder, with the images and the DLLs that are there; the screenshots above were taken from their windows.

- `Chapter1` opens an empty black 640×480 window; `Chapter2` and `Chapter4.3` show the animated sprite.
- `Chapter6` shows the menu; Enter starts the game, the arrow keys move the player's helicopter and Esc opens the pause screen.
- `Chapter7.1` shows the menu and, after Enter, the tiles of the map.

The menu buttons were not clicked with the mouse and the game over screen was not reached; the other seven chapters were not started. The rest of the description of the game comes from reading the code and the commit history.
