# Scripts and modes

A script changes what a match is about: goals, clocks, messages, new troops, who wins and how. It is a text in **Lua**, a small
language that is easy to begin with. There are two kinds:

| | A script of a map | A mode |
|---|---|---|
| Belongs to | one map | every map |
| File | the map's name with `.lua`, beside the map: `Island.map` and `Island.lua` | any name, in the folder `modes` (below) |
| Begins | with the map, by itself | when it is chosen before the match: **Free play** or **network game** → **Modes** |

For now maps of **The Settlers III and IV** can have both; the other games follow. The old scripts inside the maps of
The Settlers IV run as they always did.

## Modes that are there

| Mode | |
|---|---|
| **King of the hill** | Your clock runs while your team owns most of the hill. The first at zero wins. |
| **Capital** | Whoever loses the tower they began with is out. |
| **Only bows** | Barracks train bowmen only. |
| **Waves** | All people together against more and more attackers from the edge of the map. One place is theirs. |
| **Helping hand** | Whoever is far behind gets goods and a few soldiers, again and again. |

Several modes can run at once. Each has settings of its own on the page. In a network game the host chooses, and everybody
sees what was chosen; nobody has to have the file.

## Your own mode

Put a text file with the ending `.lua` into this folder:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\wusel-engine\modes` |
| Linux | `~/.local/share/wusel-engine/modes` |

This one gives every player a chest of gold every ten minutes, and tells them so:

```lua
mode{
  name     = "Payday",
  about    = "Gold for everybody, again and again.",
  games    = { "s3", "s4" },
  settings = {
    minutes = { default = 10, from = 1, to = 60, text = "Minutes between two paydays" },
  },
}

every(setting.minutes * minute, function()
  players:give("gold", 5)
  players:say("Payday! Five bars of gold for everybody.")
end)
```

## The script of a map

A small mission. `wait` and `wait_for` do not stop the match: everything else goes on.

```lua
local me = player(1)

me:say("Welcome! Winter is near. Store 20 boards.")
local boards = goal{ text = "Store 20 boards", count = function() return me:count("board") end, of = 20 }

-- help, once, if it takes too long
after(15 * minute, function()
  if boards.state == "open" then
    me:give("board", 5)
    me:say("The neighbours send five boards.")
  end
end)

wait_for_goals(boards)
local answer = me:ask{
  text    = "The neighbours want to trade. Ten boards for five swordsmen?",
  answers = { yes = "Agreed", no = "No, thank you" },
}
if answer == "yes" then
  me:take("board", 10)
  me:create("swordsman", 5)
end
me:win()
```

- **Things have the same names in all games**: `board`, `woodcutter`, `swordsman`, `soldiers`. The list is at the end of the
  [Script reference](Script-reference).
- **Events**: `on("building_finished", { what = "castle" }, function(e) … end)` does something whenever it happens.
- **Texts** in several languages: `text{ en = "Hello!", de = "Hallo!" }`. Everybody reads their own.
- **Mistakes** are found before the match: a wrong word or function is shown with its line, often with what was probably meant.

## Good to know

- Everything is **saved** with the match: waiting lines, clocks, goals and your own variables. Replays have it, too.
- In a network game all machines compute the same. So a script knows no files, no network and no clock on the wall; `random` is the
  same for everybody, and so are roots, powers and sines.
- A script cannot slow a match down for ever: it may do 50,000 steps in a tick, and what is left goes on in the next one. An endless
  loop ends with a message after a few seconds.
- A match with a script or a mode does not count for achievements. Ranked matches have neither.

Everything a script can ask and do: **[Script reference](Script-reference)**.
