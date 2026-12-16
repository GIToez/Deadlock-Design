# Ravenwood — City Blueprint

> Rewritten 2026-12-02 against the city as **built** in `GIToez/Deadlock-Protocol`
> (`mapper/rooms/rm_ravenwood.tmj`). The first draft of this file described a three-by-three grid
> that was never built; the map went four-by-four with a ringed square at its centre, and the
> project owner has confirmed that is the intended layout. Where this document and the map
> disagree, **the map is right** — it is authored, walkable and in the build.
>
> Supersedes the loose description in [`STORY_NOTES.md`](../STORY_NOTES.md) → "Ravenwood City
> Layout — Cross-Validated."

## The sheets

Drawn to scale from `mapper/rooms/rm_ravenwood.tmj` in `GIToez/Deadlock-Protocol`. Every
coordinate is read from the map itself, so these are regenerated rather than maintained by hand —
`tools/mapper/blueprint/` holds the five generators. Re-run them after any map change.

**Everything on one sheet:**

![Ravenwood — master blueprint](../Assets/Reference/ravenwood_blueprint_master.png)

**The valley** — districts, approach roads, the seal:

![Ravenwood — the valley](../Assets/Reference/ravenwood_blueprint_valley.png)

**Downtown buildings** — every block populated, cut-throughs and key items marked:

![Ravenwood — downtown buildings](../Assets/Reference/ravenwood_blueprint_buildings.png)

**Traversal** — obstacles, the five loops, Conglomerate territory by crest count:

![Ravenwood — traversal](../Assets/Reference/ravenwood_blueprint_traversal.png)

**The five districts** — critical path, crest, and which secondary building holds the tool that
unlocks which room:

![Ravenwood — the five districts](../Assets/Reference/ravenwood_blueprint_districts.png)

**The map as actually painted**, rendered from the tile layers rather than from the design —
8.0% buildings, 26.9% road, 46.8% empty grass, 26.4% deliberately bare:

![Ravenwood — as painted](../Assets/Reference/ravenwood_map_as_painted.png)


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

---

## What a block should look like — concept

![Ravenwood intersection — concept](../Assets/Reference/ravenwood_intersection_concept.png)

One junction, four corners, four different kinds of building: a single-storey garage with roller
shutters and a fenced yard; two-storey red brick commercial with ground-floor shopfronts, an awning
and a service alley; a pale stone civic building with a columned portico; a terrace of narrow houses
with porches and front gardens.

For comparison, the same junction as currently built — every building the hotel's west wing at a
different width:

![Ravenwood intersection — as built](../Assets/Reference/ravenwood_intersection_as_built.png)

**The gap is architectural, not geometric.** No arrangement of one façade reads as a town. What the
city needs before any more layout work is a second and third building kit: a flat-fronted commercial
strip with shopfronts at ground level, a single-storey house, a low industrial shed. Once blocks can
be built from different materials and heights, the block depth and row count answer themselves.

Two things the concept settles on its own:

- **Blocks are shallower than ours.** Buildings sit close to the street with little interior. The
  built blocks are 2720 px deep with two 464 px alleys — alleys wider than a whole street (272 px).
- **Row count is the wrong question.** Nothing here is "two rows" or "three rows". Each block is
  built to suit what it is: the terrace runs its frontage, the garage sprawls across its lot, the
  civic building stands alone. Fit the block to its use, not to a template.

### Settled regardless of when the city gets built

1. **Two rows, not three.** The middle row of a three-row block is seen from one alley and nowhere else.
2. **Alleys must be narrower than streets.** 160 px, not 464.
3. **Block interiors are paved, not grass.** Every block in town is currently lawn between buildings.
4. **Interior treatment follows use** — service alley for commercial, yards for residential, lot for mixed.

---

## Town traversal — the city is the dungeon

This implements, rather than overrides, the locked `CITY DESIGN` direction: *"Ravenwood is not a
series of corridors connecting five main buildings. It is a city... The streets between the five
districts are their own environment — explorable, dangerous, rewarding, and full of secondary
content that exists independently of the main objective."*

