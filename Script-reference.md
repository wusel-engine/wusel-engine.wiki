# Script reference

Everything a script can ask and do. How to begin stands on the page [Scripts](Scripts). This page is made out of the engine itself (`cargo run -p wusel-match --example script_reference wiki`); changes by hand are lost.

What has a `?` may be left out. Words in quotes are the names of goods, buildings and people; they stand at the end.

## For every script

There for every script.

- **`match`**: The match itself.  
  `print(match.time)`
- **`players`**: All players of the match. `players.people` and `players.computers` are a part of them.  
  `players:say("Hello!")`
- **`teams`**: The teams as they are at the beginning. Somebody without a team is one.  
  `for _, t in ipairs(teams) do print(t:count("land")) end`
- **`minute`**: 60: the seconds of a minute.  
  `wait(5 * minute)`
- **`setting`**: What was chosen for this script before the match.  
  `if setting.guards then print("with guards") end`
- **`store`**: A table for what the next mission shall know.  
  `store.gold = 12`
- **`random(from?, to?)`** → *number*: A random number, the same on every machine: between two whole numbers, from 1 to one, or below 1.  
  `random(1, 6)`
- **`player(number)`** → *Player*: A player by number, from 1.  
  `player(1):say("Hello!")`
- **`place(x, y)`** → *Place*: A point of the map.  
  `player(1):look(place(100, 120))`
- **`area(name or middle, radius?)`** → *Area*: An area of the map by its name, or a circle.  
  `area(player(1).start, 12)`
- **`named(name)`** → *Building or Unit*: A building or somebody with a name in the map.  
  `local castle = named("old castle")`
- **`seat(name)`** → *Player*: The player whose seat the lobby keeps for this script.  
  `local raiders = seat("raiders")`
- **`on(event, which?, function)`** → *Handler*: Does something whenever something happens.  
  `on("building_finished", { what = "towers" }, function(e) e.player:say("A tower!") end)`
- **`once(event, which?, function)`** → *Handler*: The same, for one time.  
  `once("attacked", function(e) e.player:say("To arms!") end)`
- **`wait(seconds)`**: Waits. Everything else goes on meanwhile.  
  `wait(10)`
- **`wait_for(event, which?)`** → *Event*: Waits until something happens and answers what it was. With `seconds` in the braces: nil if it takes longer.  
  `local e = wait_for("building_taken", { player = player(1), seconds = 60 })`
- **`wait_until(function, seconds?)`**: Waits until a function says yes, and answers what it said. It is asked once a second, at most as long as the second number says.  
  `wait_until(function() return player(1):count("gold") > 5 end, 60)`
- **`wait_for_goals(goal, …)`** → *boolean*: Waits until all these goals are reached; false if one has failed.  
  `wait_for_goals(goal{ text = "Store 20 boards", count = function() return player(1):count("board") end, of = 20 })`
- **`every(seconds, function)`** → *Handler*: Does something again and again. A round is left out while the last one still waits.  
  `every(30, function() players:give("fish", 1) end)`
- **`after(seconds, function)`** → *Handler*: Does something later.  
  `after(5 * minute, function() players:say("Five minutes!") end)`
- **`start(function)`** → *Handler*: Lets something run beside the rest, which may wait.  
  `start(function() wait(5) players:say("Hello!") end)`
- **`text{ en = …, de = … }`** → *Text*: A text in several languages; everybody sees their own. Called with braces it fills the gaps.  
  `local hello = text{ en = "Welcome, {who}!" }  player(1):say(hello{ who = player(1) })`
- **`goal{ text = …, count = …, of = … }`** → *Goal*: A goal on the screen. With `count` it is reached by itself; `players`: who has it.  
  `goal{ text = "Build a tower", count = function() return player(1):count("towers") end, of = 1 }`
- **`clock{ text = …, seconds = … }`** → *Clock*: A clock on the screen that runs down. `paused = true`: it waits; `players`: who sees it.  
  `clock{ text = "Peace", seconds = 15 * minute }:wait()`
- **`score{ text = …, count = … }`** → *Score*: A table on the screen with a number for every team.  
  `score{ text = "Points", count = function(team) return team:count("land") end }`
- **`map{ about = …, options = … }`**: The head of a map's script. `areas = { hill = { x, y, radius } }` and `names = { ["old castle"] = { x, y } }` name parts of the map; `options` are those of the match that nobody can change.  
  `map{ about = "For four players", options = { cheats = false } }`
- **`mode{ name = …, about = …, games = …, settings = … }`**: The head of a mode, which works on many maps. `areas = { hill = 8 }`: where the map has no such area, it is a circle in the middle; `options` are those of the match that nobody can change.  
  `mode{ name = "Only bows", games = { "s3", "s4" } }`

## Match

`match`: written with a dot, as in `match.draw()`.

- **`match.time`**: Seconds since the beginning, at normal speed.  
  `print(match.time)`
- **`match.games`**: The games that are played: "s1", "s2", "s3", "s4", "wl".  
  `print(match.games[1])`
- **`match.difficulty`**: How hard it shall be: 0 easy, 1 normal, 2 hard.  
  `print(match.difficulty)`
- **`match.usual_end`**: False: nobody wins or is out by the rules of the game; the script says who. `player_lost` is still told.  
  `match.usual_end = false`
- **`match.has(word)`** → *boolean*: Whether somebody here has something, or can do it: "ships", "magic", "free_soldiers", "levels", "treaties", "fog".  
  `print(match.has("ships"))`
- **`match.middle`**: The place that is about as far for everybody, and that everybody can walk to.  
  `player(1):look(match.middle)`
- **`match.win(who)`**: A player, a team or a list of them has won, all together.  
  `match.win(player(1))`
- **`match.draw()`**: The match is over, and all who are still in it have won.  
  `match.draw()`
- **`match.peace(on?)`**: Nobody can attack anybody, or it is over with `false`.  
  `match.peace(true)`

## Player

`player(1)`, `e.player` of an event. Teams and lists have all of it too: `players:give("board", 5)` gives to everybody.

- **`player.number`**: From 1.  
  `print(player(1).number)`
- **`player.tribe`**: "roman", "viking", "mayan", "trojan", "dark", "egyptian", "asian", "amazon" and so on.  
  `print(player(1).tribe)`
