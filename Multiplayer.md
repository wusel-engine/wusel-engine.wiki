# Network games

Wusel Engine plays network games without a server: one player hosts, the
others join over the local network or by the host's address.

## On the local network

1. The host: **Multiplayer → Host game**, choose a map. The lobby opens.
2. The others: **Multiplayer**; the game appears in the list. Select it and
   **Join**.
3. Everybody picks a tribe (and the host the teams); the host starts.

Everybody needs the same version of Wusel Engine (it updates itself; the
list marks games of other versions).

## Over the internet (direct address)

The host's computer must be reachable on **UDP port 47625** (or the port
the lobby shows):

1. On the host's router, forward UDP port 47625 to the host's computer
   ("port forwarding", see your router's manual). A firewall on the host
   must allow the game too.
2. Find the host's public address, for example on a "what is my IP" page.
3. The others type that address under **Multiplayer** (`203.0.113.5`, or
   `203.0.113.5:47626` for another port) and **Join**.

A VPN for games (ZeroTier, Tailscale, …) works as well: then it is like a
local network and needs no port forwarding.

## When something goes wrong

- **Somebody drops out**: the computer plays their settlement until they
  join again — they get their own settlement back.
- **The host leaves**: another player continues as the host and the others
  reconnect to them by themselves.
- **The game gets out of step** (a desync): the host sends the game state
  again and everybody plays on.
- **Saving**: every player keeps network saves (F5, and an autosave);
  any of them can host the save again and everybody gets their seat back.

Chat: press **Enter** in the game.
