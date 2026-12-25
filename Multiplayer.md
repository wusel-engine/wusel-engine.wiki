# Network games

Wusel Engine plays network games without a server: one player hosts, the
others join over the local network or by the host's address.

## On the local network

1. The host: **Free play**, choose a map, and set **Open to** at the top to
   **Local network**.
2. The others: **Join others**; the match appears in the list. Select it and
   join.
3. Everybody picks a tribe (and the host the teams); the host starts.

## Different releases

You don't need the same release to play together, only the same **rules**: a
release that changes menus or pictures still plays with older ones. Each
game has its own number for its rules (it stands on the page *Thanks*), so a
change in The Settlers III doesn't matter to a match of The Settlers IV.

If the rules differ, the list says which release the match needs, and one press
fetches that release from GitHub, starts it and joins. It is put beside yours; your
settings and savegames stay as they are, and when you close it, yours comes back.
The same goes for old replays. On Android, and where a launcher keeps the game
up to date, you are told who has to update instead.

Release 0.5.1209 and older ones only play with exactly the same release.

## Over the internet (direct address)

The host's computer must be reachable on **UDP port 47625** (or the port
the lobby shows):

1. On the host's router, forward UDP port 47625 to the host's computer
   ("port forwarding", see your router's manual). A firewall on the host
   must allow the game too.
2. Find the host's public address, for example on a "what is my IP" page.
3. The others type that address under **Join others** (`203.0.113.5`, or
   `203.0.113.5:47626` for another port).

A VPN for games (ZeroTier, Tailscale, …) works as well: then it is like a
local network and needs no port forwarding.

## Speed

Everybody in a match has the same speed. The host can set it before the match, from 50 % to
400 %: **Settings → Everything → Multiplayer → Speed with others**. If one machine is too slow
for it, all wait for that one; the number in brackets beside the clock says what is reached.

## Playing on from a replay

Open a replay, go to any moment of it and press **Play on from here**. A page asks who
plays which settlement: you alone, or everybody in the room, with computer players, friends
who come later or nobody for the rest. Afterwards you can go back to the replay together.

## When something goes wrong

- **Somebody drops out**: the computer plays their settlement until they
  join again — they get their own settlement back.
- **The host leaves**: another player continues as the host and the others
  reconnect to them by themselves.
- **The game gets out of step** (a desync): the host sends the game state
  again and everybody plays on.
- **Saving**: every player keeps network saves (F5, and an autosave);
  any of them can host the save again and everybody gets their seat back.

Chat: press **Enter** in the game, or **Shift+Enter** to write to your allies
only. In The Settlers IV you also choose at the line itself whom it is for
(a click on *To everybody*, or Tab while you write): everybody, your allies or
one player. Nobody else gets such a line. If the host still plays an older
release that cannot do this, nothing is sent and the game tells you.
