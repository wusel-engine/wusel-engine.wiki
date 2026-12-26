# Installing

Download the file for your system from the
[latest release](https://github.com/wusel-engine/wusel-engine/releases/latest).
Wusel Engine updates itself afterwards (you can turn that off, see
[Privacy](Privacy)).

## Windows

1. Download one of the two and start it:
   - **`Wusel-Engine-Setup.exe`** (about 140 MB): everything is in it, it works
     without the internet, too.
   - **`Wusel-Engine-Online-Setup.exe`** (0.6 MB): fetches the newest one, checks
     it and starts it. This small file is the same in every release.
2. A small window shows the games it has found (Ubisoft Connect, GOG, the usual
   folders) and two ways:
   - **Install**: for you, on this computer, with an entry in the start menu.
     No administrator is needed.
   - **Everything in one folder** (portable): your own copy, with the program,
     your settings, accounts and savegames together in a folder of your
     choice, for example on a stick. Nothing else on the computer is changed.

   *Only try it* below them starts the game without installing anything; when you
   leave it, it asks whether you want to keep it.
3. If there is a newer version than the one in the file, the setup says so and
   takes that one (*More* → off, if you want this very one). *More* also has the
   folder, the entry in the start menu, one on the desktop if you
   want it, and the language. If a game is missing,
   press it and choose its folder; that can wait until later, too
   (*Games and add-ons*).
4. If it has found games, or settings and savegames of yours from before, it asks **what comes along**:
   - **Your games**, as copies, each one whole. *Everything in one folder* has them ticked already, with
     their sizes and the free space. With *Install* nothing has to be ticked: the games are read from
     where they are. While they are being copied, *Go on without the rest* lets you play at once.
   - ***Keep settings and savegames***. Switch it off to begin afresh. Nothing is deleted: what was in
     the folder is put aside beside it, as `wusel-engine-old-<date>`.
5. **Play now**.

**"Windows protected your PC"**: Windows says this about every new program
without a paid certificate, and ours has none. Click **More info**, then
**Run anyway**. It asks once, for the setup; the installed game and its updates
start without it. If your browser says that the file "isn't commonly
downloaded", choose *Keep*. The page of the release has a file `SHA256SUMS`, if
you want to make sure that yours is the real one.

**To remove it**: *Settings → Apps → Installed apps → Wusel Engine →
Uninstall*. It asks whether your savegames and settings stay (they do unless you
say otherwise). Your games are not touched.

**Without the setup**: `wusel-engine-…-windows-x86_64.zip` is the same program
to unpack anywhere; start `wusel-engine.exe`. Started from your downloads for the
first time, it asks once where it is to live, with the same three choices.

For administrators, without a window:

    wusel-engine-…-setup.exe --silent [--to <folder>] [--portable] [--no-menu] [--desktop] [--older]
    wusel-engine.exe --uninstall --silent [--all]

(`--desktop` puts an entry on the desktop, too; over an older version the entries
stay as they are. A newer version that is installed already stays, unless you say
`--older`. `--all` also deletes settings and savegames.)

`wusel-tool-…-windows.zip` is not needed to play: a small program for a terminal,
for people who make maps (it is there for Linux, too).

## Updates

When the game starts, it looks for a newer version, for three seconds at most. If
there is one, a page says what it brings, loads it and starts it; **Play now with …**
on that page goes on with the version you have. Without the internet, or if anything goes wrong, the
game simply starts. It never happens during a match, nor when you open a savegame, a replay
or an invitation.

A version that comes out while you are in the menu says so once: *Restart now* or
*Later*.

*Options → General → Automatic updates* has the other ways: load it beside
the game and install it at the next start; only ask; off. With the Warpzone launcher the launcher does all this.

### Test versions

Beside the finished versions there are test versions now and then, for whoever likes to try new things early. They come sooner
and more often, but only the most important things have been tested. You get them with *Options → General → Expert options → Which versions →
Test versions, too*, for Windows, Linux and Android. Their numbers have one more part, for example 0.5.2814-17, and the
page of an update says "Test version".

- Your savegames are kept: every later version loads them.
- With *Finished ones* again you keep the version you have until the next finished one is out. The game never goes back to
  an older version by itself.
- In a match everybody still needs the same rules; the game says if somebody has another version, as always.
- Please tell us what is wrong: *Report a problem or an idea* in the menu says by itself which version you have.

If you want to join a match and its host has another version, the game says which of the two is
newer. It either updates itself and joins, or fetches the host's version beside
yours for this one match.

## Linux and Steam Deck

1. Download `wusel-engine-…-linux-x86_64.tar.gz` and unpack it.
2. Start `wusel-engine`. It runs from any folder.

To have it in the menu of your desktop, start `wusel-engine-setup` once instead
(it is in the same folder): it puts the game into `~/.local/opt/wusel-engine`,
without an administrator, and you can delete the unpacked folder. To remove it,
right-click the entry in the menu, *Remove Wusel Engine*, or start
`~/.local/opt/wusel-engine/wusel-engine --uninstall`.

On the **Steam Deck**: in Desktop Mode, unpack it as above, then in Steam
choose *Games → Add a Non-Steam Game to My Library…* and pick
`wusel-engine`. In Gaming Mode it starts in full screen; the controls are
on the [Controls](Controls) page.

### One file: the AppImage

1. Download `wusel-engine-…-x86_64.AppImage` and put it where it is to stay, for example into `~/Games`.
2. Allow it to be started: right-click it, *Properties*, *Executable as Program* (GNOME) or *Is executable* (KDE); in a terminal
   `chmod +x wusel-engine-…-x86_64.AppImage`.
3. Start it. The first page proposes to keep it up to date and to put it into the start menu; both can be changed later in the *Options*, *General* (*Automatic updates*, and under *Expert options* *In the start menu*; the search finds them, too).

An update takes the place of the file, under the name you have given it. If you move the file, start it once from the new place: the start menu follows.
Tools such as Gear Lever, AppImageLauncher and AppImageUpdate know the file, too; when one of them has made an entry for the menu, ours stays away.

To keep everything beside it, for example on a stick, make a folder `portable` beside the file.

To remove it, switch *In the start menu* off in the options and delete the file. Your savegames are in `~/.local/share/wusel-engine`.

## macOS

1. Download `wusel-engine-…-macos-universal.zip` (for Apple Silicon and
   Intel Macs) and open it; move **Wusel Engine** into *Applications*.
2. The first start: macOS says the app cannot be checked for malicious
   software (it is not signed with a company certificate). **Right-click**
   (or Control-click) the app, choose **Open**, then **Open** again. If
   that does not offer *Open*: *System Settings → Privacy & Security*,
   scroll down, **Open Anyway**.

macOS support is new: please [report](Reporting-bugs) what does not work.

## Android

1. Download `wusel-engine-…-android.apk` on your phone or tablet and open
   it. Android asks whether your browser or file manager may install apps:
   allow it for this once.
2. Copy your game files to the device, see [Game files](Game-files).

Android 8 or newer, 64-bit (almost every device from the last years), with
Vulkan.

## Handhelds (PortMaster) — experimental

`wusel-engine-…-portmaster.zip` is a PortMaster package for Linux
handhelds. Unpack it into the `ports` folder of your SD card and copy your
game files into `ports/wuselengine/gamedata`. **It does not run yet on
devices without a desktop** (most handhelds): the engine still needs a
display path for them. This page will say when it does.

## Where your things are kept

Settings, savegames, replays and downloads are kept in the usual place of your
system, never in the folder of a game:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\wusel-engine` |
| Linux, macOS | `~/.local/share/wusel-engine` |

### Everything in one folder (portable)

Make a folder named `portable` beside the program (macOS: beside the app).
From the next start everything is kept in it. Then you can put the whole
folder on a stick and go on playing on another computer.

To take along what you have already, let the options do it: *General*, *Expert options*,
*Where everything lies*, *Keep everything beside the program*. That copies your things into the
folder, compares the copies and starts the game again. Then it asks once whether the old folder may
go. Whatever is only there stays in any case.

This does not work in a folder that you may not write to, such as `C:\Program
Files`. With the Warpzone launcher, Warpzone looks after your account and
savegames.

Games in a folder `games` beside the program are found by themselves, also
when the stick has another letter on the next computer:

    Wusel Engine\wusel-engine.exe
    Wusel Engine\portable\
    Wusel Engine\games\The Settlers III\

**The games can come along, too.** *Where everything lies → The games in one folder* copies
what Wusel Engine needs of them into the folder `games`: you see how much it is
and how much room there is, and choose which games. It can be stopped and goes on
later. Your own folders are only read, never changed; *Delete the copies* on the
same page goes back to them. Nobody needs this for playing: without it the games
are read from where they are installed. (If the program is neither installed nor
portable, the copies lie in `%LOCALAPPDATA%\wusel-engine\games`, on Linux in
`~/.local/share/wusel-engine/games`.)

**A copy of the Gold Edition of The Settlers IV** lacks missions, maps, films and voices that only the
History Edition has. If you own that one, too, and it is on this computer, the same page offers *Make the
copy complete*: it adds them from your own files. Nothing that is there already is replaced.

### Where everything lies

*Options → General → Expert options → Where everything lies* (also a button on *Games and add-ons*)
shows the folders of the program, your settings, savegames, replays, maps and copies of games, most of them
with their size, and opens each of them.

### Cleaning up

*What can go?* on the same page lists copies of games, old versions of Wusel Engine, and settings and
savegames that were put aside or that this program does not use, each with its size.

- Nothing is ticked beforehand. Only what you tick goes, after a question, and then it is really gone: it
  does not go to the recycle bin.
- Savegames made with an old version stay when you delete that version.
- The folders your games are installed in are never touched.
- Your downloads are looked through only if you ask for it (*Look in my downloads, too*), and only for old
  packages and versions of Wusel Engine.

### Twice on one computer

You can start the game twice, also with the same folder: automatic saves and quick
saves of the second one get names of their own, and on the local network they are two
players. To keep them apart completely, give one another folder:

    wusel-engine --home D:\Anna
