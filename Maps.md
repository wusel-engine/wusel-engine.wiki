# Maps: repeating, symmetry, random maps

## More players than the map has places

Every map of every game, also Widelands, random maps, worlds of The Settlers I and maps of the community, can
be played several times side by side. **Free play** or the page of a **network game** → **Repeat the map**:

- **Side by side** and **below each other**: how often the map is repeated. The picture shows the land at once,
  and the line above it says how many can play: `2 × 2: 16 players`.
- **As needed**: one copy as long as there is room. The land grows when somebody joins or you add a computer
  player and there is no free place.
- **Mirrored** (Settlers II and Widelands): every other copy is a mirror image. The land of Settlers I, III and
  IV is slanted; a mirror image of it would not fit together, so those maps are only repeated.

Everything of the map comes along: land, trees, stones, animals, resources, and what the map gives its players
at the beginning. The first copy has the players 1, 2, 3 …, the next copy goes on with the numbers behind. Teams
are teams of their copy.

- Maps of Settlers I, II and Widelands have no edge and fit together without a seam. The sea at the edge of the
  maps of Settlers III and IV is made narrower between two copies. If all players of a map begin on one land, a
  land bridge leads to every neighbouring copy; on maps with islands the sea stays, wide enough for ships.
- A repeated map is for free play. If the map has a script with a goal of its own, it is left out; the page says so.
  Campaigns are not repeated.
- There is no limit of our own. What ends it:
  - the number of a player is one byte, so about 250 can play (further copies are there, but nobody begins on them);
  - coordinates end at 32767 fields;
  - the memory of the devices. A match may take half of what a device has. The lists of copies end where the land
    would need more, and the page says so: *More copies would need about 6.1 GB of memory, Anna can give them
    4.0 GB.* In a network game the device with the least memory counts.
  - Long before that a match can be slow. That is only a hint on the page, nothing is forbidden.
- Network games: the host chooses, everybody gets the same land. Saves, replays and spectators work as always; the
  name of the map is followed by `2 × 2`.

## Editor

It opens and saves maps of all games: The Settlers I to IV and Widelands.

- **Choose** is the tool at the beginning: a click shows what is there (ground, height, plants, ore, people, buildings, whose land)
  and lets you change it. Click the same place once more to get to what else is there. Nothing changes until you do.
- The held right button moves the map, the wheel zooms, a right click or Escape puts a tool away. Whoever prefers the old way finds it
  in the options (search for "editor").
- **Buildings** of The Settlers III and IV follow the rules of a match: a guard house brings its soldier and its land, other houses
  need land of their own, mines a mountain, ports a shore. If something cannot stand there, the editor says why.
- Every step can be taken back. Whoever saves for the original game is told what its format cannot hold.
- Your maps are in the list under **Free play**, with picture, description and players.

The **Mirror** button opens a page with a small picture of every symmetry: what is painted at the mark appears at
all the others. The map must have the right shape for some of them; the page says which ones and why.

- **Keep while painting**: everything you do happens in every part. Lines on the land show the parts.
  **Do it once to the whole map**: the first part is copied to the others now.
- **Equal parts**: any number side by side and below each other (3 × 2, 5 × 1 …). If the map cannot be divided like
  this, the page offers the nearest size that can.
- **Make the map larger**: repeats the whole map with all its players, one step to undo.

The rough sketch has the same page, also with the number of times the finished land is repeated.

## Random maps

**Symmetry**, one of the first settings, opens a page with a small picture of each kind. There you also choose how
many times the finished land is repeated side by side and below each other. All parts are exactly the same, so everybody has the same chances.
Players and size are those of one part. Codes of older versions still make the same maps.

For **The Settlers III and IV** the page begins with 1024 × 1024 points, eight players in two teams, no lakes or seas and
many resources, mirrored on both diagonals: the two teams begin west and east, and whoever begins opposite you has
the same land. In The Settlers IV a map can have up to 2048 × 2048 points. The former settings are the template
*Balanced*; everything you change is there again the next time. A device with little memory begins with 512 × 512
points and four players, and says so on the page.
