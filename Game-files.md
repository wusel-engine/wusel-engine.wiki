# Your game files

Wusel Engine contains no game data. It needs the files of your own copy of
at least one of the games; every game you have can be played.

| Game | Editions | Its folder has |
|---|---|---|
| **The Settlers IV** | History Edition (Ubisoft), Gold Edition (GOG) | `Gfx`, `Map`, `Snd`, `Txt`, `Config`, `GameData`, `Menu`, `S4_Main.exe` |
| **The Settlers III** | History Edition (Ubisoft), Ultimate Collection (GOG) | `GFX` with `Siedler3_…` files, `Map`, `SND` |
| **The Settlers II** | History Edition (Ubisoft), Gold Edition (GOG) | `DATA`, `GFX`, `WORLDS` |
| **The Settlers** | History Edition (Ubisoft) | `SPAE.PA` or `SPAD.PA` (in `loca`) |
| **Widelands** | free, version 1.3.1 | download it in the game: **Options → Game files** |

Always use the whole game folder. **Options → Game files** in the main menu
shows which games were found and where, and lets you name a folder.

## Windows

Installed copies are found by themselves (Ubisoft Connect and GOG).

## Linux and Steam Deck

Copies installed with Wine, Lutris, Heroic or Steam (as a non-Steam game
through Proton) are usually found by themselves. Otherwise copy the game
folders from a Windows computer into `~/Games` (one folder for each game),
or start the engine with the variables below.

## Naming the folders yourself

| Variable | Game |
|---|---|
| `WUSEL_DATA` | The Settlers IV |
| `WUSEL_DATA_S3` | The Settlers III |
| `WUSEL_DATA_S2` | The Settlers II |
| `WUSEL_DATA_S1` | The Settlers |
| `WUSEL_DATA_WL` | the `data` folder of Widelands 1.3.1 |

For example `WUSEL_DATA=/path/to/the/game wusel-engine`.

## macOS

The game has no Mac version, so copy the game folder from a Windows
computer (or a CrossOver/Wine bottle) to your Mac, for example to
`~/Games/Settlers IV`, and point the engine at it:

    WUSEL_DATA="$HOME/Games/Settlers IV" "/Applications/Wusel Engine.app/Contents/MacOS/wusel-engine"

## Android

Copy the game folders from your computer to the device (USB cable, or a
cloud drive) into one of these places. The Settlers IV goes into a folder
`S4`, the others into `S3`, `S2` and `S1`:

- `Android/data/io.github.wusel_engine/files/` (for example `…/files/S4`) —
  needs no permission;
- `S4`, `S3`, `S2`, `S1` or `Download/S4` … on the internal storage — the app
  asks for "All files access" the first time.

If the files are missing, the app shows where it looked.

## Handhelds

Copy the folder of The Settlers IV into `ports/wuselengine/gamedata`, or a
folder for each of your games.
