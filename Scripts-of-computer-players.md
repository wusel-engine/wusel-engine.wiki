# Scripts of computer players

You can make computer players of your own without writing a line: with sliders, a plan and rules. Whoever wants more can
write a **script** beside them, in the same language as the [scripts of maps and modes](Scripts): Lua.

A script knows what a person in its place could know, and gives orders that a person could give. It cannot cheat unless
it says so in its head, and then everybody sees it before the match.

For now computer players of your own play **The Settlers IV** and **The Settlers II**.

## In the game

**Computer players** → your player → **Script** (below *For those who write programs*). Write there, look words up under
**What it can say**, then **Try it**: the player plays a match in a few seconds, and the result page shows what its script
printed.

## In a file of its own

Put a text file with the ending `.lua` into this folder; the player is in the list the next time it is shown:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\wusel-engine\minds` |
| Linux | `~/.local/share/wusel-engine/minds` |

```lua
computer{
  name      = "Otter",
  about     = "Builds in peace, then comes with everybody at once.",
  games     = { "s4", "s2" },
  character = { economy = 80, attack = 30 },
}

me:want("woodcutter", 4)
me:want("sawmill", 2)
me:want("soldiers", 60)

-- more land as long as nobody is near
every(2 * minute, function()
  if not me.attackers or me.attackers == 0 then me:expand(1) end
end)

on("attacked", function()
  me:mood("defence", 40, 5)
end)

wait_until(function() return me.soldiers >= 60 end, 40 * minute)
me:mood("attack", 60, 30)
print(me:attack("weakest", 80))
```

A file that is newer than what the game has kept of this player wins. Plan and rules made in the game stay as they are.

## How it thinks

- A computer player thinks every 20 seconds (easy), 8 seconds (normal) or 3 seconds (hard). `every(1, …)` is not faster.
- `wait`, `wait_until` and `start` do not stop anything else: the player goes on building and defending itself.
- What the script wants (`me:want`, `me:mood`) goes to the same place as the plan and the sliders. The player still
  decides where to build.
- What you do not know is `nil`: `enemies[1].soldiers` is `nil` until somebody of yours has seen a soldier of theirs.
  Write `(enemies[1].soldiers or 0)`.
- `me:attack` answers `true`, or `false` and a text that says why not. `print` shows both when you try it.

## What is saved

Only the table `memory`: numbers, texts, `true` and `false`, and tables of them, up to 16 KB. After loading the script
begins again from its first line, with the `memory` it had:

```lua
memory.attacks = memory.attacks or 0

