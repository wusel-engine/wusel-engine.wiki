# Installing

Download the file for your system from the
[latest release](https://github.com/wusel-engine/wusel-engine/releases/latest).
Wusel Engine updates itself afterwards (you can turn that off, see
[Privacy](Privacy)).

## Windows

1. Download `wusel-engine-…-windows-x86_64.zip` and unpack it anywhere,
   for example into `Documents\Wusel Engine`.
2. Start `wusel-engine.exe`.

**"Windows protected your PC"**: the program is not signed with a company
certificate (those carry a person's or company's name). Click **More info**,
then **Run anyway**. Windows remembers this.

## Linux and Steam Deck

1. Download `wusel-engine-…-linux-x86_64.tar.gz` and unpack it, for example
   into `~/Games/wusel-engine`.
2. Start `wusel-engine`.

On the **Steam Deck**: in Desktop Mode, unpack it as above, then in Steam
choose *Games → Add a Non-Steam Game to My Library…* and pick
`wusel-engine`. In Gaming Mode it starts in full screen; the controls are
on the [Controls](Controls) page.

## macOS

1. Download `wusel-engine-…-macos-universal.zip` (for Apple Silicon and
   Intel Macs) and open it; move **Wusel Engine** into *Applications*.
2. The first start: macOS says the app cannot be checked for malicious
   software (it is not signed with a company certificate). **Right-click**
   (or Control-click) the app, choose **Open**, then **Open** again. If
   that does not offer *Open*: *System Settings → Privacy & Security*,
   scroll down, **Open Anyway**.

macOS support is new: please [report](Reporting-bugs) what does not work.
The macOS file of a new version may come a little later than the others.

## Android

1. Download `wusel-engine-…-android.apk` on your phone or tablet and open
   it. Android asks whether your browser or file manager may install apps:
   allow it for this once.
2. Copy your game files to the device, see [Game files](Game-files).

**Versions before 0.5** download updates but cannot install them. Install 0.5 or
newer once by hand as above (your savegames and settings stay); after that the
app updates itself.

Android 8 or newer, 64-bit (almost every device from the last years), with
Vulkan.

## Handhelds (PortMaster) — experimental

`wusel-engine-…-portmaster.zip` is a PortMaster package for Linux
handhelds. Unpack it into the `ports` folder of your SD card and copy the
folder of each of your games into `ports/wuselengine/gamedata`. **It does not run yet on
devices without a desktop** (most handhelds): the engine still needs a
display path for them. This page will say when it does.