- **`player.game`**: The game whose rules the player plays by, like "s4".  
  `print(player(1).game)`
- **`player.team`**: The player's team at the beginning.  
  `player(1).team:say("Hello!")`
- **`player.alive`**: Whether the player is still in it.  
  `print(player(1).alive)`
- **`player.start`**: The place where the player began.  
  `player(1):look(player(1).start)`
- **`player:count(what, area?)`** → *integer*: How many the player has: goods in stock, finished buildings, people, or points of land with "land".  
  `print(player(1):count("board"))`
- **`player:buildings(what?, area?)`** → *Buildings*: The player's finished buildings, the oldest first.  
  `print(#player(1):buildings("towers"))`
- **`player:units(what?, area?)`** → *Units*: The player's people, ships and machines, the oldest first.  
  `player(1):units("soldiers"):go(player(1).start)`
- **`player:has(word)`** → *boolean*: Whether the player's people know something at all, or can do it: "ships", "magic", "free_soldiers" and so on.  
  `print(player(1):has("vineyard"))`
- **`player:allowed(what)`** → *boolean*: Whether the player may build or have it.  
  `print(player(1):allowed("castle"))`
- **`player:give(what, how many?, where?)`** → *integer*: Goods or people out of nothing, at home if no place is given. Answers how many found room.  
  `player(1):give("board", 20)`
- **`player:take(what, how many?)`** → *integer*: Takes goods away, all without a number. Answers how many it were.  
  `player(1):take("goods")`
- **`player:create(whom, how many?, where?, { level = … }?)`** → *Units*: New people, ships or machines. Answers a list that takes orders.  
  `player(1):create("swordsman", 10, player(1).start, { level = 2 })`
- **`player:build(what, where, { site = true }?)`** → *Building*: A finished building, or a building site, as near as there is room. Answers it.  
  `player(1):build("tower", player(1).start)`
- **`player:forbid(what)`**: The player may not build or have it from now on. What is there stays.  
  `players:forbid("soldiers")`
- **`player:allow(what)`**: Takes a `forbid` back.  
  `players:allow("bowman")`
- **`player:peace(with whom, on?)`**: A treaty between players, where there are treaties (Settlers III).  
  `player(1):peace(player(2))`
- **`player:reveal(area?, seconds?)`**: Shows the player a part of the map, or all of it.  
  `player(1):reveal(area(player(2).start, 10), 60)`
- **`player:say(text, where?)`**: A message for the player. With a place one can jump there.  
  `player(1):say("Hello!")`
- **`player:look(where)`**: Moves the player's view.  
  `player(1):look(player(1).start)`
- **`player:ask{ text = …, who = …, answers = { … } }`** → *string*: Asks the player and waits for the answer: the word of what was chosen. Without `answers` one can only go on. After `seconds`, or if nobody sits there, it answers `otherwise`, or nil without it.  
  `local a = player(1):ask{ who = "The elder", text = "Will you help us?", answers = { yes = "Of course.", no = "Never!" }, seconds = 60, otherwise = "no" }`
- **`player:win()`**: The player has won. A list or a team wins together.  
  `player(1):win()`
- **`player:lose()`**: The player is out.  
  `player(2):lose()`

## Team

`player(1).team`, `teams[1]`. A team also has everything a player has.

- **`team.number`**: Its place in `teams`.  
  `print(teams[1].number)`
- **`team.players`**: Everybody in it.  
  `print(#teams[1].players)`
- **`team.people`**: The people in it.  
  `print(#teams[1].people)`
- **`team.computers`**: The computer players in it.  
  `print(#teams[1].computers)`
- **`team.alive`**: Whether somebody of it is still in it.  
  `print(teams[1].alive)`

## Players

`players`, `team.players`. A list goes from 1 to `#list` and also has everything a player has.

- **`players.people`**: Of `players`: those who sit at a machine.  
  `players.people:say("Hello!")`
- **`players.computers`**: Of `players`: the computer players.  
  `print(#players.computers)`

## Place

`place(100, 120)`, `player(1).start`.

- **`place.x`**: From the left.  
  `print(player(1).start.x)`
- **`place.y`**: From the top.  
  `print(player(1).start.y)`
- **`place:edge()`** → *Place*: The nearest point at the edge of the map from which one can walk here.  
  `local gate = player(1).start:edge()`
- **`place:distance(to where)`** → *integer*: How far it is, in points of the map.  
  `print(player(1).start:distance(player(2).start))`

## Area

`area("hill")` for one that is drawn in the map, `area(player(1).start, 12)` for a circle.

- **`area.center`**: Its middle.  
  `player(1):look(area(player(2).start, 9).center)`
- **`area.radius`**: From the middle to its edge.  
  `print(area(player(1).start, 9).radius)`
- **`area:has(thing)`** → *boolean*: Whether a place, a building or somebody is in it.  
  `print(area(player(1).start, 9):has(player(1).start))`
- **`area:count(what, whose?)`** → *integer*: How many there are in it, of everybody or of some players.  
  `print(area(player(1).start, 20):count("soldiers", player(2)))`
- **`area:units(what?, whose?)`** → *Units*: Who is in it.  
  `area(player(1).start, 20):units("soldiers", player(2)):remove()`
- **`area:buildings(what?, whose?)`** → *Buildings*: The finished buildings in it.  
  `print(#area(player(1).start, 20):buildings())`
- **`area:holder()`** → *Team*: The team that owns more than half of its land, or nil.  
  `print(area(player(1).start, 9):holder() == player(1).team)`

## Building

`player(1):buildings("towers")[1]`, `named("old castle")`. A list of buildings has all of it, too.

- **`building.kind`**: What it is.  
  `print(player(1):buildings()[1].kind)`
- **`building.player`**: Whose it is.  
  `print(player(1):buildings()[1].player == player(1))`
- **`building.place`**: Where it stands.  
  `player(1):look(player(1):buildings()[1].place)`
- **`building.finished`**: False: it is a building site.  
  `print(player(1):buildings()[1].finished)`
- **`building.alive`**: Whether it still stands.  
  `print(player(1):buildings()[1].alive)`