every(5 * minute, function()
  if me.soldiers > 40 + 10 * memory.attacks and me:attack("nearest", 70) then
    memory.attacks = memory.attacks + 1
  end
end)
```

It lies in the savegame, and later versions of the engine read it, too. `memory` is empty again
- when another machine becomes the host of a network game (it knows the script, not what it remembered),
- in a savegame that a guest has made,
- when the script itself has been changed since the savegame. A message says so.

So write scripts that can also begin in the middle of a match: ask what is there (`me:count`, `match.time`).

## Limits

A script may use 4 MB of memory and 100,000 steps for each thought. A mistake never ends the match: whoever
plays at that machine reads its line (the first three mistakes), a handler that fails again and again is switched off, and
the player goes on with plan and rules. The result page of a test match shows all of them.

In a network game the script runs at the host only. Nobody else needs the file.

## Everything it can say

### Functions and values

| | |
|---|---|
| `me` | The computer player itself.<br>`print(me.soldiers)` |
| `enemies` | A list of the players of other teams who are still in the match.<br>`for _, e in ipairs(enemies) do print(e.number, e.soldiers) end` |
| `match` | `match.time`: seconds since the beginning, at normal speed.<br>`if match.time > 20 * minute then me:attack() end` |
| `memory` | A table that is saved with the match: numbers, texts, true and false and tables of them, up to 16 KB. Everything else begins again after loading.<br>`memory.attacks = (memory.attacks or 0) + 1` |
| `minute` | 60: the seconds of a minute.<br>`wait(5 * minute)` |
| `random(from?, to?)` | A random number: between two whole numbers, from 1 to one, or below 1.<br>`if random(100) <= 30 then me:expand(2) end` |
| `every(seconds, function)` | Does something again and again. A computer player thinks every 3, 8 or 20 seconds, depending on its level: more often is not possible.<br>`every(60, function() if me.soldiers > 40 then me:attack("weakest", 60) end end)` |
| `after(seconds, function)` | Does something later.<br>`after(10 * minute, function() me:mood("attack", 30, 20) end)` |
| `start(function)` | Lets something run beside the rest, which may wait.<br>`start(function() wait(5 * minute) me:expand(2) end)` |
| `wait(seconds)` | Waits. Everything else goes on meanwhile.<br>`wait(30)` |
| `wait_until(function, seconds?)` | Waits until a function says yes, and answers what it said; nil if it takes longer than so many seconds.<br>`wait_until(function() return me.soldiers > 60 end)  me:attack("nearest", 80)` |
| `on(event, function)` | Does something whenever something happens: "attacked", "tower_lost", "tower_taken", "enemy_seen", "player_lost", "stage".<br>`on("attacked", function() me:mood("defence", 30, 5) end)` |
| `once(event, function)` | The same, for one time.<br>`once("enemy_seen", function(e) print(e.player.number) end)` |
| `rule{ when = …, does = … }` | When all in `when` is true, all in `does` happens. It rests for `pause` minutes (1 if nothing is said) and does it at most `times` times.<br>`rule{ when = { { "soldiers", me, ">", 60 } }, does = { { "attack", me, "weakest", 80 } }, pause = 5 }` |
| `computer{ name = …, about = …, games = …, character = … }` | The head of a computer player in a file of its own. `cheats = { "sight" }` names what it may that people may not.<br>`computer{ name = "Otter", games = { "s4", "s2" }, character = { attack = 80 } }` |

### `me`: the computer player

| | |
|---|---|
| `me.level` | 1, 2 or 3: easy, normal, hard.<br>`if me.level == 3 then me:expand(1) end` |
| `me.stage` | The number of the stage of its plan, nil without a plan.<br>`print(me.stage)` |
| `me.soldiers` | All its soldiers, those in towers too.<br>`print(me.soldiers)` |
| `me.enemy_soldiers` | As far as its people have seen them in the last minutes. With the cheat "sees everything" it knows all.<br>`if (me.enemy_soldiers or 0) > 50 then me:peace(5) end` |
| `me.strength` | Its army in percent of the strongest enemy's: 100 is equal, 200 twice as strong. Counts only enemies it knows of.<br>`if (me.strength or 0) > 150 then me:attack() end` |
| `me.attackers` | Enemy soldiers on its own land right now.<br>`print(me.attackers)` |
| `me.attacking` | Its soldiers are on their way to an enemy, or fight there.<br>`if me.attacking and me.attackers > 10 then me:retreat() end` |
| `me.quiet` | Minutes since enemies were on its land or it attacked somebody.<br>`print(me.quiet)` |
| `me.lost` | Its military buildings that fell in the last ten minutes.<br>`print(me.lost)` |
| `me.conquered` | Military buildings it took from others in the last ten minutes.<br>`print(me.conquered)` |
| `me.land` | In percent of what it had at the start: 200 is twice as much.<br>`if me.land < 200 then me:expand(1) end` |
| `me.land_share` | Its land in percent of the biggest enemy's, as far as its people have seen that.<br>`print(me.land_share)` |
| `me.towers` | Finished towers, castles and the like with soldiers inside.<br>`print(me.towers)` |
| `me.sites` | Buildings that have been begun but not finished.<br>`print(me.sites)` |
| `me.idle` | Carriers and helpers who could learn a trade or become soldiers.<br>`print(me.idle)` |
| `me.mana` | What its priests can spend on spells.<br>`print(me.mana)` |
| `me:count(what)` | How many it has: goods in stock or finished buildings.<br>`if me:count("board") < 10 then me:build("sawmill") end` |
| `me:left(what)` | How much of a raw material its land still has. Ore counts only with the cheat "sees everything".<br>`print(me:left("stone"))` |
| `me:want(what, how many)` | So many of a building it shall have from now on, or "soldiers", or "land" in percent of that at the start. 0: it no longer wants any.<br>`me:want("woodcutter", 5)  me:want("soldiers", 80)` |
| `me:build(what, how many?)` | So many more of a building than it has now, before everything else.<br>`me:build("sawmill", 2)` |
| `me:expand(how many?)` | Build towers at the border at once.<br>`me:expand(2)` |
| `me:tear_down(what, how many?)` | Tear down some buildings of a kind, the newest first. The last one stays.<br>`me:tear_down("woodcutter", 1)` |
| `me:first(good)` | Put a good at the top of the transport order.<br>`me:first("board")` |
| `me:attack(whom?, percent?)` | Sends so many percent of its soldiers to an enemy, to "weakest", "strongest" or "nearest", else to the worst guarded tower. Answers true, or false and why not.<br>`me:attack(enemies[1], 60)` |
| `me:retreat()` | Break off its own attack; the soldiers go home.<br>`me:retreat()` |
| `me:peace(minutes)` | Begin no attack for a while.<br>`me:peace(10)` |
| `me:mood(trait, by how much, minutes?)` | Raises or lowers a trait for a while: "attack", "defence", "expansion", "economy", "risk", "patience", "magic".<br>`me:mood("attack", 30, 10)` |
| `me:go_to(stage?)` | Go on with another stage of the plan, or with the next one.<br>`me:go_to()` |

### Enemies

| | |
|---|---|
| `enemy.number` | The player's number, from 1.<br>`print(enemies[1].number)` |
| `enemy.alive` | Whether the player is still in it.<br>`print(enemies[1].alive)` |
| `enemy.soldiers` | Its soldiers, as far as anybody of yours has seen them; nil: nobody has seen any.<br>`if (enemies[1].soldiers or 0) < 20 then me:attack(enemies[1]) end` |
| `enemy.land` | Its land as far as it is known, in percent of your own; nil: nobody has seen any.<br>`print(enemies[1].land)` |

### Handlers

| | |
|---|---|
| `handler:stop()` | It does nothing any more.<br>`local h = every(30, function() print(me.soldiers) end)  h:stop()` |
