# Troubleshooting

**A game is not found** — choose its folder on the page *Game files*, see
[Game files](Game-files).

**Texts or buttons are missing or show odd names in The Settlers IV** —
`S4_Main.exe` is missing from the game folder: copy it too.

**The window stays black / the game does not start** — Wusel Engine needs
Vulkan, Metal or DirectX 12 graphics. Update your graphics driver. On
Linux, `WGPU_BACKEND=gl wusel-engine` tries OpenGL instead.

**No sound** — check the volumes under *Options*; on Linux the engine uses
ALSA (PipeWire and PulseAudio provide it).

**Network game not in the list** — the host and you must be on the same
network and allow UDP ports 47624–47632 in the firewall; or join by address
(see [Network games](Multiplayer)).

**A weak or virtual computer** — *Options → Advanced → For testing → Interface
without the world* draws only the panels, lists and the small map of a match, not the land
and what is on it. The match itself runs as always, also over the network, so
you can follow it, give orders in the panels and let it run beside other things.
Click the small map to choose a place, and switch the setting off again to look
at it. To start that way at once, for example because the program is too slow
to reach the settings:

    wusel-engine --no-world

It works in every game of the engine.

**Start options** — from a terminal, or in a shortcut behind the name of the
program:

| Option | What it does |
|---|---|
| `--fullscreen`, `--windowed` | the whole screen, or a window |
| `--size 1600x900` | how large the window is |
| `--load FILE` | goes on with a savegame |
| `--replay FILE` | shows a replay |
| `--no-world` | the interface without the world, see above |
| `--debug` | cheats are allowed in your matches and the debug view is on from the beginning; nobody asks before the first cheat |

`--debug` changes nothing in a network game whose host does not allow cheats.
Where the host allows them, everybody sees **[DEBUG]** before your name.

**It stutters, or two computers show different things** — *Options → Advanced
→ For testing → Debug view* puts a page over the match: ticks and pictures per
second and how long they take, the memory, how many settlers there are, the state of the
random numbers, and every 500 ticks a checksum of the whole match, which must
be the same on all computers of a network game. Below stands everything the
rules know about the place under the pointer: ground, height, owner, and the
building there with its state. Ctrl+F3 hides the page and brings it back. A
screenshot of it helps with a [report](Reporting-bugs). Where cheats are allowed,
which is always so when you play alone, Ctrl+F3 works without the setting too. In
a network game without cheats the page tells only of places in your own land.

The first line of the page leads to the other players: click or tap its right
half for the next one and its left half for the one before, or press Shift+F3
and Ctrl+Shift+F3. You then see their whole land without fog, their windows and
numbers, their building sites, and what a computer player is planning. You give
no orders meanwhile; Escape brings you back to where you were. This works when
you play alone, in replays and while you watch a match. In a network game it
works only if its rules allow cheats, and never in a ranked match. A match in
which somebody has looked at others counts for no achievement and no ranking.
In a recording, most computer players do not think any more, so the page can
show the plans only of those of Settlers IV.

**Something else** — [report it](Reporting-bugs); the log helps: start the
game from a terminal (`wusel-engine` on Linux/macOS, `wusel-engine.exe` in
a command prompt on Windows) and copy what it prints.
