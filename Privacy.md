# Privacy

Wusel Engine needs no account and collects nothing about you. Three
things use the internet by themselves; each can be switched off, on the page of
the first start and later under **Options → General**, some of them
among its *Expert options*.

## Automatic updates (on by default)

At start, the game asks GitHub for the newest release
(`api.github.com/repos/wusel-engine/wusel-engine/releases`). If there is
one for your system, it downloads the package from GitHub, checks it
against the release's checksums and installs it at the next start (or
right away if you choose *Restart now*), never in the middle of a game.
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

## Only if you ask for it

The page *Games and add-ons* downloads the data of Widelands and its map packs, and the maps of
Return to the Roots, from the projects' own pages, and a
match or a replay that needs [another release](Multiplayer#different-releases) fetches
that one from GitHub, each when you press the button for it. *My downloads* opens the archives
and maps in your downloads folder to see what they are; nothing of it leaves your computer.

## Reports you write yourself

A report sends only what you see and choose on its page (see
[Reporting a bug](Reporting-bugs)): your words, and, if you leave them ticked, a
picture of the screen, the match, the log and details of your device. Names, folders
and addresses are taken out of the match and the log before anything is sent. It goes to
Warpzone's server (`warpzone.gg`), and only the makers of Wusel Engine read it. What
goes along is deleted after 30 days, the text after 180. Nothing is sent unless you
press **Send**.

## Network games

Network games connect your computer directly to the other players'
(see [Network games](Multiplayer)); they see your IP address, as in any
direct connection. Your player name is your system's user name (start the game with
`WUSEL_NAME=…` for another one).