- **`building:is(what)`** → *boolean*: Whether it is one of these.  
  `print(player(1):buildings()[1]:is("towers"))`
- **`building:man(whom, how many?, { level = … }?)`** → *integer*: New soldiers inside. Answers how many there was room for.  
  `player(1):buildings("towers")[1]:man("swordsman", 1)`
- **`building:give_to(player)`**: The tower belongs to somebody else with everything around it.  
  `player(1):buildings("towers")[1]:give_to(player(2))`
- **`building:remove()`**: It is gone.  
  `player(1):buildings("towers")[1]:remove()`

## Unit

People, ships and machines: `player(1):units("soldiers")[1]`. A list of them has all of it, too.

- **`unit.kind`**: What it is.  
  `print(player(1):units()[1].kind)`
- **`unit.player`**: Whose it is.  
  `print(player(1):units()[1].player == player(1))`
- **`unit.place`**: Where it is.  
  `player(1):look(player(1):units()[1].place)`
- **`unit.level`**: Of soldiers: 1 to 3.  
  `print(player(1):units("soldiers")[1].level)`
- **`unit.health`**: In percent.  
  `print(player(1):units("soldiers")[1].health)`
- **`unit.alive`**: Whether it still lives.  
  `print(player(1):units()[1].alive)`
- **`unit:is(what)`** → *boolean*: Whether it is one of these.  
  `print(player(1):units()[1]:is("soldiers"))`
- **`unit:go(where)`**: Soldiers, specialists, ships and machines go there and fight whom they meet.  
  `player(1):units("soldiers"):go(player(1).start)`
- **`unit:attack(whom)`**: Attacks a player, a building, a place, "nearest" or "weakest" until nothing is left.  
  `player(2):units("soldiers"):attack(player(1))`
- **`unit:remove()`**: It is gone, without a trace.  
  `player(2):units("soldiers"):remove()`

## Clock

What `clock{…}` answers with.

- **`clock.left`**: Seconds until it is over. It can be set, too.  
  `local c = clock{ text = "Peace", seconds = 60 }  c.left = c.left + 30`
- **`clock.running`**: Whether it runs.  
  `print(clock{ text = "Peace", seconds = 60 }.running)`
- **`clock:pause()`**: It stands still.  
  `clock{ text = "Peace", seconds = 60 }:pause()`
- **`clock:go()`**: It runs on.  
  `clock{ text = "Peace", seconds = 60, paused = true }:go()`
- **`clock:wait()`**: Waits until it is over.  
  `clock{ text = "Peace", seconds = 60 }:wait()`
- **`clock:remove()`**: It is gone; nothing is told.  
  `clock{ text = "Peace", seconds = 60 }:remove()`

## Goal

What `goal{…}` answers with.

- **`goal.now`**: How far it is. It can be set, too, if the goal does not count by itself.  
  `local g = goal{ text = "Three towers", of = 3 }  g.now = g.now + 1`
- **`goal.of`**: How many are needed; 0: the script says when.  
  `print(goal{ text = "Three towers", of = 3 }.of)`
- **`goal.state`**: "open", "done" or "failed".  
  `print(goal{ text = "Survive" }.state)`
- **`goal:done()`**: It is reached.  
  `goal{ text = "Survive" }:done()`
- **`goal:fail()`**: It cannot be reached any more.  
  `goal{ text = "Survive" }:fail()`
- **`goal:show()`**: It stands on the screen again.  
  `goal{ text = "Survive", hidden = true }:show()`
- **`goal:hide()`**: It is still a goal, but nobody sees it.  
  `goal{ text = "Survive" }:hide()`

## Score

What `score{…}` answers with.

- **`score:best()`** → *Team*: The team with the most points, nil if several have as many.  
  `local s = score{ text = "Land", count = function(t) return t:count("land") end }  print(s:best())`
- **`score:of(team)`** → *integer*: What a team had when it was counted the last time, about a second ago.  
  `local s = score{ text = "Land", count = function(t) return t:count("land") end }  print(s:of(teams[1]))`
- **`score:show()`**: It stands on the screen again.  
  `score{ text = "Land", count = function(t) return t:count("land") end, hidden = true }:show()`
- **`score:hide()`**: It counts on, but nobody sees it.  
  `score{ text = "Land", count = function(t) return t:count("land") end }:hide()`

## Handler

What `on`, `once`, `every`, `after` and `start` answer with.

- **`handler:stop()`**: It does nothing any more.  
  `local h = every(30, function() print(match.time) end)  h:stop()`

## Events

For `on`, `once` and `wait_for`. What an event has can also be asked for: `on("building_lost", { player = player(1), what = "castle" }, function(e) … end)`.

| Event | What it has | When |
|---|---|---|
| `building_placed` | `player` `place` `building` `what` | A building site was set up. |
| `building_finished` | `player` `place` `building` `what` | A building is ready. |
| `building_lost` | `player` `place` `what` `by` | A building is gone: burnt, torn down, lost with the land. `by` is nil if nobody else did it. |
| `building_taken` | `player` `place` `building` `what` `from` | A tower has a new owner, `player`. |
| `unit_made` | `player` `place` `unit` `what` | Somebody came out of a house or learned a trade. |
| `unit_died` | `player` `place` `what` `by` | Somebody is dead. `by` is nil if nobody else did it. |
| `attacked` | `player` `place` `by` | A fight begins: `player` was hit. More hits near there belong to the same fight. |
| `area_entered` | `player` `place` `area` `unit` `what` | Somebody walked into an area. It is looked at once a second. |
| `area_left` | `player` `place` `area` `unit` `what` | Somebody walked out of an area. |
| `area_taken` | `place` `area` `team` `from` | More than half of an area belongs to `team` now, or no longer to anybody. It is looked at once a second. |
| `found` | `player` `place` `what` | A geologist found something. |
| `ship_finished` | `player` `place` `unit` `what` | A ship is ready. |
| `vehicle_finished` | `player` `place` `unit` `what` | A war machine or a cart is ready. |
| `spell_cast` | `player` `place` `what` | A priest cast a spell. |
| `player_lost` | `player` `place` | A player is out: no tower left, or beaten by a rule. This is told also with `match.usual_end = false`. |
| `match_over` | `teams` | Somebody has won. |
| `clock_over` | `clock` | A clock of this script is at zero. |
| `goal_done` | `goal` | A goal of this script is reached. |

