# Ravenwood — City Blueprint

> Rewritten 2026-12-02 against the city as **built** in `GIToez/Deadlock-Protocol`
> (`mapper/rooms/rm_ravenwood.tmj`). The first draft of this file described a three-by-three grid
> that was never built; the map went four-by-four with a ringed square at its centre, and the
> project owner has confirmed that is the intended layout. Where this document and the map
> disagree, **the map is right** — it is authored, walkable and in the build.
>
> Supersedes the loose description in [`STORY_NOTES.md`](../STORY_NOTES.md) → "Ravenwood City
> Layout — Cross-Validated."

## The grid as built

973 × 765 tiles — 15568 × 12240 px. Five streets each way on a 17-tile cross-section (two lanes,
three-tile pavements), bounding **sixteen blocks** of 222 × 170 tiles.

| | Streets, in order | Scheme |
|---|---|---|
| East–west, north to south | **Birch · Chestnut · Main · Cedar · Willow** | Trees |
| North–south, west to east | **Wren · Heron · Raven · Shrike · Kestrel** | Birds |
| Round the square | **Memorial Circle** | — |

Main Street runs east–west through the middle of town and out of it both ways, the way Highway 13
does. Raven Street is the town's own name street and runs north–south through the centre. Both
stop at Memorial Circle and resume on the far side, so the square is on the two axes rather than
off to one side.

## Memorial Park and the square

The park is **207 × 163 tiles** at the centre of the map, ringed by **Memorial Circle**. Four
approaches T into the ring — Main from the east and west, Raven from the north and south — and
those four are the park's four gates. The band between the ring and the surrounding streets is
**four L-shaped corner plots**, 110 tiles deep east and west, 80 deep north and south.

This replaces the first draft's scheme of three locked gates opened by three cross-city routes.
The ring road already gives the park four ways in; what gates them is the **bollard system**,
which is canon in [`Scripts/Chapter_2_Ravenwood.md`](../Scripts/Chapter_2_Ravenwood.md) and
needs no second mechanism on top of it.

## The opening corridor

Chapter 1 closes on Jim stepping through the hotel's **north courtyard gate**. That gate is on the
hotel block's north edge, opening onto **Cedar Street**.

The hotel occupies the block at grid column 1, row 3 — one block west and one block south of the
square. So Chapter 2 does not open with Jim crossing a street into the park; it opens with a walk,
and the walk is the point:

1. Out of the courtyard gate onto Cedar. A blood trail at the threshold turns **east**.
2. East along Cedar the length of the hotel's block, to the **Raven Street** junction.
3. North up Raven one block to Memorial Park's **south gate**. Cindy's torn robe is in the hedges
   along the park's outer fence on the way up.

Three bollard lines hold him to that corridor: **Cedar west of the hotel**, **Cedar east of
Raven**, and **Raven south of Cedar**. Each line has its own control panel. The Bollard Override
Keycard found in the park guardhouse is an authorization, not a master switch, so the city opens
junction by junction in whatever order the player walks it.

The west line is the one that matters for tone: Cedar runs west toward the southwest district and
the **Police Station**, and blocking it is what makes going east feel like a choice taken away
rather than a corridor Jim never noticed.

## Districts

Five roads leave the grid for the five crest locations, in their canon compass positions:
northwest to the **Refinery**, northeast to the **Hospital**, southwest to the **Police Station**,
southeast to the **Academy**, and north off Birch St up the ridge to the **Monastery**.
Highway 13 and Ravenwood Bridge are off the south edge, past Willow.

## Buildings

Sixteen blocks, of which one is the hotel's and four are the band round the square. The rest are
empty ground in the build — no frontage, no interiors. Everything any script already depends on
has somewhere to go:

| Building | Where | Why it has to exist |
|---|---|---|
| Fire Station, City Courthouse | Southwest, off the Police road | `Police_Station.md` 8 and 10 mentions; its script 6 each |
| Machine Shops | Northwest, Refinery grounds | `Foundry_Refinery.md`, 13 mentions, concept art exists |
| Student Housing | Southeast, Academy grounds | `Academy.md`, 12 mentions |
| Pearl's Diner, Public Library, City Hall, Bookstore, Post Office, Hardware | Downtown blocks | Scripted in `Chapter_2_Ravenwood.md` Scenes 19–23 |
| The Terraces | A north block | Residential; the north approach needs somewhere to walk through |

