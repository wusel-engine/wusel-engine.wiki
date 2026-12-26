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
- **`rule{ when = …, does = … }`** → *Handler*: When all in `when` is true, all in `does` happens. It looks once a second, or with `on` when that event happens, rests for `pause` minutes (1 if nothing is said) and does it at most `times` times.  
  `rule{ when = { { "soldiers", player(1), "<", 10 } }, does = { { "give", player(1), "swordsman", 5 } }, pause = 10, times = 3 }`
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
- **`player.tribe`**: "roman", "viking", "mayan", "trojan", "dark", "egyptian", "asian", "amazon", "nubian", "japanese", "barbarians" and so on.  
  `print(player(1).tribe)`
- **`player.game`**: The game whose rules the player plays by, like "s4".  
  `print(player(1).game)`
- **`player.team`**: The player's team at the beginning.  
  `player(1).team:say("Hello!")`
- **`player.alive`**: Whether the player is still in it.  
  `print(player(1).alive)`
- **`player.start`**: The place where the player began. In The Settlers I there is none until the castle stands.  
  `player(1):look(player(1).start)`
- **`player:count(what, area?)`** → *integer*: How many the player has: goods in stock, finished buildings, people, or points of land with "land", "trees" and "rocks" on it.  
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
- **`player:create(whom, how many?, where?, { level = … }?)`** → *Units*: New people, ships or machines. Answers a list that takes orders. In The Settlers II nobody commands people: the list is empty, and they wait in a storehouse.  
  `player(1):create("swordsman", 10, player(1).start, { level = 2 })`
- **`player:build(what, where, { site = true }?)`** → *Building*: A finished building, or a building site, as near as there is room. Answers it.  
  `player(1):build("tower", player(1).start)`
- **`player:forbid(what)`**: The player may not build or have it from now on. What is there stays.  
  `players:forbid("soldiers")`
- **`player:allow(what)`**: Takes a `forbid` back.  
  `players:allow("bowman")`
- **`player:peace(with whom, on?)`**: A treaty between players, where there are treaties (Settlers II and III).  
  `player(1):peace(player(2))`
- **`player:reveal(area?, seconds?)`**: Shows the player a part of the map, or all of it.  
  `player(1):reveal(area(player(2).start, 10), 60)`
- **`player:say(text, where?)`**: A message for the player. With a place one can jump there.  
  `player(1):say("Hello!")`
- **`player:look(where)`**: Moves the player's view.  
  `player(1):look(player(1).start)`
- **`player:point(where)`**: Shows the player a place with a sign, on the land and on the small map, for a few seconds.  
  `player(1):point(player(1).start)`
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
- **`place.player`**: Whose land it is; nil if it is nobody's.  
  `print(place(100, 120).player == player(1))`
- **`place.ground`**: "water", "mountain" (where mines can be) or "land".  
  `print(player(1).start.ground)`
- **`place:reaches(where)`** → *boolean*: Whether somebody could walk from here to there.  
  `print(player(1).start:reaches(player(2).start))`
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
- **`area:count(what, whose?)`** → *integer*: How many there are in it, of everybody or of some players. "trees" and "rocks" also count on land of nobody.  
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
- **`building.working`**: False after `stop`, or if its player has stopped it.  
  `print(player(1):buildings()[1].working)`
- **`building:stop()`**: It stands still until `go_on`, or until its player starts it again. Houses of soldiers and stores do not care.  
  `player(1):buildings("mines"):stop()`
- **`building:go_on()`**: It works again.  
  `player(1):buildings("mines"):go_on()`
- **`building:is(what)`** → *boolean*: Whether it is one of these.  
  `print(player(1):buildings()[1]:is("towers"))`
- **`building:man(whom, how many?, { level = … }?)`** → *integer*: New soldiers inside. Answers how many there was room for.  
  `player(1):buildings("towers")[1]:man("swordsman", 1)`
- **`building:give_to(player)`**: The tower belongs to somebody else, and the land it holds. What others have on that land burns, as after a fight.  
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
- **`unit.level`**: Of soldiers: 1 to 3, in The Settlers II to 5.  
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
- **`unit:heal(percent?)`**: It gets so many percent of its health back, or all of it.  
  `player(1):units("soldiers"):heal(20)`
- **`unit:hurt(percent)`**: It loses so many percent of its health, and dies without any.  
  `player(1):units("soldiers"):hurt(20)`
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

What `on`, `once`, `every`, `after`, `start` and `rule` answer with.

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

## Rules

`rule{ name = …, on = …, when = { … }, does = { … }, pause = …, times = … }` is "when … then …" without functions. Only `does` must be there.

What can stand in `when`:

- `{ "soldiers", player(1), "<", 10 }`: how many of something somebody has, compared with a number. An area may stand behind who it is: `{ "soldiers", player(1), area("hill"), ">=", 5 }`. The signs are `<` `>` `<=` `>=` `==` `~=`; without one it is enough that there is something.
- `{ "alive", player(2) }`, `{ "level", captain, ">", 1 }`, `{ "allowed", player(1), "castle" }`: everything else that somebody is or can be asked.
- `{ "time", ">", 20 }`: minutes of the match.
- `{ "chance", 30 }`: 30 percent. The dice are thrown when all the rest is true; if they say no, the rule rests as well.
- `{ "any", {…}, {…} }`: one of these; `{ "not", {…} }`: none of these; `{ "all", {…}, {…} }`: all of these.

What can stand in `does`: `{ "give", player(1), "board", 5 }` is `player(1):give("board", 5)`, and so on with everything that can be called. `{ "wait", 10 }` waits 10 seconds before the rest.

A rule with `on = "building_lost"`, or `on = { "building_lost", what = "towers" }`, does not look once a second but when that happens. There a text can stand for who it is: `{ "give", "player", "board", 5 }` gives it to the `player` of the event. Everywhere a function can stand, too; it gets the event.

## The head

