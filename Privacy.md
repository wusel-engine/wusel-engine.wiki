# Privacy

Wusel Engine needs no account and collects nothing about you. Three
things use the internet; each can be switched off — on the screen shown at
the first start, and later under **Options → Engine settings… → General**.

## Automatic updates (on by default)

At start, the game asks GitHub for the newest release
(`api.github.com/repos/wusel-engine/wusel-engine/releases`). If there is
one, it downloads the package for your system from GitHub, checks it
against the release's checksums and installs it at the next start (or
right away if you choose *Restart now*) — never in the middle of a game.
GitHub sees an ordinary download (your IP address, as with any website).

## What's new (on by default)

After an update the main menu shows what changed. The texts come with the
update check above; nothing extra is sent.

## Crash reports (on by default)

If the game crashes, it sends one short report so the bug can be fixed. It
contains:

- the version of Wusel Engine, your operating system and processor type,
- the name of your graphics card and driver,
- the settings preset and the options you changed,
- the error message and where in the engine's code it happened.

It never contains your name, user or computer name, your folders, IP
addresses, game files or anything else about you; file paths are cut down
to the engine's own part before the report leaves.

The reports go to a public message channel on ntfy.sh, from where the
project collects them into [issues labelled
`crash`](https://github.com/wusel-engine/wusel-engine/issues?q=label%3Acrash) —
so anybody can read them, which is why they hold nothing personal. The
Warpzone build sends them to Warpzone instead (see [Warpzone](Warpzone)).

## Network games

Network games connect your computer directly to the other players'
(see [Network games](Multiplayer)); they see your IP address, as in any
direct connection. Your player name is your system's user name (start the game with
`WUSEL_NAME=…` for another one).
