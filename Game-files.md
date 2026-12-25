# Your game files

Wusel Engine contains no game data. It needs the files of your own copy of
at least one of the games; every game you have can be played.

| Game | Editions | Its folder has |
|---|---|---|
| **The Settlers IV** | History Edition (Ubisoft), Gold Edition (GOG) | `Gfx`, `Map`, `Snd`, `Txt`, `Config`, `GameData`, `Menu`, `S4_Main.exe` |
| **The Settlers III** | History Edition (Ubisoft), Ultimate Collection (GOG) | `GFX` with `Siedler3_…` files, `Map`, `SND` |
| **The Settlers II** | History Edition (Ubisoft), Gold Edition (GOG) | `DATA`, `GFX`, `WORLDS` |
| **The Settlers** | History Edition (Ubisoft) | `SPAE.PA` or `SPAD.PA` (in `loca`) |
| **Widelands** | free, version 1.3.1 | download it in the game, on the page **Games and add-ons** |

Always use the whole game folder. If you have a game more than
once, choose which copy is used on the page [Games and add-ons](Games-and-add-ons) (on the start
page of the menu; it comes by itself as long as no game is found). It shows which
games were found and where, and lets you choose a folder. A folder with several
games in it works as well.

## Windows

Installed copies are found by themselves (Ubisoft Connect and GOG).

## Linux and Steam Deck

Copies installed with Wine, Lutris, Heroic or Steam (as a non-Steam game
through Proton) are usually found by themselves. Otherwise copy the game
folders from a Windows computer into `~/Games` (one folder for each game),
or choose them on the page **Games and add-ons**.

## Environment variables

They name the folders, too, and count before everything that is found by itself:

| Variable | Game |
|---|---|
| `WUSEL_DATA` | The Settlers IV |
| `WUSEL_DATA_S3` | The Settlers III |
| `WUSEL_DATA_S2` | The Settlers II |
| `WUSEL_DATA_S1` | The Settlers |
| `WUSEL_DATA_WL` | the `data` folder of Widelands 1.3.1 |

For example `WUSEL_DATA=/path/to/the/game wusel-engine`.

## macOS

The games have no Mac version, so copy their folders from a Windows computer
(or a CrossOver/Wine bottle) into a folder `Games` in your home folder, for
example `~/Games/Settlers IV`. They are found there by themselves. For another
place choose the folder on the page **Games and add-ons**.

## Android

Copy the game folders from your computer to the device (USB cable, or a
cloud drive), best into a new folder `WuselEngine` on the internal storage, or
into `Download/WuselEngine`. There may be several games in it. The app asks for
"All files access" the first time and finds them by itself.

- For another place choose the folder on the page **Games and add-ons**.
- `Android/data/io.github.wusel_engine/files/` needs no permission.

## Handhelds

Copy the folder of each of your games into `ports/wuselengine/gamedata`.
