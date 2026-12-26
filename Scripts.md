# Scripts and modes

A script changes what a match is about: goals, clocks, messages, new troops, who wins and how. It is a text in **Lua**, a small
language that is easy to begin with. There are two kinds:

| | A script of a map | A mode |
|---|---|---|
| Belongs to | one map | every map |
| File | the map's name with `.lua`, beside the map: `Island.map` and `Island.lua` | any name, in the folder `modes` (below) |
| Begins | with the map, by itself | when it is chosen before the match: **Free play** or **network game** → **Modes** |

Modes work in all games: **The Settlers I to IV and Widelands**. Scripts of maps are for The Settlers III and IV so far, since
beside maps of the other games a file with that name belongs to other programs. One match can have scripts with players of The Settlers III
and IV together, but not yet with players of The Settlers I or II beside those of III or IV. The old scripts inside the maps of
The Settlers IV and Widelands run as they always did.

The map editor keeps the script inside its own map file, which can be played as it is. When it writes a map of The Settlers III or IV
(“For the original game”), it puts the script beside it, with the named areas of the map. Keep both files together.

## Modes that are there

| Mode | | Games |
|---|---|---|
| **King of the hill** | Your clock runs while your team owns most of the hill. The first at zero wins. | all |
| **Capital** | Whoever loses the tower they began with (or the headquarters, or the castle) is out. | all |
| **Helping hand** | Whoever is far behind gets goods and a few soldiers, again and again. | all |
| **Only bows** | Barracks train bowmen only. | III, IV |
| **Waves** | All people together against more and more attackers from the edge of the map. One place is theirs. | III, IV |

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
  games    = { "s1", "s2", "s3", "s4", "wl" },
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

## When … then …

For much of it nobody needs functions. A rule says when, and what happens then:

```lua
local me = player(1)

rule{
  name  = "Help for the weak",
  when  = { { "soldiers", me, "<", 10 }, { "time", ">", 20 } },
  does  = { { "give", me, "swordsman", 5 }, { "say", me, "Five swordsmen for you!" } },
  pause = 10, times = 3,
}
```

It looks once a second. After it was done it rests for `pause` minutes (1 if nothing is said), and `times` says how often at most.
Every word for goods, buildings and people can stand in `when`, and so can `time` (in minutes), `{ "chance", 30 }` (percent),
`{ "any", {…}, {…} }` and `{ "not", {…} }`. With `on = "building_lost"` a rule waits for that event instead. All of it is explained
in the [Script reference](Script-reference#rules).

## What differs between the games

| | III, IV | I, II | Widelands |
|---|---|---|---|
| Soldiers walk where a script sends them | yes | no: they live in houses and stores | no: the same |
| Units a script can hold in its hand | everybody | ships | ships |
| Level 1 to 5 of a soldier | levels 1 to 3 | the five ranks | from no training to all of it |
| `p.start` | where the player began | in The Settlers I none until the castle stands | where the player began |

A script asks for it with `match.has("free_soldiers")`, so one mode can suit all games. `create`, `count`, `man`, `give` and
`take` work everywhere: `player(2):create("swordsman", 5)` puts five soldiers into the headquarters of The Settlers II.
Things that only one game has are called after it: `s2:catapult`, `wl:empire_marblemine`.

## Good to know

- Everything is **saved** with the match: waiting lines, clocks, goals and your own variables. Replays have it, too.
- In a network game all machines compute the same. So a script knows no files, no network and no clock on the wall; `random` is the
  same for everybody, and so are roots, powers and sines.
- A script cannot slow a match down for ever: it may do 50,000 steps in a tick, and what is left goes on in the next one. An endless
  loop ends with a message after a few seconds.
- A match with a script or a mode does not count for achievements. Ranked matches have neither.

Everything a script can ask and do: **[Script reference](Script-reference)**.