The topology is the puzzle. Learn the streets, hit something impassable, find the way round, and
the way round becomes a permanent shortcut that shortens the next trip. Back-and-forth is the
content, not a tax on it.

**This does not change the Downtown intro stretch.** `Downtown_Ravenwood.md` covers the short
linear run between Memorial Park and the open-order district phase — Pearl's, the Pharmacy, the
Library, City Hall, Riverside Apartments — and that stays linear, non-gated, no crest. Everything
below is the *wider city* either side of it.

### The obstacle vocabulary

Small and fixed, so the player learns to read the town at a glance. One obstacle, one answer.

| obstacle | opens with | permanent? |
|---|---|---|
| Bollard line (B1–B3) | Override Keycard, at that line's own panel | lowers for good |
| Wreck / collapse / fire | nothing — detour, or bait the Conglomerate into it | permanent block |
| Chained alley gate | Bolt Cutters | permanent open |
| Shutter or hasp | Tire Iron | permanent open |
| Deadbolted front door | that building's own key, held nearby | permanent open |
| Barricaded from the inside | reach the far side once | **the shortcut rule** |
| The Conglomerate | nothing. Leave. | moves with crest count |

### The shortcut rule

**Anything barricaded from the inside opens permanently the first time Jim reaches its far side.**

The three park gates already teach this. The town speaks the same grammar everywhere after, at
building scale — so a door reached the long way round, from an alley, becomes a two-way shortcut.

### Mandatory means self-contained

If a cut-through is required to get somewhere, its solution is **inside the pocket it gates** — the
player can always see the problem and its answer together. Puzzles that span the town stay
optional. This is what the five districts already do; it just extends to the streets.

**No district is ever gated.** Crest order stays open, so every district keeps a route that needs
no building.

### Key items

| item | source | opens |
|---|---|---|
| Ravenwood Street Map | guardhouse corkboard | the town map view |
| Bollard Override Keycard | guardhouse desk | B1, B2, B3 at their own panels |
| Groundskeeper's Key Ring | Pearl's Diner counter | one park padlock — which, the player finds out the hard way |
| **Bolt Cutters** | Fire Station, Police district | **two town alley gates** *and* the Evidence Room locker |
| Tire Iron | Kessler's Auto Repair, car on the ramp | shutters and hasps, never deadbolts |
| Lineman's Keys | bucket truck outside the Telephone Exchange | exchange equipment room, and its roof access |

Giving the Bolt Cutters two further uses is the change that does most work: a southwest side-trip
now pays off in the middle of the grid and again out east.

### The outskirts

Five plots carry secondary locations that previously existed in canon with no position on the map:

| plot | holds |
|---|---|
| **The Farm** | fenced paddocks, barn, the **Generator Fuel** drum — outside every district, so it belongs to nobody |
| **Hillside Residential** | locked houses climbing toward the monastery; the game's one long walk |
| **Riverside** | Riverside Apartments, the bus depot, River Road |
| **Civic Complex** | Fire Station, Municipal Garage, City Courthouse |
| **Campus Lane** | Medical Arts Building, Parking Structure, Student Housing |

Most outskirt houses are **boarded, burnt or bricked** — visibly never opening, so nobody tries
twice. A handful are locked and open later. A few are open with a stash or a note. A locked door is
either plainly permanent or a shortcut you will earn; never ambiguous.

### The Hargrove house

Pearl's note sends her to the Hargrove family on Willow Street. The Fire Station dispatch board
logs `11:52 PM — STRUCTURE FIRE, WILLOW ST — DISREGARD, MULTIPLE CASUALTY` the same night. The
burnt frontage on Willow **is** that house.

A player who read the note downtown and the board in the southwest can find the house in between
and work out what happened to her, unprompted. Keep her body out of it — a diner apron in the yard
and nothing else, consistent with how the game treats minor environmental deaths.

### The Conglomerate on the grid

It roams unpredictably, on no fixed route — but what it **owns** scales with crest count:

| crests | territory |
|---|---|
| 1 | first sighting, at distance |
| 2 | roams downtown; **baiting becomes possible** |
| 3 | takes **Cedar between Heron and Raven** — the opening corridor, and the shared stem of all three gate routes |
| 4 | owns blocks (1,1) and (2,1), forcing routes through buildings |
| 5 | owns the square — the Circle and its four band blocks |

