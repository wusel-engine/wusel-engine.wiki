# Maps with scripts for Settlers United

Some maps for The Settlers IV have scripts that use words of the Settlers United plugin, such as
`SU.Buildings.AddBuilding` or `ShowTextMessage`. Wusel Engine knows these words, too, so the maps can be
played without the plugin, alone or in a network game.

The option is **Options → Gameplay → Maps with scripts for Settlers United**. It is on in every preset
except when *Exactly as the original* is on (the preset *Vanilla*). Maps whose scripts do not use these words are not affected.

## What works

The functions of the plugin's tables `Buildings`, `Entity`, `Settlers`, `Vehicles`, `Goods`, `Game`,
`Time`, `Map`, `Math` and `Effects`, the constants, `SUVars`, `SU.VersionOK` (it answers for version 0.7.0),
and the older names without `SU`. The few that are missing stand below.

## What is different

| | Here |
|---|---|
| `GetSelection`, `IsSelected`, `GetMousePosition`, `IsCurrentlyOnScreen`, `GetFogOfWar`, `StartPlacement` | Always answer as if there were nothing. Only one computer knows these things, and the match has to be the same for everybody. |
| `GetLanguage` | Always 0, for the same reason. |
| Trees, stones and animals | Have no number of their own, so no list of entities contains them. `SU.Map` can look at them and remove them. |
| `SetProduction` | Weapons and tools are ordered for the whole settlement, not for one smith. |
| `AddEffect` | The sound is played, the picture is not drawn yet. |
| `SU.GameData` | The names are there, the functions are not yet (a call stops the script at that place). |
| `Game.BlockToweringOverAxis`, `Game.SetFightingStrengthBaseValuePerNumberOfPlayers` | Not there yet: a script that calls one of them stops at that place, and the log says so. |
| `Game.Ping` | The sign stays as long as the script says, at most ten minutes, and one at a place. |

If a map does not work as it should, please open an
[issue](https://github.com/wusel-engine/wusel-engine/issues) with the name of the map and what the log says.

New maps are better written with the engine's own [scripts](Scripts): they work with all games.