## The head

What a mode says about itself stands in `mode{…}`: `name`, `about`, `author`, `games`, `areas`, `settings`, `seat`, `options`. For the script of a map it is `map{…}`: `name`, `about`, `author`, `areas`, `settings`, `seat`, `options`, `names`. One of the `settings` has `default`, `text`, `about`, `from`, `to`, `choices`.

## Goods, buildings, people

Every word is understood in both games if there is a tick for both. `iron-mine` and `Iron mine` are the same as `iron_mine`.

### Goods

| Word | | Settlers III | Settlers IV |
|---|---|---|---|
| `log` | Logs | ✓ | ✓ |
| `board` | Boards | ✓ | ✓ |
| `stone` | Stones | ✓ | ✓ |
| `fish` | Fish | ✓ | ✓ |
| `grain` | Grain | ✓ | ✓ |
| `flour` | Flour | ✓ | ✓ |
| `water` | Water | ✓ | ✓ |
| `bread` | Bread | ✓ | ✓ |
| `meat` | Meat | ✓ | ✓ |
| `beer` | Beer | ✓ |  |
| `coal` | Coal | ✓ | ✓ |
| `iron_ore` | Iron ore | ✓ | ✓ |
| `gold_ore` | Gold ore | ✓ | ✓ |
| `sulfur` | Sulfur | ✓ | ✓ |
| `iron` | Iron | ✓ | ✓ |
| `gold` | Gold bars | ✓ | ✓ |
| `sword` | Swords | ✓ | ✓ |
| `bow` | Bows | ✓ | ✓ |
| `armour` | Armour |  | ✓ |
| `ammo` | Ammunition |  | ✓ |
| `axe` | Axes | ✓ | ✓ |
| `saw` | Saws | ✓ | ✓ |
| `pickaxe` | Pickaxes | ✓ | ✓ |
| `shovel` | Shovels | ✓ | ✓ |
| `hammer` | Hammers | ✓ | ✓ |
| `scythe` | Scythes | ✓ | ✓ |
| `fishing_rod` | Fishing rods | ✓ | ✓ |
| `animal` | Animals for slaughter | ✓ | ✓ |
| `gunpowder` | Gunpowder | ✓ | ✓ |
| `honey` | Honey | ✓ | ✓ |
| `spear` | Spears | ✓ |  |
| `gems` | Gems | ✓ |  |
| `rice` | Rice | ✓ |  |
| `temple_drink` | Drink for the temple | ✓ | ✓ |
| `s4:agave` | agave |  | ✓ |
| `s4:ammo` | ammo |  | ✓ |
| `s4:armor` | armor |  | ✓ |
| `s4:axe` | axe |  | ✓ |
| `s4:battleaxe` | battleaxe |  | ✓ |
| `s4:blowgun` | blowgun |  | ✓ |
| `s4:board` | board |  | ✓ |
| `s4:bow` | bow |  | ✓ |
| `s4:bread` | bread |  | ✓ |
| `s4:coal` | coal |  | ✓ |
| `s4:fish` | fish |  | ✓ |
| `s4:flour` | flour |  | ✓ |
| `s4:goat` | goat |  | ✓ |
| `s4:goldbar` | goldbar |  | ✓ |
| `s4:goldore` | goldore |  | ✓ |
| `s4:grain` | grain |  | ✓ |
| `s4:gunpowder` | gunpowder |  | ✓ |
| `s4:hammer` | hammer |  | ✓ |
| `s4:honey` | honey |  | ✓ |
| `s4:ironbar` | ironbar |  | ✓ |
| `s4:ironore` | ironore |  | ✓ |
| `s4:log` | log |  | ✓ |
| `s4:mead` | mead |  | ✓ |
| `s4:meat` | meat |  | ✓ |
| `s4:pickaxe` | pickaxe |  | ✓ |
| `s4:pig` | pig |  | ✓ |
| `s4:rod` | rod |  | ✓ |
| `s4:saw` | saw |  | ✓ |
| `s4:scythe` | scythe |  | ✓ |
| `s4:sheep` | sheep |  | ✓ |
| `s4:shovel` | shovel |  | ✓ |
| `s4:stone` | stone |  | ✓ |
| `s4:sulfur` | sulfur |  | ✓ |
| `s4:sword` | sword |  | ✓ |
| `s4:tequila` | tequila |  | ✓ |
| `s4:water` | water |  | ✓ |
| `s4:wine` | wine |  | ✓ |
| `s4:backpackcatapult` | backpackcatapult |  | ✓ |
| `s4:goose` | goose |  | ✓ |
| `s4:explosivearrow` | explosivearrow |  | ✓ |
| `s4:sunfloweroil` | sunfloweroil |  | ✓ |
| `s4:sunflower` | sunflower |  | ✓ |
| `s3:axe` | axe | ✓ |  |
| `s3:bow` | bow | ✓ |  |
| `s3:blade` | blade | ✓ |  |
| `s3:bread` | bread | ✓ |  |
| `s3:coal` | coal | ✓ |  |
| `s3:crop` | crop | ✓ |  |
| `s3:fish` | fish | ✓ |  |
| `s3:fishingrod` | fishingrod | ✓ |  |
| `s3:flour` | flour | ✓ |  |
| `s3:gold` | gold | ✓ |  |
| `s3:goldore` | goldore | ✓ |  |
| `s3:hammer` | hammer | ✓ |  |
| `s3:iron` | iron | ✓ |  |
| `s3:ironore` | ironore | ✓ |  |
| `s3:meat` | meat | ✓ |  |
| `s3:pick` | pick | ✓ |  |
| `s3:pig` | pig | ✓ |  |
| `s3:plank` | plank | ✓ |  |
| `s3:saw` | saw | ✓ |  |
| `s3:scythe` | scythe | ✓ |  |
| `s3:spear` | spear | ✓ |  |
| `s3:stone` | stone | ✓ |  |
| `s3:sword` | sword | ✓ |  |
| `s3:trunk` | trunk | ✓ |  |
| `s3:water` | water | ✓ |  |
| `s3:wine` | wine | ✓ |  |
| `s3:mead` | mead | ✓ |  |
| `s3:honey` | honey | ✓ |  |
| `s3:gems` | gems | ✓ |  |
| `s3:sulfur` | sulfur | ✓ |  |
| `s3:rice` | rice | ✓ |  |
| `s3:keg` | keg | ✓ |  |
| `s3:liquor` | liquor | ✓ |  |
| `s3:gun_powder` | gun powder | ✓ |  |
| `s3:agave` | agave | ✓ |  |
| `s3:agave_spirit` | agave spirit | ✓ |  |
| `s3:sunflower` | sunflower | ✓ |  |
| `s3:sunflower_oil` | sunflower oil | ✓ |  |
| `s3:battle_axe` | battle axe | ✓ |  |
| `s3:blowgun` | blowgun | ✓ |  |
| `s3:backpack_catapult` | backpack catapult | ✓ |  |
| `s3:medic_bag` | medic bag | ✓ |  |
| `goods` | goods, several | ✓ | ✓ |
| `food` | food, several | ✓ | ✓ |
| `weapons` | weapons, several | ✓ | ✓ |
| `tools` | tools, several | ✓ | ✓ |