What a mode says about itself stands in `mode{…}`: `name`, `about`, `author`, `games`, `areas`, `settings`, `seat`, `options`. For the script of a map it is `map{…}`: `name`, `about`, `author`, `areas`, `settings`, `seat`, `options`, `names`. One of the `settings` has `default`, `text`, `about`, `from`, `to`, `choices`.

## Goods, buildings, people

A tick says which games have it; a script can use every word in all of them. The first game has what The Settlers II has, but less of it. `iron-mine` and `Iron mine` are the same as `iron_mine`.

### Goods

| Word | | II | III | IV | Widelands |
|---|---|---|---|---|---|
| `log` | Logs | ✓ | ✓ | ✓ | ✓ |
| `board` | Boards | ✓ | ✓ | ✓ | ✓ |
| `stone` | Stones | ✓ | ✓ | ✓ | ✓ |
| `fish` | Fish | ✓ | ✓ | ✓ | ✓ |
| `grain` | Grain | ✓ | ✓ | ✓ | ✓ |
| `flour` | Flour | ✓ | ✓ | ✓ | ✓ |
| `water` | Water | ✓ | ✓ | ✓ | ✓ |
| `bread` | Bread | ✓ | ✓ | ✓ | ✓ |
| `meat` | Meat | ✓ | ✓ | ✓ | ✓ |
| `beer` | Beer | ✓ | ✓ |  | ✓ |
| `coal` | Coal | ✓ | ✓ | ✓ | ✓ |
| `iron_ore` | Iron ore | ✓ | ✓ | ✓ | ✓ |
| `gold_ore` | Gold ore | ✓ | ✓ | ✓ | ✓ |
| `sulfur` | Sulfur |  | ✓ | ✓ |  |
| `iron` | Iron | ✓ | ✓ | ✓ | ✓ |
| `gold` | Gold bars | ✓ | ✓ | ✓ | ✓ |
| `coins` | Coins | ✓ |  |  |  |
| `sword` | Swords | ✓ | ✓ | ✓ | ✓ |
| `shield` | Shields | ✓ |  |  | ✓ |
| `bow` | Bows | ✓ | ✓ | ✓ |  |
| `armour` | Armour |  |  | ✓ | ✓ |
| `ammo` | Ammunition |  |  | ✓ |  |
| `axe` | Axes | ✓ | ✓ | ✓ | ✓ |
| `saw` | Saws | ✓ | ✓ | ✓ | ✓ |
| `pickaxe` | Pickaxes | ✓ | ✓ | ✓ | ✓ |
| `shovel` | Shovels | ✓ | ✓ | ✓ | ✓ |
| `hammer` | Hammers | ✓ | ✓ | ✓ | ✓ |
| `scythe` | Scythes | ✓ | ✓ | ✓ | ✓ |
| `fishing_rod` | Fishing rods | ✓ | ✓ | ✓ | ✓ |
| `animal` | Animals for slaughter | ✓ | ✓ | ✓ |  |
| `gunpowder` | Gunpowder |  | ✓ | ✓ |  |
| `honey` | Honey |  | ✓ | ✓ | ✓ |
| `spear` | Spears |  | ✓ |  |  |
| `gems` | Gems |  | ✓ |  |  |
| `rice` | Rice |  | ✓ |  |  |
| `temple_drink` | Drink for the temple |  | ✓ | ✓ |  |
| `goods` | goods, several | ✓ | ✓ | ✓ | ✓ |
| `food` | food, several | ✓ | ✓ | ✓ | ✓ |
| `weapons` | weapons, several | ✓ | ✓ | ✓ | ✓ |
| `tools` | tools, several | ✓ | ✓ | ✓ | ✓ |

Only in The Settlers II: `s2:beer`, `s2:tongs`, `s2:hammer`, `s2:axe`, `s2:saw`, `s2:pick_axe`, `s2:shovel`, `s2:crucible`, `s2:rod_and_line`, `s2:scythe`, `s2:water`, `s2:cleaver`, `s2:rolling_pin`, `s2:bow`, `s2:boat`, `s2:sword`, `s2:iron`, `s2:flour`, `s2:fish`, `s2:bread`, `s2:shield_romans`, `s2:wood`, `s2:boards`, `s2:stones`, `s2:grain`, `s2:coins`, `s2:gold`, `s2:iron_ore`, `s2:coal`, `s2:meat`, `s2:ham`, `s2:grapes`, `s2:wine`, `s2:skins`, `s2:leather`, `s2:armor`.

Only in The Settlers III: `s3:axe`, `s3:bow`, `s3:blade`, `s3:bread`, `s3:coal`, `s3:crop`, `s3:fish`, `s3:fishingrod`, `s3:flour`, `s3:gold`, `s3:goldore`, `s3:hammer`, `s3:iron`, `s3:ironore`, `s3:meat`, `s3:pick`, `s3:pig`, `s3:plank`, `s3:saw`, `s3:scythe`, `s3:spear`, `s3:stone`, `s3:sword`, `s3:trunk`, `s3:water`, `s3:wine`, `s3:mead`, `s3:honey`, `s3:gems`, `s3:sulfur`, `s3:rice`, `s3:keg`, `s3:liquor`, `s3:gun_powder`, `s3:agave`, `s3:agave_spirit`, `s3:sunflower`, `s3:sunflower_oil`, `s3:battle_axe`, `s3:blowgun`, `s3:backpack_catapult`, `s3:medic_bag`.

Only in The Settlers IV: `s4:agave`, `s4:ammo`, `s4:armor`, `s4:axe`, `s4:battleaxe`, `s4:blowgun`, `s4:board`, `s4:bow`, `s4:bread`, `s4:coal`, `s4:fish`, `s4:flour`, `s4:goat`, `s4:goldbar`, `s4:goldore`, `s4:grain`, `s4:gunpowder`, `s4:hammer`, `s4:honey`, `s4:ironbar`, `s4:ironore`, `s4:log`, `s4:mead`, `s4:meat`, `s4:pickaxe`, `s4:pig`, `s4:rod`, `s4:saw`, `s4:scythe`, `s4:sheep`, `s4:shovel`, `s4:stone`, `s4:sulfur`, `s4:sword`, `s4:tequila`, `s4:water`, `s4:wine`, `s4:backpackcatapult`, `s4:goose`, `s4:explosivearrow`, `s4:sunfloweroil`, `s4:sunflower`.

