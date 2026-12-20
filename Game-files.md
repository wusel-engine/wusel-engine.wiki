# Your game files

Wusel Engine contains no game data. It needs the files of your own copy of
**The Settlers IV**:

- the **History Edition** (Ubisoft Store / Ubisoft Connect), or
- the **Gold Edition** (GOG).

The whole game folder is needed — the folders `Gfx`, `Map`, `Snd`, `Txt`,
`Config`, `GameData`, `Menu` and the file `S4_Main.exe` (the menus read the
names of their texts from it).

## Windows

An installed copy is found by itself (Ubisoft Connect and GOG).

## Linux and Steam Deck

Copies installed with Wine, Lutris, Heroic or Steam (as a non-Steam game
through Proton) are usually found by themselves. Otherwise copy the game
folder from a Windows computer to `~/Games/Settlers IV` or start the engine
with `WUSEL_DATA=/path/to/the/game wusel-engine`.

## macOS

The game has no Mac version, so copy the game folder from a Windows
computer (or a CrossOver/Wine bottle) to your Mac, for example to
`~/Games/Settlers IV`, and point the engine at it:

    WUSEL_DATA="$HOME/Games/Settlers IV" "/Applications/Wusel Engine.app/Contents/MacOS/wusel-engine"

## Android

Copy the game folder from your computer to the device (USB cable, or a
cloud drive) into one of these places:

- `Android/data/io.github.wusel_engine/files/S4` — needs no permission;
- `S4`, `WuselEngine` or `Download/S4` on the internal storage — the app
  asks for "All files access" the first time.

If the files are missing, the app shows where it looked.

## Handhelds

Copy the game folder into `ports/wuselengine/gamedata`.