### Buildings

| Word | | Settlers III | Settlers IV |
|---|---|---|---|
| `woodcutter` | Woodcutter | ✓ | ✓ |
| `forester` | Forester | ✓ | ✓ |
| `sawmill` | Sawmill | ✓ | ✓ |
| `stonecutter` | Stonecutter | ✓ | ✓ |
| `well` | Well | ✓ | ✓ |
| `fisher` | Fisherman | ✓ | ✓ |
| `hunter` | Hunter |  | ✓ |
| `farm` | Grain farm | ✓ | ✓ |
| `mill` | Mill | ✓ | ✓ |
| `bakery` | Bakery | ✓ | ✓ |
| `ranch` | Animal farm | ✓ | ✓ |
| `slaughterhouse` | Slaughterhouse | ✓ | ✓ |
| `drink` | Drink for the temple, several | ✓ | ✓ |
| `brewery` | Brewery | ✓ |  |
| `coal_mine` | Coal mine | ✓ | ✓ |
| `iron_mine` | Iron mine | ✓ | ✓ |
| `gold_mine` | Gold mine | ✓ | ✓ |
| `stone_mine` | Stone mine | ✓ | ✓ |
| `sulfur_mine` | Sulfur mine | ✓ | ✓ |
| `charcoal_maker` | Charcoal maker | ✓ | ✓ |
| `iron_smelter` | Iron smelter | ✓ | ✓ |
| `gold_smelter` | Gold smelter | ✓ | ✓ |
| `toolsmith` | Toolsmith | ✓ | ✓ |
| `weaponsmith` | Weaponsmith | ✓ | ✓ |
| `barracks` | Barracks | ✓ | ✓ |
| `siege_workshop` | Vehicle hall | ✓ | ✓ |
| `ammo_maker` | Ammunition maker |  | ✓ |
| `healer` | Healer | ✓ | ✓ |
| `home_small` | Small residence | ✓ | ✓ |
| `home` | Medium residence | ✓ | ✓ |
| `home_big` | Large residence | ✓ | ✓ |
| `temple_small` | Small temple | ✓ | ✓ |
| `temple_big` | Large temple | ✓ | ✓ |
| `storehouse` | Storehouse | ✓ | ✓ |
| `market` | Market place | ✓ | ✓ |
| `donkey_farm` | Donkey breeder | ✓ | ✓ |
| `harbour` | Harbour | ✓ | ✓ |
| `shipyard` | Shipyard | ✓ | ✓ |
| `lookout` | Lookout tower | ✓ | ✓ |
| `tower` | Small tower | ✓ | ✓ |
| `tower_big` | Large tower | ✓ | ✓ |
| `castle` | Castle | ✓ | ✓ |
| `statue` | Ornament |  | ✓ |
| `s4:woodcutterhut` | woodcutterhut |  | ✓ |
| `s4:foresterhut` | foresterhut |  | ✓ |
| `s4:sawmill` | sawmill |  | ✓ |
| `s4:stonecutterhut` | stonecutterhut |  | ✓ |
| `s4:waterworkhut` | waterworkhut |  | ✓ |
| `s4:fisherhut` | fisherhut |  | ✓ |
| `s4:hunterhut` | hunterhut |  | ✓ |
| `s4:slaughterhouse` | slaughterhouse |  | ✓ |
| `s4:mill` | mill |  | ✓ |
| `s4:bakery` | bakery |  | ✓ |
| `s4:grainfarm` | grainfarm |  | ✓ |
| `s4:animalranch` | animalranch |  | ✓ |
| `s4:donkeyranch` | donkeyranch |  | ✓ |
| `s4:stonemine` | stonemine |  | ✓ |
| `s4:ironmine` | ironmine |  | ✓ |
| `s4:goldmine` | goldmine |  | ✓ |
| `s4:coalmine` | coalmine |  | ✓ |
| `s4:sulfurmine` | sulfurmine |  | ✓ |
| `s4:smeltgold` | smeltgold |  | ✓ |
| `s4:smeltiron` | smeltiron |  | ✓ |
| `s4:toolsmith` | toolsmith |  | ✓ |
| `s4:weaponsmith` | weaponsmith |  | ✓ |
| `s4:vehiclehall` | vehiclehall |  | ✓ |
| `s4:barracks` | barracks |  | ✓ |
| `s4:charcoalmaker` | charcoalmaker |  | ✓ |
| `s4:trainingcenter` | trainingcenter |  | ✓ |
| `s4:healerhut` | healerhut |  | ✓ |
| `s4:ammomakerhut` | ammomakerhut |  | ✓ |
| `s4:gunpowdermakerhut` | gunpowdermakerhut |  | ✓ |
| `s4:landscapemakerhut` | landscapemakerhut |  | ✓ |
| `s4:shipyard` | shipyard |  | ✓ |
| `s4:port` | port |  | ✓ |
| `s4:marketplace` | marketplace |  | ✓ |
| `s4:storagearea` | storagearea |  | ✓ |
| `s4:vinyard` | vinyard |  | ✓ |
| `s4:agavefarmerhut` | agavefarmerhut |  | ✓ |
| `s4:tequilamakerhut` | tequilamakerhut |  | ✓ |
| `s4:beekeeperhut` | beekeeperhut |  | ✓ |
| `s4:meadmakerhut` | meadmakerhut |  | ✓ |
| `s4:residencesmall` | residencesmall |  | ✓ |
| `s4:residencemedium` | residencemedium |  | ✓ |
| `s4:residencebig` | residencebig |  | ✓ |
| `s4:smalltemple` | smalltemple |  | ✓ |
| `s4:bigtemple` | bigtemple |  | ✓ |
| `s4:lookouttower` | lookouttower |  | ✓ |
| `s4:guardtowersmall` | guardtowersmall |  | ✓ |
| `s4:guardtowerbig` | guardtowerbig |  | ✓ |
| `s4:castle` | castle |  | ✓ |
| `s4:mushroomfarm` | mushroomfarm |  | ✓ |
| `s4:darktemple` | darktemple |  | ✓ |
| `s4:fortress` | fortress |  | ✓ |
| `s4:porta` | porta |  | ✓ |
| `s4:portb` | portb |  | ✓ |
| `s4:portc` | portc |  | ✓ |
| `s4:portd` | portd |  | ✓ |
| `s4:porte` | porte |  | ✓ |
| `s4:portf` | portf |  | ✓ |
| `s4:shipyarda` | shipyarda |  | ✓ |
| `s4:shipyardb` | shipyardb |  | ✓ |
| `s4:shipyardc` | shipyardc |  | ✓ |
| `s4:shipyardd` | shipyardd |  | ✓ |
| `s4:shipyarde` | shipyarde |  | ✓ |
| `s4:shipyardf` | shipyardf |  | ✓ |
| `s4:eyecatcher01` | eyecatcher01 |  | ✓ |
| `s4:eyecatcher02` | eyecatcher02 |  | ✓ |
| `s4:eyecatcher03` | eyecatcher03 |  | ✓ |
| `s4:eyecatcher04` | eyecatcher04 |  | ✓ |
| `s4:eyecatcher05` | eyecatcher05 |  | ✓ |
| `s4:eyecatcher06` | eyecatcher06 |  | ✓ |
| `s4:eyecatcher07` | eyecatcher07 |  | ✓ |
| `s4:eyecatcher08` | eyecatcher08 |  | ✓ |
| `s4:eyecatcher09` | eyecatcher09 |  | ✓ |
| `s4:eyecatcher10` | eyecatcher10 |  | ✓ |
| `s4:eyecatcher11` | eyecatcher11 |  | ✓ |
| `s4:eyecatcher12` | eyecatcher12 |  | ✓ |
| `s4:shipyardg` | shipyardg |  | ✓ |
| `s4:shipyardh` | shipyardh |  | ✓ |
| `s4:portg` | portg |  | ✓ |
| `s4:porth` | porth |  | ✓ |
| `s4:manacopterhall` | manacopterhall |  | ✓ |
| `s4:sunfloweroilmakerhut` | sunfloweroilmakerhut |  | ✓ |
| `s4:sunflowerfarmerhut` | sunflowerfarmerhut |  | ✓ |
| `s3:stonecutter` | stonecutter | ✓ |  |
| `s3:forester` | forester | ✓ |  |
| `s3:lumberjack` | lumberjack | ✓ |  |
| `s3:sawmill` | sawmill | ✓ |  |
| `s3:coalmine` | coalmine | ✓ |  |
| `s3:ironmine` | ironmine | ✓ |  |
| `s3:goldmine` | goldmine | ✓ |  |
| `s3:goldmelt` | goldmelt | ✓ |  |
| `s3:ironmelt` | ironmelt | ✓ |  |
| `s3:toolsmith` | toolsmith | ✓ |  |
| `s3:weaponsmith` | weaponsmith | ✓ |  |
| `s3:farm` | farm | ✓ |  |
| `s3:pig_farm` | pig farm | ✓ |  |
| `s3:mill` | mill | ✓ |  |
| `s3:waterworks` | waterworks | ✓ |  |
| `s3:slaughterhouse` | slaughterhouse | ✓ |  |
| `s3:baker` | baker | ✓ |  |
| `s3:fisher` | fisher | ✓ |  |
| `s3:winegrower` | winegrower | ✓ |  |
| `s3:charcoal_burner` | charcoal burner | ✓ |  |
| `s3:donkey_farm` | donkey farm | ✓ |  |
| `s3:small_livinghouse` | small livinghouse | ✓ |  |
| `s3:medium_livinghouse` | medium livinghouse | ✓ |  |
| `s3:big_livinghouse` | big livinghouse | ✓ |  |
| `s3:lookout_tower` | lookout tower | ✓ |  |
| `s3:tower` | tower | ✓ |  |
| `s3:big_tower` | big tower | ✓ |  |
| `s3:castle` | castle | ✓ |  |
| `s3:hospital` | hospital | ✓ |  |
| `s3:barrack` | barrack | ✓ |  |
| `s3:dockyard` | dockyard | ✓ |  |
| `s3:harbor` | harbor | ✓ |  |
| `s3:stock` | stock | ✓ |  |
| `s3:temple` | temple | ✓ |  |
| `s3:big_temple` | big temple | ✓ |  |
| `s3:market_place` | market place | ✓ |  |
| `s3:sulfurmine` | sulfurmine | ✓ |  |
| `s3:gemsmine` | gemsmine | ✓ |  |
| `s3:brewery` | brewery | ✓ |  |
| `s3:rice_farm` | rice farm | ✓ |  |
| `s3:beekeeping` | beekeeping | ✓ |  |
| `s3:distillery` | distillery | ✓ |  |
| `s3:laboratory` | laboratory | ✓ |  |
| `s3:mead_brewery` | mead brewery | ✓ |  |
| `s3:machine_hall` | machine hall | ✓ |  |
| `s3:powder_maker` | powder maker | ✓ |  |
| `s3:agave_farm` | agave farm | ✓ |  |
| `s3:agave_distillery` | agave distillery | ✓ |  |
| `s3:sunflower_farm` | sunflower farm | ✓ |  |
| `s3:oil_press` | oil press | ✓ |  |
| `s3:stonemine` | stonemine | ✓ |  |
| `buildings` | buildings, several | ✓ | ✓ |
| `towers` | towers, several | ✓ | ✓ |
| `mines` | mines, several | ✓ | ✓ |