Only in Widelands: `wl:amazons_bread`, `wl:armor`, `wl:armor_chain`, `wl:armor_gilded`, `wl:armor_helmet`, `wl:armor_wooden`, `wl:atlanteans_bread`, `wl:ax`, `wl:ax_battle`, `wl:ax_broad`, `wl:ax_bronze`, `wl:ax_sharp`, `wl:ax_warriors`, `wl:balsa`, `wl:barbarians_bread`, `wl:barley`, `wl:basket`, `wl:beer`, `wl:beer_strong`, `wl:blackroot`, `wl:blackroot_flour`, `wl:blackwood`, `wl:boots_hero`, `wl:boots_sturdy`, `wl:boots_swift`, `wl:bread_frisians`, `wl:bread_paddle`, `wl:brick`, `wl:buckets`, `wl:cassavaroot`, `wl:chisel`, `wl:chocolate`, `wl:clay`, `wl:cloth`, `wl:coal`, `wl:cocoa_beans`, `wl:corn`, `wl:cornmeal`, `wl:diamond`, `wl:empire_bread`, `wl:felling_ax`, `wl:fire_tongs`, `wl:firestones`, `wl:fish`, `wl:fishing_net`, `wl:fishing_rod`, `wl:flour`, `wl:fruit`, `wl:fur`, `wl:fur_garment`, `wl:fur_garment_golden`, `wl:fur_garment_old`, `wl:fur_garment_studded`, `wl:gold`, `wl:gold_dust`, `wl:gold_ore`, `wl:gold_thread`, `wl:granite`, `wl:grape`, `wl:grout`, `wl:hammer`, `wl:helmet`, `wl:helmet_golden`, `wl:helmet_mask`, `wl:helmet_warhelm`, `wl:helmet_wooden`, `wl:honey`, `wl:honey_bread`, `wl:hook_pole`, `wl:hunting_bow`, `wl:hunting_spear`, `wl:iron`, `wl:iron_ore`, `wl:ironwood`, `wl:kitchen_tools`, `wl:liana`, `wl:log`, `wl:machete`, `wl:marble`, `wl:marble_column`, `wl:mead`, `wl:meal`, `wl:meat`, `wl:milking_tongs`, `wl:needles`, `wl:pick`, `wl:planks`, `wl:protector_padded`, `wl:quartz`, `wl:ration`, `wl:reed`, `wl:rope`, `wl:rubber`, `wl:saw`, `wl:scrap_iron`, `wl:scrap_metal_mixed`, `wl:scythe`, `wl:shield_advanced`, `wl:shield_steel`, `wl:shovel`, `wl:smoked_fish`, `wl:smoked_meat`, `wl:snack`, `wl:spear`, `wl:spear_advanced`, `wl:spear_hardened`, `wl:spear_heavy`, `wl:spear_stone_tipped`, `wl:spear_war`, `wl:spear_wooden`, `wl:spider_silk`, `wl:spidercloth`, `wl:stone_bowl`, `wl:sword_broad`, `wl:sword_double`, `wl:sword_long`, `wl:sword_short`, `wl:tabard`, `wl:tabard_golden`, `wl:trident_double`, `wl:trident_heavy_double`, `wl:trident_light`, `wl:trident_long`, `wl:trident_steel`, `wl:tunic`, `wl:vest_padded`, `wl:warriors_coat`, `wl:water`, `wl:wheat`, `wl:wine`, `wl:wool`.

### Buildings

| Word | | II | III | IV | Widelands |
|---|---|---|---|---|---|
| `woodcutter` | Woodcutter | ✓ | ✓ | ✓ | ✓ |
| `forester` | Forester | ✓ | ✓ | ✓ | ✓ |
| `sawmill` | Sawmill | ✓ | ✓ | ✓ | ✓ |
| `stonecutter` | Stonecutter | ✓ | ✓ | ✓ | ✓ |
| `well` | Well | ✓ | ✓ | ✓ | ✓ |
| `fisher` | Fisherman | ✓ | ✓ | ✓ | ✓ |
| `hunter` | Hunter | ✓ |  | ✓ | ✓ |
| `farm` | Grain farm | ✓ | ✓ | ✓ | ✓ |
| `mill` | Mill | ✓ | ✓ | ✓ | ✓ |
| `bakery` | Bakery | ✓ | ✓ | ✓ | ✓ |
| `ranch` | Animal farm | ✓ | ✓ | ✓ | ✓ |
| `slaughterhouse` | Slaughterhouse | ✓ | ✓ | ✓ |  |
| `drink` | Drink for the temple, several |  | ✓ | ✓ |  |
| `brewery` | Brewery | ✓ | ✓ |  | ✓ |
| `coal_mine` | Coal mine | ✓ | ✓ | ✓ | ✓ |
| `iron_mine` | Iron mine | ✓ | ✓ | ✓ | ✓ |
| `gold_mine` | Gold mine | ✓ | ✓ | ✓ | ✓ |
| `stone_mine` | Stone mine | ✓ | ✓ | ✓ | ✓ |
| `sulfur_mine` | Sulfur mine |  | ✓ | ✓ |  |
| `charcoal_maker` | Charcoal maker | ✓ | ✓ | ✓ | ✓ |
| `iron_smelter` | Iron smelter | ✓ | ✓ | ✓ | ✓ |
| `gold_smelter` | Gold smelter | ✓ | ✓ | ✓ | ✓ |
| `mint` | Mint | ✓ |  |  |  |
| `toolsmith` | Toolsmith | ✓ | ✓ | ✓ | ✓ |
| `weaponsmith` | Weaponsmith | ✓ | ✓ | ✓ | ✓ |
| `barracks` | Barracks |  | ✓ | ✓ | ✓ |
| `siege_workshop` | Vehicle hall |  | ✓ | ✓ |  |
| `ammo_maker` | Ammunition maker |  |  | ✓ |  |
| `catapult` | Catapult | ✓ |  |  |  |
| `healer` | Healer |  | ✓ | ✓ |  |
| `home_small` | Small residence |  | ✓ | ✓ |  |
| `home` | Medium residence |  | ✓ | ✓ |  |
| `home_big` | Large residence |  | ✓ | ✓ |  |
| `temple_small` | Small temple |  | ✓ | ✓ |  |
| `temple_big` | Large temple |  | ✓ | ✓ |  |
| `storehouse` | Storehouse | ✓ | ✓ | ✓ | ✓ |
| `market` | Market place |  | ✓ | ✓ | ✓ |
| `donkey_farm` | Donkey breeder | ✓ | ✓ | ✓ | ✓ |
| `harbour` | Harbour | ✓ | ✓ | ✓ | ✓ |
| `shipyard` | Shipyard | ✓ | ✓ | ✓ | ✓ |
| `lookout` | Lookout tower | ✓ | ✓ | ✓ | ✓ |
| `tower` | Small tower | ✓ | ✓ | ✓ | ✓ |
| `tower_big` | Large tower |  | ✓ | ✓ |  |
| `castle` | Castle | ✓ | ✓ | ✓ | ✓ |
| `hut` | Military hut | ✓ |  |  | ✓ |
| `guardhouse` | Guardhouse | ✓ |  |  | ✓ |
| `watchtower` | Watchtower | ✓ |  |  | ✓ |
| `fortress` | Fortress | ✓ |  |  | ✓ |
| `statue` | Ornament |  |  | ✓ |  |
| `vineyard` | Vineyard | ✓ |  |  | ✓ |
| `winery` | Winery | ✓ |  |  | ✓ |
| `buildings` | buildings, several | ✓ | ✓ | ✓ | ✓ |
| `towers` | towers, several | ✓ | ✓ | ✓ | ✓ |
| `headquarters` | headquarters, several | ✓ |  |  | ✓ |
| `mines` | mines, several | ✓ | ✓ | ✓ | ✓ |

