# Troubleshooting

**"Game data not found"** — see [Game files](Game-files). The screen lists
every place that was searched.

**Texts or buttons are missing or show odd names** — `S4_Main.exe` is
missing from the game folder: copy it too.

**The window stays black / the game does not start** — Wusel Engine needs
Vulkan, Metal or DirectX 12 graphics. Update your graphics driver. On
Linux, `WGPU_BACKEND=gl wusel-engine` tries OpenGL instead.

**No sound** — check the volumes under Options; on Linux the engine uses
ALSA (PipeWire and PulseAudio provide it).

**Network game not in the list** — the host and you must be on the same
network and allow UDP ports 47624–47632 in the firewall; or join by address
(see [Network games](Multiplayer)).

**Something else** — [report it](Reporting-bugs); the log helps: start the
game from a terminal (`wusel-engine` on Linux/macOS, `wusel-engine.exe` in
a command prompt on Windows) and copy what it prints.