## The three gate routes

Memorial Park's north, east and west gates are chained from the street side. Each opens
permanently the first time Jim reaches its far side — which he can only do by leaving through the
south gate, crossing a piece of the city, and coming back at it from behind. After that it is a
two-way shortcut for the rest of the game.

**None of the three is on the critical path.** Jim can always walk the long way round, so none of
them can block progress, and that is what makes a key or a code safe here where
[`CANON.md`](../CANON.md) forbids one inside a district. A key on a shortcut is a reward. A key on
the critical path is a wall.

Three gates, three different kinds of thing, so three unlocks are not the same errand three times.

### East gate — reach it

The short one, and the one that teaches the pattern.

Out the south gate, down Raven to Cedar, east to **Shrike**, north to **Main**, west along Main to
the gate. One block out and one block back, no item, no code. Jim lifts the chain off from the
street side and the gate swings in.

*Teaches: these open from the other side. Everything the player later does at the west and north
gates depends on believing that, and this is where they learn it for free.*

### West gate — the groundskeeper's keys

Out the south gate, down Raven to Cedar, **west** past the hotel, north up **Heron**, and
**Pearl's Diner** is on the corner of Heron and Main (Scene 19).

The groundskeeper is in the diner. He chained the park gates himself — all three, from the street,
working his way round — and then came here, and did not go back. The key ring is on the counter
beside a cup of coffee that was poured and never drunk.

*One key, one gate: the ring has the diner's spare, a truck key and one park padlock key on it,
and the other two padlocks take different keys he never carried together. The player should check
the ring at the other two gates and find out the hard way.*

*Teaches: the city has bodies in it, and they were people doing jobs. The gates were chained by
somebody who thought he was helping.*

### North gate — the combination, read at City Hall

The long one. Out the south gate, west or east, north the length of the grid to **Chestnut**, and
**City Hall** (Scene 23). The Parks & Recreation office is in there, and so is the padlock
schedule for every municipal gate in Ravenwood, including this one.

The north gate's padlock is a combination, not a keyway — it is the service gate, the one the
mowers come through, and it is on a number so the seasonal staff do not need keys.

Jim reads the number at City Hall and walks it down Raven to the gate.

*Teaches: information is a key. This is the first time in the chapter that something Jim read
somewhere else is what opens something, and it sets up the crest puzzles, which are all that.*

### What this costs in buildings

The east route needs no interior. The west route needs **Pearl's Diner** enterable. The north
route needs **City Hall** enterable, or at least its lobby and one office. Both are already
scripted in [`Scripts/Chapter_2_Ravenwood.md`](../Scripts/Chapter_2_Ravenwood.md); neither is
built. Until they are, the east gate is the only one of the three that can be finished.

## Open — the Conglomerate and the grid

[`Creatures/Zombie_Conglomerate.md`](../Creatures/Zombie_Conglomerate.md) has no fixed route by
design — it roams, and its stages are gated on crest count. Nothing there needs updating for the
new map. But two of its stages assume city geometry:

- **Stage 3** blocks "a specific, familiar street outright, forcing a detour." In a regular
  four-by-four grid a blocked street is a thirty-second walk around one block, which is not a
  detour, it is an inconvenience. It only bites at a **chokepoint**, and the built city has
  exactly three kinds: the four district approach roads, the four T-junctions onto Memorial
  Circle, and the bollard junctions. Stage 3 should be written to those, not to a downtown street.
- **Stage 4** forces "alternate routes through buildings/interiors." The city has no enterable
  buildings yet. This stage cannot exist until the blocks have frontage and at least some of the
  downtown interiors are built.

## What the map does not have yet

- **Block frontage.** The blocks are open ground, so the pavements have nothing behind them.
  Nothing can be entered but the hotel.
- **The park interior.** A flat green slab: no paths, treeline, fountain, or the five crest
  recesses the Founders Memorial needs.
- **The hotel courtyard interior.** Walled and reserved, bare inside.
- **The sewer network.** The concept map's strongest idea and still absent from every document.
  Wants its own blueprint: entrances, which connect to which, what is flooded until when.
- **The Quarantine Checkpoint** east of the Hospital, on the concept map and not yet placed.