Only in The Settlers II: `s2:headquarters`, `s2:barracks`, `s2:guardhouse`, `s2:skinner`, `s2:watchtower`, `s2:vineyard`, `s2:winery`, `s2:temple`, `s2:tannery`, `s2:fortress`, `s2:granite_mine`, `s2:coal_mine`, `s2:iron_mine`, `s2:gold_mine`, `s2:lookout_tower`, `s2:leather_works`, `s2:catapult`, `s2:woodcutter`, `s2:fishery`, `s2:quarry`, `s2:forester`, `s2:slaughterhouse`, `s2:hunter`, `s2:brewery`, `s2:armory`, `s2:metalworks`, `s2:iron_smelter`, `s2:charburner`, `s2:pig_farm`, `s2:storehouse`, `s2:mill`, `s2:bakery`, `s2:sawmill`, `s2:mint`, `s2:well`, `s2:shipyard`, `s2:farm`, `s2:donkey_breeder`, `s2:harbor_building`.

Only in The Settlers III: `s3:stonecutter`, `s3:forester`, `s3:lumberjack`, `s3:sawmill`, `s3:coalmine`, `s3:ironmine`, `s3:goldmine`, `s3:goldmelt`, `s3:ironmelt`, `s3:toolsmith`, `s3:weaponsmith`, `s3:farm`, `s3:pig_farm`, `s3:mill`, `s3:waterworks`, `s3:slaughterhouse`, `s3:baker`, `s3:fisher`, `s3:winegrower`, `s3:charcoal_burner`, `s3:donkey_farm`, `s3:small_livinghouse`, `s3:medium_livinghouse`, `s3:big_livinghouse`, `s3:lookout_tower`, `s3:tower`, `s3:big_tower`, `s3:castle`, `s3:hospital`, `s3:barrack`, `s3:dockyard`, `s3:harbor`, `s3:stock`, `s3:temple`, `s3:big_temple`, `s3:market_place`, `s3:sulfurmine`, `s3:gemsmine`, `s3:brewery`, `s3:rice_farm`, `s3:beekeeping`, `s3:distillery`, `s3:laboratory`, `s3:mead_brewery`, `s3:machine_hall`, `s3:powder_maker`, `s3:agave_farm`, `s3:agave_distillery`, `s3:sunflower_farm`, `s3:oil_press`, `s3:stonemine`.

Only in The Settlers IV: `s4:woodcutterhut`, `s4:foresterhut`, `s4:sawmill`, `s4:stonecutterhut`, `s4:waterworkhut`, `s4:fisherhut`, `s4:hunterhut`, `s4:slaughterhouse`, `s4:mill`, `s4:bakery`, `s4:grainfarm`, `s4:animalranch`, `s4:donkeyranch`, `s4:stonemine`, `s4:ironmine`, `s4:goldmine`, `s4:coalmine`, `s4:sulfurmine`, `s4:smeltgold`, `s4:smeltiron`, `s4:toolsmith`, `s4:weaponsmith`, `s4:vehiclehall`, `s4:barracks`, `s4:charcoalmaker`, `s4:trainingcenter`, `s4:healerhut`, `s4:ammomakerhut`, `s4:gunpowdermakerhut`, `s4:landscapemakerhut`, `s4:shipyard`, `s4:port`, `s4:marketplace`, `s4:storagearea`, `s4:vinyard`, `s4:agavefarmerhut`, `s4:tequilamakerhut`, `s4:beekeeperhut`, `s4:meadmakerhut`, `s4:residencesmall`, `s4:residencemedium`, `s4:residencebig`, `s4:smalltemple`, `s4:bigtemple`, `s4:lookouttower`, `s4:guardtowersmall`, `s4:guardtowerbig`, `s4:castle`, `s4:mushroomfarm`, `s4:darktemple`, `s4:fortress`, `s4:porta`, `s4:portb`, `s4:portc`, `s4:portd`, `s4:porte`, `s4:portf`, `s4:shipyarda`, `s4:shipyardb`, `s4:shipyardc`, `s4:shipyardd`, `s4:shipyarde`, `s4:shipyardf`, `s4:eyecatcher01`, `s4:eyecatcher02`, `s4:eyecatcher03`, `s4:eyecatcher04`, `s4:eyecatcher05`, `s4:eyecatcher06`, `s4:eyecatcher07`, `s4:eyecatcher08`, `s4:eyecatcher09`, `s4:eyecatcher10`, `s4:eyecatcher11`, `s4:eyecatcher12`, `s4:shipyardg`, `s4:shipyardh`, `s4:portg`, `s4:porth`, `s4:manacopterhall`, `s4:sunfloweroilmakerhut`, `s4:sunflowerfarmerhut`.