Baiting answers a question `Creatures/Zombie_Conglomerate.md` leaves open, with three specific
targets: the Main Street wreck, the Willow collapse, and the Kestrel/Chestnut quarantine barrier.
Each has a safe alternative, so a failed bait costs time, never progress.

At three crests the way off the hotel's own street becomes **Doyle's Tap** — deadbolted, key in
Vance's Market on the same block, available as an ordinary optional stash long before that. Open it
early and you walk through. Didn't, and you solve it now with the thing in the street behind you.

### District scale

All five district plots are drawn against the only building actually built. The hotel is
3184 x 592 px and one facade row is 592, so four structures stacked with roads between them needs
about 4000 px of depth. The plots were three times that and are now 41% of their former area.

Our Lady of Solace is the exception at 6200 wide, because Monastery Road is a 6100 px road internal
to the grounds.

### The Monastery's load-bearing secondary

`CANON.md` requires secondary locations to stay woven into their district's puzzle rather than
being separate optional content. Four districts comply; the Monastery did not, with both its
outlying locations optional lore.

**The fourth bell clue is on a founder's gravestone at Hillside Cemetery.** The Chapel mural, the
Library prayer book and the Cloister statue give three; the fourth is outside the walls.

---

## The city in concept — every block drawn

Twenty-six overhead concepts generated 2026-12-16, all in one camera and one palette: the block seen
from **directly overhead**, roofs from straight above, street-facing walls as upright bands, streets
with lamps on all sides. Style-anchored to `ravenwood_intersection_concept.png`.

**These are reference art, not geometry.** They show material, density and mood. The authoritative
dimensions stay in `city-layout.md`: blocks 3552 x 2720 px, facade rows 576 px, widths 480 + 224N.

### Why this camera

Three earlier attempts came back in rotated three-quarter isometric and were rejected. The cause was
the prompt, not the model — the phrase *"2.5D view looking down from above and slightly in front,
roofs seen from above and walls facing the viewer"* describes isometric, and the style image could
not override it because a style image carries only palette, outline, detail and shading. The fix was
negative: *"NOT isometric. No 45-degree rotation, no corner of any building visible, no side walls
receding, no diagonal lines, no vanishing point."* Keep that block in any future prompt.

### The sixteen grid blocks

Blocks are `(col,row)`, col 0–3 west→east, row 0–3 north→south. Every facade faces south.

| block | fronts | holds | concept |
|---|---|---|---|
| (0,0) | Chestnut | Public Library, rear door open onto its alley | `ravenwood_block_0_0_library_concept.png` |
| (1,0) | Chestnut | bakery cut-through; **C2** collapsed frontage | `ravenwood_block_1_0_bakery_concept.png` |
| (2,0) | Chestnut | City Hall, front barricaded | `ravenwood_block_2_0_city_hall_concept.png` |
| (3,0) | Chestnut | The Terraces; **C6** quarantine barrier | `ravenwood_block_3_0_terraces_concept.png` |
| (0,1) | Main | ordinary trade; **P4** bus across Wren | `ravenwood_block_0_1_bus_closure_concept.png` |
| (1,1) | Main | Pearl's Diner at the Heron corner, barbershop, pharmacy | `ravenwood_block_1_1_main_pearls_concept.png` |
| (2,1) | Main | Memorial Circle band block, L-shaped | `ravenwood_block_2_1_park_band_concept.png` |
| (3,1) | Main | Bookstore; burnt frontage across the road | `ravenwood_block_3_1_bookstore_concept.png` |
| (0,2) | Cedar | Post Office and its loading yard | `ravenwood_block_0_2_post_office_concept.png` |
| (1,2) | Cedar | band block, chained park gate | `ravenwood_block_1_2_park_band_concept.png` |
| (2,2) | Cedar | band block, **park entrance and guardhouse** | `ravenwood_block_2_2_park_gate_concept.png` |
| (3,2) | Cedar | Kessler's Auto Repair, Telephone Exchange | `ravenwood_block_3_2_auto_exchange_concept.png` |
| (0,3) | Willow | hardware store, thrift store; **C3** Hargrove fire | `ravenwood_block_0_3_hardware_fire_concept.png` |
| (1,3) | Cedar | **Ravenwood Hotel — built, not a concept** | — |
| (2,3) | Willow | Riverside Apartments | `ravenwood_block_2_3_riverside_apts_concept.png` |
| (3,3) | Willow | Ravenwood Motel | `ravenwood_block_3_3_motel_concept.png` |