### People, ships, machines

| Word | | Settlers III | Settlers IV |
|---|---|---|---|
| `carrier` | Carrier | ✓ | ✓ |
| `digger` | Digger | ✓ | ✓ |
| `builder` | Builder | ✓ | ✓ |
| `swordsman` | Swordsman | ✓ | ✓ |
| `bowman` | Bowman | ✓ | ✓ |
| `special_soldier` | Special soldier | ✓ | ✓ |
| `squad_leader` | Squad leader |  | ✓ |
| `priest` | Priest | ✓ | ✓ |
| `pioneer` | Pioneer | ✓ | ✓ |
| `geologist` | Geologist | ✓ | ✓ |
| `thief` | Thief | ✓ | ✓ |
| `gardener` | Gardener |  | ✓ |
| `saboteur` | Saboteur |  | ✓ |
| `donkey` | Donkey | ✓ | ✓ |
| `warship` | Warship |  | ✓ |
| `ferry` | Ferry | ✓ | ✓ |
| `trade_ship` | Trading ship | ✓ | ✓ |
| `war_machine` | War machine | ✓ | ✓ |
| `cart` | Cart |  | ✓ |
| `s4:charcoalmaker` | charcoalmaker |  | ✓ |
| `s4:carrier` | carrier |  | ✓ |
| `s4:digger` | digger |  | ✓ |
| `s4:builder` | builder |  | ✓ |
| `s4:woodcutter` | woodcutter |  | ✓ |
| `s4:stonecutter` | stonecutter |  | ✓ |
| `s4:forester` | forester |  | ✓ |
| `s4:farmergrain` | farmergrain |  | ✓ |
| `s4:farmeranimals` | farmeranimals |  | ✓ |
| `s4:fisher` | fisher |  | ✓ |
| `s4:waterworker` | waterworker |  | ✓ |
| `s4:hunter` | hunter |  | ✓ |
| `s4:sawmillworker` | sawmillworker |  | ✓ |
| `s4:smelter` | smelter |  | ✓ |
| `s4:mineworker` | mineworker |  | ✓ |
| `s4:smith` | smith |  | ✓ |
| `s4:miller` | miller |  | ✓ |
| `s4:baker` | baker |  | ✓ |
| `s4:butcher` | butcher |  | ✓ |
| `s4:shipyardworker` | shipyardworker |  | ✓ |
| `s4:healer` | healer |  | ✓ |
| `s4:ammomaker` | ammomaker |  | ✓ |
| `s4:vehiclemaker` | vehiclemaker |  | ✓ |
| `s4:vintner` | vintner |  | ✓ |
| `s4:beekeeper` | beekeeper |  | ✓ |
| `s4:meadmaker` | meadmaker |  | ✓ |
| `s4:agavefarmer` | agavefarmer |  | ✓ |
| `s4:tequilamaker` | tequilamaker |  | ✓ |
| `s4:swordsman` | swordsman |  | ✓ |
| `s4:bowman` | bowman |  | ✓ |
| `s4:medic` | medic |  | ✓ |
| `s4:axewarrior` | axewarrior |  | ✓ |
| `s4:blowgunwarrior` | blowgunwarrior |  | ✓ |
| `s4:squadleader` | squadleader |  | ✓ |
| `s4:priest` | priest |  | ✓ |
| `s4:saboteur` | saboteur |  | ✓ |
| `s4:pioneer` | pioneer |  | ✓ |
| `s4:thief` | thief |  | ✓ |
| `s4:geologist` | geologist |  | ✓ |
| `s4:gardener` | gardener |  | ✓ |
| `s4:landscaper` | landscaper |  | ✓ |
| `s4:darkgardener` | darkgardener |  | ✓ |
| `s4:mushroomfarmer` | mushroomfarmer |  | ✓ |
| `s4:shaman` | shaman |  | ✓ |
| `s4:slaved_settler` | slaved settler |  | ✓ |
| `s4:temple_servant` | temple servant |  | ✓ |
| `s4:donkey` | donkey |  | ✓ |
| `s4:backpackcatapultist` | backpackcatapultist |  | ✓ |
| `s4:sunflowerfarmer` | sunflowerfarmer |  | ✓ |
| `s4:sunfloweroilmaker` | sunfloweroilmaker |  | ✓ |
| `s4:manacoptermaster` | manacoptermaster |  | ✓ |
| `s4:warship` | warship |  | ✓ |
| `s4:ferry` | ferry |  | ✓ |
| `s4:transportship` | transportship |  | ✓ |
| `s4:warmachine` | warmachine |  | ✓ |
| `s4:cart` | cart |  | ✓ |
| `s3:bearer` | bearer | ✓ |  |
| `s3:smith` | smith | ✓ |  |
| `s3:lumberjack_worker` | lumberjack worker | ✓ |  |
| `s3:stonecutter_worker` | stonecutter worker | ✓ |  |
| `s3:sawmiller` | sawmiller | ✓ |  |
| `s3:forester_worker` | forester worker | ✓ |  |
| `s3:melter` | melter | ✓ |  |
| `s3:miner` | miner | ✓ |  |
| `s3:fisherman` | fisherman | ✓ |  |
| `s3:farmer` | farmer | ✓ |  |
| `s3:miller` | miller | ✓ |  |
| `s3:baker_worker` | baker worker | ✓ |  |
| `s3:pig_farmer` | pig farmer | ✓ |  |
| `s3:donkey_farmer` | donkey farmer | ✓ |  |
| `s3:slaughterer` | slaughterer | ✓ |  |
| `s3:charcoal_burner_worker` | charcoal burner worker | ✓ |  |
| `s3:waterworker` | waterworker | ✓ |  |
| `s3:winegrower_worker` | winegrower worker | ✓ |  |
| `s3:healer` | healer | ✓ |  |
| `s3:dockworker` | dockworker | ✓ |  |
| `s3:bricklayer` | bricklayer | ✓ |  |
| `s3:digger` | digger | ✓ |  |
| `s3:thief` | thief | ✓ |  |
| `s3:pioneer` | pioneer | ✓ |  |
| `s3:geologist` | geologist | ✓ |  |
| `s3:mage` | mage | ✓ |  |
| `s3:swordsman` | swordsman | ✓ |  |
| `s3:pikeman` | pikeman | ✓ |  |
| `s3:bowman` | bowman | ✓ |  |
| `s3:donkey` | donkey | ✓ |  |
| `s3:whiteflagged_donkey` | whiteflagged donkey | ✓ |  |
| `s3:ferry` | ferry | ✓ |  |
| `s3:cargo_ship` | cargo ship | ✓ |  |
| `s3:brewer` | brewer | ✓ |  |
| `s3:rice_farmer` | rice farmer | ✓ |  |
| `s3:beekeeper` | beekeeper | ✓ |  |
| `s3:distiller` | distiller | ✓ |  |
| `s3:alchemist` | alchemist | ✓ |  |
| `s3:mead_brewer` | mead brewer | ✓ |  |
| `s3:powder_maker_worker` | powder maker worker | ✓ |  |
| `s3:machine_builder` | machine builder | ✓ |  |
| `s3:catapult` | catapult | ✓ |  |
| `s3:ballista` | ballista | ✓ |  |
| `s3:cannon` | cannon | ✓ |  |
| `s3:gong` | gong | ✓ |  |
| `s3:agave_farmer` | agave farmer | ✓ |  |
| `s3:agave_distiller` | agave distiller | ✓ |  |
| `s3:sunflower_farmer` | sunflower farmer | ✓ |  |
| `s3:oil_presser` | oil presser | ✓ |  |
| `s3:axe_warrior` | axe warrior | ✓ |  |
| `s3:blowgunner` | blowgunner | ✓ |  |
| `s3:backpack_catapultist` | backpack catapultist | ✓ |  |
| `s3:medic` | medic | ✓ |  |
| `s3:thors_hammer` | thors hammer | ✓ |  |
| `s3:powder_thrower` | powder thrower | ✓ |  |
| `s3:arrow_thrower` | arrow thrower | ✓ |  |
| `s3:stone_thrower` | stone thrower | ✓ |  |
| `units` | units, several | ✓ | ✓ |
| `soldiers` | soldiers, several | ✓ | ✓ |
| `workers` | workers, several | ✓ | ✓ |
| `ships` | ships, several | ✓ | ✓ |
| `vehicles` | vehicles, several | ✓ | ✓ |