Only in Widelands: `wl:amazons_cassava_plantation`, `wl:amazons_cassava_root_cooker`, `wl:amazons_charcoal_kiln`, `wl:amazons_chocolate_brewery`, `wl:amazons_cocoa_farm`, `wl:amazons_dressmakery`, `wl:amazons_ferry_yard`, `wl:amazons_food_preserver`, `wl:amazons_fortification`, `wl:amazons_fortress`, `wl:amazons_furnace`, `wl:amazons_gardening_center`, `wl:amazons_gold_digger_dwelling`, `wl:amazons_headquarters`, `wl:amazons_hunter_gatherers_hut`, `wl:amazons_initiation_site`, `wl:amazons_jungle_preservers_hut`, `wl:amazons_liana_cutters_hut`, `wl:amazons_market`, `wl:amazons_observation_tower`, `wl:amazons_patrol_post`, `wl:amazons_port`, `wl:amazons_rare_tree_cutters_hut`, `wl:amazons_rare_tree_plantation`, `wl:amazons_rope_weaver_booth`, `wl:amazons_scouts_hut`, `wl:amazons_shipyard`, `wl:amazons_stone_workshop`, `wl:amazons_stonecutters_hut`, `wl:amazons_stonemine`, `wl:amazons_tapir_farm`, `wl:amazons_tower`, `wl:amazons_training_glade`, `wl:amazons_treetop_sentry`, `wl:amazons_warehouse`, `wl:amazons_warriors_dwelling`, `wl:amazons_warriors_gathering`, `wl:amazons_water_gatherers_hut`, `wl:amazons_wilderness_keepers_tent`, `wl:amazons_woodcutters_hut`, `wl:atlanteans_armorsmithy`, `wl:atlanteans_bakery`, `wl:atlanteans_barracks`, `wl:atlanteans_blackroot_farm`, `wl:atlanteans_castle`, `wl:atlanteans_charcoal_kiln`, `wl:atlanteans_coalmine`, `wl:atlanteans_crystalmine`, `wl:atlanteans_dungeon`, `wl:atlanteans_farm`, `wl:atlanteans_ferry_yard`, `wl:atlanteans_fishbreeders_house`, `wl:atlanteans_fishers_house`, `wl:atlanteans_foresters_house`, `wl:atlanteans_gold_spinning_mill`, `wl:atlanteans_goldmine`, `wl:atlanteans_guardhall`, `wl:atlanteans_guardhouse`, `wl:atlanteans_headquarters`, `wl:atlanteans_horsefarm`, `wl:atlanteans_hunters_house`, `wl:atlanteans_ironmine`, `wl:atlanteans_labyrinth`, `wl:atlanteans_market`, `wl:atlanteans_mill`, `wl:atlanteans_port`, `wl:atlanteans_quarry`, `wl:atlanteans_sawmill`, `wl:atlanteans_scouts_house`, `wl:atlanteans_shipyard`, `wl:atlanteans_smelting_works`, `wl:atlanteans_smokery`, `wl:atlanteans_spiderfarm`, `wl:atlanteans_toolsmithy`, `wl:atlanteans_tower`, `wl:atlanteans_tower_high`, `wl:atlanteans_tower_small`, `wl:atlanteans_warehouse`, `wl:atlanteans_weaponsmithy`, `wl:atlanteans_weaving_mill`, `wl:atlanteans_well`, `wl:atlanteans_woodcutters_house`, `wl:barbarians_ax_workshop`, `wl:barbarians_bakery`, `wl:barbarians_barracks`, `wl:barbarians_barrier`, `wl:barbarians_battlearena`, `wl:barbarians_big_inn`, `wl:barbarians_brewery`, `wl:barbarians_cattlefarm`, `wl:barbarians_charcoal_kiln`, `wl:barbarians_citadel`, `wl:barbarians_coalmine`, `wl:barbarians_coalmine_deep`, `wl:barbarians_coalmine_deeper`, `wl:barbarians_farm`, `wl:barbarians_ferry_yard`, `wl:barbarians_fishers_hut`, `wl:barbarians_fortress`, `wl:barbarians_gamekeepers_hut`, `wl:barbarians_goldmine`, `wl:barbarians_goldmine_deep`, `wl:barbarians_goldmine_deeper`, `wl:barbarians_granitemine`, `wl:barbarians_headquarters`, `wl:barbarians_headquarters_interim`, `wl:barbarians_helmsmithy`, `wl:barbarians_hunters_hut`, `wl:barbarians_inn`, `wl:barbarians_ironmine`, `wl:barbarians_ironmine_deep`, `wl:barbarians_ironmine_deeper`, `wl:barbarians_lime_kiln`, `wl:barbarians_lumberjacks_hut`, `wl:barbarians_market`, `wl:barbarians_metal_workshop`, `wl:barbarians_micro_brewery`, `wl:barbarians_port`, `wl:barbarians_quarry`, `wl:barbarians_rangers_hut`, `wl:barbarians_reed_yard`, `wl:barbarians_scouts_hut`, `wl:barbarians_sentry`, `wl:barbarians_shipyard`, `wl:barbarians_smelting_works`, `wl:barbarians_tavern`, `wl:barbarians_tower`, `wl:barbarians_trainingcamp`, `wl:barbarians_warehouse`, `wl:barbarians_warmill`, `wl:barbarians_weaving_mill`, `wl:barbarians_well`, `wl:barbarians_wood_hardener`, `wl:empire_arena`, `wl:empire_armorsmithy`, `wl:empire_bakery`, `wl:empire_barracks`, `wl:empire_barrier`, `wl:empire_blockhouse`, `wl:empire_brewery`, `wl:empire_castle`, `wl:empire_charcoal_kiln`, `wl:empire_coalmine`, `wl:empire_coalmine_deep`, `wl:empire_colosseum`, `wl:empire_donkeyfarm`, `wl:empire_farm`, `wl:empire_ferry_yard`, `wl:empire_fishers_house`, `wl:empire_foresters_house`, `wl:empire_fortress`, `wl:empire_goldmine`, `wl:empire_goldmine_deep`, `wl:empire_headquarters`, `wl:empire_headquarters_shipwreck`, `wl:empire_hunters_house`, `wl:empire_inn`, `wl:empire_ironmine`, `wl:empire_ironmine_deep`, `wl:empire_lumberjacks_house`, `wl:empire_marblemine`, `wl:empire_marblemine_deep`, `wl:empire_market`, `wl:empire_mill`, `wl:empire_outpost`, `wl:empire_piggery`, `wl:empire_port`, `wl:empire_quarry`, `wl:empire_sawmill`, `wl:empire_scouts_house`, `wl:empire_sentry`, `wl:empire_sheepfarm`, `wl:empire_shipyard`, `wl:empire_smelting_works`, `wl:empire_stonemasons_house`, `wl:empire_tavern`, `wl:empire_toolsmithy`, `wl:empire_tower`, `wl:empire_trainingcamp`, `wl:empire_vineyard`, `wl:empire_warehouse`, `wl:empire_weaponsmithy`, `wl:empire_weaving_mill`, `wl:empire_well`, `wl:empire_winery`, `wl:frisians_aqua_farm`, `wl:frisians_armor_smithy_large`, `wl:frisians_armor_smithy_small`, `wl:frisians_bakery`, `wl:frisians_barracks`, `wl:frisians_beekeepers_house`, `wl:frisians_berry_farm`, `wl:frisians_blacksmithy`, `wl:frisians_brewery`, `wl:frisians_brick_kiln`, `wl:frisians_charcoal_burners_house`, `wl:frisians_charcoal_kiln`, `wl:frisians_clay_pit`, `wl:frisians_coalmine`, `wl:frisians_coalmine_deep`, `wl:frisians_collectors_house`, `wl:frisians_dikers_house`, `wl:frisians_drinking_hall`, `wl:frisians_farm`, `wl:frisians_ferry_yard`, `wl:frisians_fishers_house`, `wl:frisians_foresters_house`, `wl:frisians_fortress`, `wl:frisians_furnace`, `wl:frisians_goldmine`, `wl:frisians_goldmine_deep`, `wl:frisians_headquarters`, `wl:frisians_honey_bread_bakery`, `wl:frisians_hunters_house`, `wl:frisians_ironmine`, `wl:frisians_ironmine_deep`, `wl:frisians_market`, `wl:frisians_mead_brewery`, `wl:frisians_outpost`, `wl:frisians_port`, `wl:frisians_quarry`, `wl:frisians_recycling_center`, `wl:frisians_reed_farm`, `wl:frisians_reindeer_farm`, `wl:frisians_rockmine`, `wl:frisians_rockmine_deep`, `wl:frisians_scouts_house`, `wl:frisians_sentinel`, `wl:frisians_sewing_room`, `wl:frisians_shipyard`, `wl:frisians_smokery`, `wl:frisians_tailors_shop`, `wl:frisians_tavern`, `wl:frisians_tower`, `wl:frisians_training_arena`, `wl:frisians_training_camp`, `wl:frisians_warehouse`, `wl:frisians_weaving_mill`, `wl:frisians_well`, `wl:frisians_woodcutters_house`, `wl:frisians_wooden_tower`, `wl:frisians_wooden_tower_high`.