### The five districts

Drawn at hotel scale — the main building about one block's footprint, grounds around it. Several
picked up their canon secondaries unprompted.

| district | concept | secondaries visible |
|---|---|---|
| Ravenwood Police Station | `police_station_grounds_concept.png` | sally port, rear compound |
| St. Dymphna Hospital | `hospital_grounds_concept.png` | chapel wing, plant yard |
| Steelgate Refinery | `refinery_grounds_concept.png` | rail siding, Machine Shops |
| Worthy Academy | `academy_grounds_concept.png` | athletic field, Student Housing |
| Our Lady of Solace | `monastery_grounds_concept.png` | cemetery, **Catacombs entrance** |

### Off the grid

| place | concept |
|---|---|
| Memorial Park interior, with the Founders Memorial | `memorial_park_overhead_concept.png` |
| Hotel courtyard, boss-fight layout | `hotel_courtyard_layout_concept.png` |
| Fire Station and City Courthouse, Police road | `ravenwood_fire_station_courthouse_concept.png` |
| Detached residential street | `ravenwood_residential_street_concept.png` |
| Outskirts farm | `ravenwood_outskirts_farm_concept.png` |

### What the block fit study measured

`ravenwood_block_fit_study.png` drops concepts into real slots at the 576 px facade height.

Scaled that way, every one lands within 5% of a legal `480 + 224N` width — fire station 2258 (N=8),
diner 2152 (N=7), refinery 1653 (N=5), police 1137 (N=3). **Two buildings fill a whole block edge.**
The kit facades are tall and narrow and need four per row, which is why a built block reads as a wall
of clones; real buildings are roughly double the width per storey.

### Known faults in this set

- **(0,3)** — the Hargrove fire is on the block's *west* side. C3 is Willow, the *south* frontage.
- **(1,1)** — the diner's neon reads `DINER`, not `PEARL'S`. Canon makes a point of the name.
- **(2,1)** — the chained park gate did not render; railings only. (1,2) has it.
- **Hospital** — road paint came out garbled as `EMERGE4CA`.
- **Memorial Park** — first pass drew a granite obelisk. Corrected by passing
  `memorial_park_founders_memorial_concept.png` in as a labelled reference; the bronze figure, water
  basin and five-wedge medallion are right in the committed version. Wedge labels and the archway
  inscription are below legible size at this scale.

### The valley seal

The four edges that make the town a trap had no art of any kind. `city-layout.md` left the ridge,
the flanks and the river band deliberately unpainted so the seal would read as metadata with
nothing behind it; these three say what should go there.

| edge | concept |
|---|---|
| North Ridge, and the same treatment for both flanks | `ravenwood_north_ridge_concept.png` |
| The river band along the south | `ravenwood_river_band_concept.png` |
| Ravenwood Bridge, the only crossing | `ravenwood_bridge_concept.png` |

The ridge is drawn as impassable rather than merely steep: unbroken pine canopy, rock outcrops,
two landslip fans, and a fire track that switchbacks a short way up and stops dead at a slip. The
fence and warning sign at its foot are the legible edge — the player should be able to tell from
the ground that there is no way over.

The bridge carries canon's `OAKRIDGE 35` sign on the southern approach. **Highway 13 itself is not
drawn and should not be** — it is a fixed, non-interactive shot per Chapter 1's convention, and the
physical trace of the Highway 13 confrontation lives in the police station's wrecked patrol lot,
not on the road.

One thing the river concept raises: its storm drain outfall is a large circular pipe discharging
into the river, drawn big enough to walk into. **The sewer network is still absent from every
document.** If it is ever built, this outfall is where it meets daylight, and the concept should be
treated as having made that choice by accident rather than by design.