### Spells

| Word | | Settlers III | Settlers IV |
|---|---|---|---|
| `s4:spell_gift` | spell gift |  | ✓ |
| `s4:spell_exchange` | spell exchange |  | ✓ |
| `s4:spell_food` | spell food |  | ✓ |
| `s4:spell_land` | spell land |  | ✓ |
| `s4:spell_defence` | spell defence |  | ✓ |
| `s4:spell_attack` | spell attack |  | ✓ |
| `s4:spell_soldiers` | spell soldiers |  | ✓ |
| `s4:spell_special` | spell special |  | ✓ |
| `s3:spell_roman_eye` | spell roman eye | ✓ |  |
| `s3:spell_irrigate` | spell irrigate | ✓ |  |
| `s3:spell_green_thumb` | spell green thumb | ✓ |  |
| `s3:spell_defeatism` | spell defeatism | ✓ |  |
| `s3:spell_desertification` | spell desertification | ✓ |  |
| `s3:spell_drain_moor` | spell drain moor | ✓ |  |
| `s3:spell_convert_food` | spell convert food | ✓ |  |
| `s3:spell_burn_forest` | spell burn forest | ✓ |  |
| `s3:spell_melt_snow` | spell melt snow | ✓ |  |
| `s3:spell_summon_stone` | spell summon stone | ✓ |  |
| `s3:spell_summon_fish` | spell summon fish | ✓ |  |
| `s3:spell_amazon_eye` | spell amazon eye | ✓ |  |
| `s3:spell_summon_forest` | spell summon forest | ✓ |  |
| `s3:spell_freeze_foes` | spell freeze foes | ✓ |  |
| `s3:spell_send_goods` | spell send goods | ✓ |  |
| `s3:spell_gifts` | spell gifts | ✓ |  |
| `s3:spell_gilding` | spell gilding | ✓ |  |
| `s3:spell_curse_mountain` | spell curse mountain | ✓ |  |
| `s3:spell_defect` | spell defect | ✓ |  |
| `s3:spell_increase_morale` | spell increase morale | ✓ |  |
| `s3:spell_send_foes` | spell send foes | ✓ |  |
| `s3:spell_curse_bowman` | spell curse bowman | ✓ |  |
| `s3:spell_melt_stone` | spell melt stone | ✓ |  |
| `s3:spell_shield` | spell shield | ✓ |  |
| `s3:spell_motivate_swordsman` | spell motivate swordsman | ✓ |  |
| `s3:spell_call_help` | spell call help | ✓ |  |
| `s3:spell_remove_gold` | spell remove gold | ✓ |  |
| `s3:spell_call_goods` | spell call goods | ✓ |  |
| `s3:spell_destroy_arrows` | spell destroy arrows | ✓ |  |
| `s3:spell_bloodlust` | spell bloodlust | ✓ |  |
| `s3:spell_fear` | spell fear | ✓ |  |
| `s3:spell_wrath_of_thor` | spell wrath of thor | ✓ |  |
| `s3:spell_punish_bowmen` | spell punish bowmen | ✓ |  |
| `s3:spell_raise_rank` | spell raise rank | ✓ |  |
| `s3:spell_restock_mines` | spell restock mines | ✓ |  |
| `s3:spell_fortify_doors` | spell fortify doors | ✓ |  |
| `s3:spell_invisibility` | spell invisibility | ✓ |  |
| `s3:spell_pacify` | spell pacify | ✓ |  |
| `s3:spell_lightning` | spell lightning | ✓ |  |
| `s3:spell_more_resources` | spell more resources | ✓ |  |
| `spells` | spells, several | ✓ | ✓ |

`land` counts points of land. `has` also knows `ships`, `magic`, `roads`, `vehicles`, `free_soldiers`, `levels`, `treaties`, `fog`.