### People, ships, machines

| Word | | II | III | IV | Widelands |
|---|---|---|---|---|---|
| `carrier` | Carrier | ✓ | ✓ | ✓ | ✓ |
| `digger` | Digger | ✓ | ✓ | ✓ |  |
| `builder` | Builder | ✓ | ✓ | ✓ | ✓ |
| `swordsman` | Swordsman | ✓ | ✓ | ✓ | ✓ |
| `bowman` | Bowman |  | ✓ | ✓ |  |
| `special_soldier` | Special soldier |  | ✓ | ✓ |  |
| `squad_leader` | Squad leader |  |  | ✓ |  |
| `priest` | Priest |  | ✓ | ✓ |  |
| `pioneer` | Pioneer |  | ✓ | ✓ |  |
| `geologist` | Geologist | ✓ | ✓ | ✓ | ✓ |
| `thief` | Thief |  | ✓ | ✓ |  |
| `gardener` | Gardener |  |  | ✓ |  |
| `saboteur` | Saboteur |  |  | ✓ |  |
| `donkey` | Donkey | ✓ | ✓ | ✓ | ✓ |
| `warship` | Warship |  |  | ✓ |  |
| `ferry` | Ferry |  | ✓ | ✓ |  |
| `trade_ship` | Trading ship | ✓ | ✓ | ✓ | ✓ |
| `war_machine` | War machine |  | ✓ | ✓ |  |
| `cart` | Cart |  |  | ✓ |  |
| `units` | units, several | ✓ | ✓ | ✓ | ✓ |
| `soldiers` | soldiers, several | ✓ | ✓ | ✓ | ✓ |
| `workers` | workers, several | ✓ | ✓ | ✓ | ✓ |
| `ships` | ships, several | ✓ | ✓ | ✓ | ✓ |
| `vehicles` | vehicles, several |  | ✓ | ✓ |  |

Only in The Settlers II: `s2:helper`, `s2:woodcutter_worker`, `s2:fisher`, `s2:forester_worker`, `s2:carpenter`, `s2:stonemason`, `s2:hunter_worker`, `s2:farmer`, `s2:miller`, `s2:baker`, `s2:butcher`, `s2:miner`, `s2:brewer`, `s2:pig_breeder`, `s2:donkey_breeder_worker`, `s2:iron_founder`, `s2:minter`, `s2:metalworker`, `s2:armorer`, `s2:builder`, `s2:planner`, `s2:private`, `s2:private_first_class`, `s2:sergeant`, `s2:officer`, `s2:general`, `s2:geologist`, `s2:shipwright`, `s2:scout`, `s2:pack_donkey`, `s2:char_burner`, `s2:winegrower`, `s2:vintner`, `s2:temple_servant`, `s2:skinner_worker`, `s2:tanner`, `s2:leather_worker`, `s2:ship`.

Only in The Settlers III: `s3:bearer`, `s3:smith`, `s3:lumberjack_worker`, `s3:stonecutter_worker`, `s3:sawmiller`, `s3:forester_worker`, `s3:melter`, `s3:miner`, `s3:fisherman`, `s3:farmer`, `s3:miller`, `s3:baker_worker`, `s3:pig_farmer`, `s3:donkey_farmer`, `s3:slaughterer`, `s3:charcoal_burner_worker`, `s3:waterworker`, `s3:winegrower_worker`, `s3:healer`, `s3:dockworker`, `s3:bricklayer`, `s3:digger`, `s3:thief`, `s3:pioneer`, `s3:geologist`, `s3:mage`, `s3:swordsman`, `s3:pikeman`, `s3:bowman`, `s3:donkey`, `s3:whiteflagged_donkey`, `s3:ferry`, `s3:cargo_ship`, `s3:brewer`, `s3:rice_farmer`, `s3:beekeeper`, `s3:distiller`, `s3:alchemist`, `s3:mead_brewer`, `s3:powder_maker_worker`, `s3:machine_builder`, `s3:catapult`, `s3:ballista`, `s3:cannon`, `s3:gong`, `s3:agave_farmer`, `s3:agave_distiller`, `s3:sunflower_farmer`, `s3:oil_presser`, `s3:axe_warrior`, `s3:blowgunner`, `s3:backpack_catapultist`, `s3:medic`, `s3:thors_hammer`, `s3:powder_thrower`, `s3:arrow_thrower`, `s3:stone_thrower`.

Only in The Settlers IV: `s4:charcoalmaker`, `s4:carrier`, `s4:digger`, `s4:builder`, `s4:woodcutter`, `s4:stonecutter`, `s4:forester`, `s4:farmergrain`, `s4:farmeranimals`, `s4:fisher`, `s4:waterworker`, `s4:hunter`, `s4:sawmillworker`, `s4:smelter`, `s4:mineworker`, `s4:smith`, `s4:miller`, `s4:baker`, `s4:butcher`, `s4:shipyardworker`, `s4:healer`, `s4:ammomaker`, `s4:vehiclemaker`, `s4:vintner`, `s4:beekeeper`, `s4:meadmaker`, `s4:agavefarmer`, `s4:tequilamaker`, `s4:swordsman`, `s4:bowman`, `s4:medic`, `s4:axewarrior`, `s4:blowgunwarrior`, `s4:squadleader`, `s4:priest`, `s4:saboteur`, `s4:pioneer`, `s4:thief`, `s4:geologist`, `s4:gardener`, `s4:landscaper`, `s4:darkgardener`, `s4:mushroomfarmer`, `s4:shaman`, `s4:slaved_settler`, `s4:temple_servant`, `s4:donkey`, `s4:backpackcatapultist`, `s4:sunflowerfarmer`, `s4:sunfloweroilmaker`, `s4:manacoptermaster`, `s4:warship`, `s4:ferry`, `s4:transportship`, `s4:warmachine`, `s4:cart`.

Only in Widelands: `wl:amazons_builder`, `wl:amazons_carrier`, `wl:amazons_cassava_farmer`, `wl:amazons_charcoal_burner`, `wl:amazons_cocoa_farmer`, `wl:amazons_cook`, `wl:amazons_dressmaker`, `wl:amazons_ferry`, `wl:amazons_geologist`, `wl:amazons_gold_digger`, `wl:amazons_gold_smelter`, `wl:amazons_hunter_gatherer`, `wl:amazons_jungle_master`, `wl:amazons_jungle_preserver`, `wl:amazons_liana_cutter`, `wl:amazons_scout`, `wl:amazons_shipwright`, `wl:amazons_soldier`, `wl:amazons_stone_carver`, `wl:amazons_stonecutter`, `wl:amazons_tapir`, `wl:amazons_tapir_breeder`, `wl:amazons_trainer`, `wl:amazons_wilderness_keeper`, `wl:amazons_woodcutter`, `wl:amazons_woodcutter_master`, `wl:atlanteans_armorsmith`, `wl:atlanteans_baker`, `wl:atlanteans_blackroot_farmer`, `wl:atlanteans_builder`, `wl:atlanteans_carrier`, `wl:atlanteans_charcoal_burner`, `wl:atlanteans_farmer`, `wl:atlanteans_ferry`, `wl:atlanteans_fishbreeder`, `wl:atlanteans_fisher`, `wl:atlanteans_forester`, `wl:atlanteans_geologist`, `wl:atlanteans_horse`, `wl:atlanteans_horsebreeder`, `wl:atlanteans_hunter`, `wl:atlanteans_miller`, `wl:atlanteans_miner`, `wl:atlanteans_recruit`, `wl:atlanteans_sawyer`, `wl:atlanteans_scout`, `wl:atlanteans_shipwright`, `wl:atlanteans_smelter`, `wl:atlanteans_smoker`, `wl:atlanteans_soldier`, `wl:atlanteans_spiderbreeder`, `wl:atlanteans_stonecutter`, `wl:atlanteans_toolsmith`, `wl:atlanteans_trainer`, `wl:atlanteans_weaponsmith`, `wl:atlanteans_weaver`, `wl:atlanteans_woodcutter`, `wl:barbarians_baker`, `wl:barbarians_blacksmith`, `wl:barbarians_blacksmith_master`, `wl:barbarians_brewer`, `wl:barbarians_brewer_master`, `wl:barbarians_builder`, `wl:barbarians_carrier`, `wl:barbarians_cattlebreeder`, `wl:barbarians_charcoal_burner`, `wl:barbarians_farmer`, `wl:barbarians_ferry`, `wl:barbarians_fisher`, `wl:barbarians_gamekeeper`, `wl:barbarians_gardener`, `wl:barbarians_geologist`, `wl:barbarians_helmsmith`, `wl:barbarians_hunter`, `wl:barbarians_innkeeper`, `wl:barbarians_lime_burner`, `wl:barbarians_lumberjack`, `wl:barbarians_miner`, `wl:barbarians_miner_chief`, `wl:barbarians_miner_master`, `wl:barbarians_ox`, `wl:barbarians_ranger`, `wl:barbarians_recruit`, `wl:barbarians_scout`, `wl:barbarians_shipwright`, `wl:barbarians_smelter`, `wl:barbarians_soldier`, `wl:barbarians_stonemason`, `wl:barbarians_trainer`, `wl:barbarians_weaver`, `wl:empire_armorsmith`, `wl:empire_baker`, `wl:empire_brewer`, `wl:empire_builder`, `wl:empire_carpenter`, `wl:empire_carrier`, `wl:empire_charcoal_burner`, `wl:empire_donkey`, `wl:empire_donkeybreeder`, `wl:empire_farmer`, `wl:empire_ferry`, `wl:empire_fisher`, `wl:empire_forester`, `wl:empire_geologist`, `wl:empire_hunter`, `wl:empire_innkeeper`, `wl:empire_lumberjack`, `wl:empire_miller`, `wl:empire_miner`, `wl:empire_miner_master`, `wl:empire_pigbreeder`, `wl:empire_recruit`, `wl:empire_scout`, `wl:empire_shepherd`, `wl:empire_shipwright`, `wl:empire_smelter`, `wl:empire_soldier`, `wl:empire_stonemason`, `wl:empire_toolsmith`, `wl:empire_trainer`, `wl:empire_vinefarmer`, `wl:empire_vintner`, `wl:empire_weaponsmith`, `wl:empire_weaver`, `wl:frisians_baker`, `wl:frisians_baker_master`, `wl:frisians_beekeeper`, `wl:frisians_berry_farmer`, `wl:frisians_blacksmith`, `wl:frisians_blacksmith_master`, `wl:frisians_brewer`, `wl:frisians_brewer_master`, `wl:frisians_brickmaker`, `wl:frisians_builder`, `wl:frisians_carrier`, `wl:frisians_charcoal_burner`, `wl:frisians_claydigger`, `wl:frisians_diker`, `wl:frisians_farmer`, `wl:frisians_ferry`, `wl:frisians_fisher`, `wl:frisians_forester`, `wl:frisians_fruit_collector`, `wl:frisians_geologist`, `wl:frisians_hunter`, `wl:frisians_landlady`, `wl:frisians_miner`, `wl:frisians_miner_master`, `wl:frisians_reed_farmer`, `wl:frisians_reindeer`, `wl:frisians_reindeer_breeder`, `wl:frisians_scout`, `wl:frisians_seamstress`, `wl:frisians_seamstress_master`, `wl:frisians_shipwright`, `wl:frisians_smelter`, `wl:frisians_smoker`, `wl:frisians_soldier`, `wl:frisians_stonemason`, `wl:frisians_trainer`, `wl:frisians_woodcutter`, `wl:ship`.

### Spells

| Word | | II | III | IV | Widelands |
|---|---|---|---|---|---|
| `spells` | spells, several |  | ✓ | ✓ |  |

Only in The Settlers III: `s3:spell_roman_eye`, `s3:spell_irrigate`, `s3:spell_green_thumb`, `s3:spell_defeatism`, `s3:spell_desertification`, `s3:spell_drain_moor`, `s3:spell_convert_food`, `s3:spell_burn_forest`, `s3:spell_melt_snow`, `s3:spell_summon_stone`, `s3:spell_summon_fish`, `s3:spell_amazon_eye`, `s3:spell_summon_forest`, `s3:spell_freeze_foes`, `s3:spell_send_goods`, `s3:spell_gifts`, `s3:spell_gilding`, `s3:spell_curse_mountain`, `s3:spell_defect`, `s3:spell_increase_morale`, `s3:spell_send_foes`, `s3:spell_curse_bowman`, `s3:spell_melt_stone`, `s3:spell_shield`, `s3:spell_motivate_swordsman`, `s3:spell_call_help`, `s3:spell_remove_gold`, `s3:spell_call_goods`, `s3:spell_destroy_arrows`, `s3:spell_bloodlust`, `s3:spell_fear`, `s3:spell_wrath_of_thor`, `s3:spell_punish_bowmen`, `s3:spell_raise_rank`, `s3:spell_restock_mines`, `s3:spell_fortify_doors`, `s3:spell_invisibility`, `s3:spell_pacify`, `s3:spell_lightning`, `s3:spell_more_resources`.

Only in The Settlers IV: `s4:spell_gift`, `s4:spell_exchange`, `s4:spell_food`, `s4:spell_land`, `s4:spell_defence`, `s4:spell_attack`, `s4:spell_soldiers`, `s4:spell_special`.

`land` counts points of land, `trees` and `rocks` what grows and lies there, whoever owns that. `has` also knows `ships`, `magic`, `roads`, `vehicles`, `free_soldiers`, `levels`, `treaties`, `fog`.
