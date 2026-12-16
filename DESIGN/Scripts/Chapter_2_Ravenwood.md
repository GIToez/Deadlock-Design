# Chapter 2 — Ravenwood (Downtown & Memorial Park)

> Scene-by-scene script, continuing the numbering convention from [`Chapter_1_One_Night_Only.md`](Chapter_1_One_Night_Only.md)
> (numbering restarts at Scene 1 for this chapter). Covers the street crossing, Memorial Park
> (clearing it, the guardhouse, the Founders Memorial), and the Downtown introduction (Pearl's
> Diner, the Ravenwood Pharmacy, the Public Library, Riverside Apartments, City Hall) — Scenes
> 1–23, ending as Jim first steps into the open-order district phase.
>
> This file covers only the shared Downtown/Memorial Park content every district route passes
> through before splitting off into each district's own standalone script file — see
> [`Scripts/README.md`](README.md) for the current file list.
>
> Status: Scenes 1–19, 21, and 23 (the street crossing, Memorial Park, Pearl's Diner, the Library,
> and City Hall) are drawn from material marked `FINALIZED CANON — LOCKED` in
> [`AI.json`](../AI.json). Scenes 20 and 22 (the Pharmacy and Riverside Apartments) are new
> secondary locations added later to give Downtown more of a lived-in, residential texture — see
> [`STORY_NOTES.md`](../STORY_NOTES.md).

---

> **Perspective rule for this chapter.** The game is 2.5D, three-quarter top-down, camera close
> to the player — about half the hotel lobby on screen — and it never moves off him. There are no
> close-ups and no cutaway angles. So: anything the script says Jim sees has to be **readable from
> above at sprite scale** — shapes, lights, silhouettes, things on the ground. Fine detail lives in
> one of two places only: **document text**, which the game puts on screen full-size, or an
> **inventory item**, which the player can turn over in the item view. Nothing is described that
> would need the camera to come down to Jim's eyeline. If a beat only works in close-up, it is the
> wrong beat and it gets replaced by one that works from the ceiling.

## SCENE 1 — NORTH COURTYARD GATE / STREET ENTRY

The gate swings in against the wall and stays there. Jim steps through it onto Cedar Street.

Behind him the courtyard wall runs east and west and ends in the dark both ways. Ahead, the road.
Rain coming down hard enough to stand up off the asphalt in a low white haze. No cars moving. No
lit windows on the block. A long way off, under the rain, a siren is running with nothing to run
from.

*SFX: heavy rain, continuous; wind in power lines overhead; a siren two or three blocks out,
steady, not approaching. No traffic at all — the absence should be audible. This is a town centre
and nothing in it is moving.*

At the threshold, the water coming off the kerb is the wrong colour. It thins as it goes and it
does not stop: out of the courtyard behind him, across the pavement, right at the kerb, and away
east down the gutter.

*Player control begins here. No line from Jim and no camera move onto the trail — at this angle it
simply reads as the one thing on the street going anywhere, and the player follows it or doesn't.*

**West**, out of town: a traffic barrier dragged half across Cedar, cones scattered off it into
the road. Past it, steel bollards stand raised across the full width of the carriageway.

**East**, the way the gutter runs: cars parked along the kerb, one with its driver's door hanging
open and the dome light still burning. A handbag in the gutter with its contents out across the
asphalt — purse, keys, a hairbrush, a single child's shoe, spread over four or five feet of wet
road in the shape of something dropped at a run.

Where Cedar meets the next cross street, **Raven Street** runs away north, and the park railings
start at the corner.

---

## SCENE 2 — CEDAR STREET

### Optional interaction — the spilled handbag

*Interaction prompt: [EXAMINE]*

Jim crouches over it. The shoe is the only thing he picks up, and he puts it back down.

*No item, no document, nothing gained. The scene is the spread of objects on the road, which the
player can already see from above, and the one beat of Jim handling the smallest of them.*

### Optional interaction — the police flashlight

Against the kerb by the barrier, still lit, rolling a few degrees each way in the wind. The beam
is thrown sideways into the gutter and lights nothing.

Jim has carried his own on his belt for twenty years. He takes the cells and leaves the body where
it is.

*Interaction prompt: [TAKE BATTERIES]*

*ITEM ACQUIRED: FLASHLIGHT BATTERIES*

### Optional interaction — the road closure notice

Laminated, zip-tied to the barrier frame at four corners.

*Interaction prompt: [READ NOTICE]*

> **RAVENWOOD EMERGENCY MANAGEMENT**
>
> **ROAD CLOSURE — AUTHORIZED PERSONNEL ONLY**
>
> By order of Ravenwood PD and County Emergency Services — all civilian foot and vehicle traffic
> is restricted beyond this point until further notice.
>
> **DEADLOCK PROTOCOL IS IN EFFECT.**
>
> Comply with all officer instructions immediately. Failure to comply may result in detention.
>
> This is not a drill.

> **JIM:** *"Who laminates a thing like this ahead of time."*

*Design note: his first line of the chapter, and it is not about the dead, the rain, or Cindy. It
is about procurement — somebody had a stack of these made up in advance, with a box of zip ties
and an order to put them out in. He reads infrastructure for a living and he gets to the planning
before the player does. The notice carries it because document text is one of the two things this
camera can show at full size.*

### The bollards

Three lines, closing the block: **Cedar west of the hotel**, **Cedar east of the Raven junction**,
and **Raven south of Cedar**. Eight to ten posts a line, steel, risen flush against each other
across the full road width. From above they read as what they are — not a barricade thrown up in a
hurry but municipal equipment, installed, maintained and keyed.

A control panel is bolted beside each line, and **each line answers only to its own panel.**

*Interaction prompt: [USE PANEL]*

> **PANEL:** RAVENWOOD EMERGENCY MANAGEMENT · BOLLARD SYSTEM · SECTOR 4 · **RAISED** ·
> AUTHORIZATION REQUIRED

> **JIM:** *"Keyed. Somebody put these up from a desk."*

*Design note on the west line. It is the one the player will remember, because it is the only
barrier pointing somewhere he can see: Cedar runs west out of downtown toward the Police Station,
and from this corner the road is visible most of the way. He is not being funnelled down a
corridor he never noticed — he is being turned around at a road he can see the length of.*

*Player control — one corridor: east along Cedar, north up Raven. On return visits each line is
lowered at its own panel, so the city opens junction by junction rather than all at once.*

---

## SCENE 3 — RAVEN STREET

Jim turns north up Raven. Park railings the length of the block on his left, and the gutter
running north with him.

Partway up: movement between two parked cars ahead. A man — was a man — comes out into the road
sideways, one shoulder leading, the head not tracking with the body. It gets most of the way
across before it registers him, and stops.

*The game's first confirmed on-screen standard shambler — see [`CANON.md`](../CANON.md). At this
camera the read is entirely in the walk cycle: the silhouette has to be wrong from above, before
the player is close enough for anything else to be legible.*

*The player's options:*

- **[AVOID]** — the far side of the parked cars, and the rain does the rest.
- **[ENGAGE]** — combat. A standard shambler, alone, and survivable alone.

*Either way, north. The game does not comment on which was chosen.*

### The robe

The trail does not go to the park gate.

Twenty feet short of it, it leaves the gutter, crosses the verge, and ends in the low hedge along
the outside of the railings — where there is a pale shape in the dark of the hedge, big enough to
read from the path.

Hotel-issue. Cream, gone grey and heavy with the rain. Torn open down one side. Nothing in it.

*Interaction prompt: [EXAMINE]*

Jim goes down on one knee beside it and does not touch it.

> **JIM:** *"Cindy."*

*No second line. He stays down a beat past what the rain gives him any reason for, then stands and
goes on to the gate.*

*No body, no shoes, and the trail does not come out the far side of the hedge or go back to the
road. All of that is in the room — the hedge line is clean in both directions and the player can
see it from where Jim is kneeling. Nothing has to be narrated about it.*

> *Design/story note: this does NOT resolve Cindy Sweets' fate — see [`CANON.md`](../CANON.md) and
> [`STORY_NOTES.md`](../STORY_NOTES.md), where it stays open. Escalation, not resolution. The robe
> reads as hers on sight — hotel-issue, matching her Chapter 1 Scene 29 abduction and her Room 106
> characterization — and nothing in the scene says dead, alive, or turned.*

---

## SCENE 4 — MEMORIAL PARK — SOUTH GATE

The south gate stands open. Iron, folded back against its post and rusted into that position long
before tonight — it has not been closed in years.

The arch over it is cut stone. The lettering across it has weathered down to shadow:
**MEMORIAL PARK · EST. 1891.**

Jim goes through.

*SFX: the city thins out within a few steps — the siren drops away, the rain changes note from
asphalt to stone and leaf litter, wind moves in mature trees overhead. The quiet is not relief. It
is a different volume of the same night.*

Inside, the ground opens out. Path lights are still up on emergency power — amber, spaced wide,
most of them dead — and three paths run off into the dark from the gate. The lit ones go north and
curve out of sight behind the treeline.

He cannot see the far side of the park from here, and nothing tells him yet what the paths are
going to.

> *Design note: the Founders Memorial is NOT visible on arrival. The old draft had its silhouette
> through the trees from the gate, which this camera cannot do — at three-quarter top-down with
> the view this close, anything past the next treeline is off screen. The statue is learned about
> from the park map on the guardhouse corkboard (Scene 10) and then walked to, which is better
> anyway: the player is told the park has a centre before being shown it.*

---

## SCENE 5 — INSIDE THE PARK

*Player control.*

The park is not wrecked. That is the thing about it. The street outside is cars left open and a
handbag emptied across the road; in here a coffee cup has gone over on a bench and nobody picked
it up, and an umbrella is lying on the grass where the wind put it. Everything else is where the
groundskeeper left it. It reads, from above, as a place that was simply walked out of.

Railings all the way round, iron, head height. Paths. Mature trees. A low brick guardhouse just
inside the south gate with its light on. Benches. Beds. Somewhere north, past the treeline, the
paths converge on something the player cannot see yet.

Four shapes are moving in it.

---

## SCENE 6 — CLEARING THE PARK

Total infected in the park on arrival: **FOUR.** Three in the open, one shut in.

- One on the west path, walking the fence line end to end, turning at each end. It has been doing
  this a while.
- One crouched over something beside an overturned bench on the central path, back to the gate.
- One under the big oak northeast of the guardhouse, standing still, facing the tree.
- One **inside the guardhouse**, which the player does not see.

*Handle them in any order. No reinforcements and nothing comes in from outside: the railings are
intact and the other three gates are chained. The park is a fixed problem with a known number of
pieces in it — the first time since the hotel that Jim can count what he is dealing with, and that
is what later makes it the safe room.*

### The guardhouse

The window is lit and the door is shut. Nothing is visible through the glass from out here — at
this angle the player sees the roof and a lit window, and that is all.

*Interaction prompt: [OPEN DOOR]*

It is on him before the door finishes swinging. One room, a desk in the middle of it, no space to
back up and nowhere to circle. Whatever the player has been doing in the open does not work here.

*Design note: the first forced close-quarters fight of the chapter, and deliberately in the one
building the player has been told is safe. The room is roughly three by four metres with a desk
in it — the fight is about the furniture, not the enemy.*

Afterwards Jim pulls the door shut behind him and stands with his back against it until the
breathing settles. No line.

---

## SCENE 7 — THE OTHER THREE GATES

The park has a gate on each side. Jim came in the south one. The player can walk the railings to
the other three and should be encouraged to — each is a clear sightline out at a part of the city
he cannot get to yet.

| Gate | Looks out on |
|---|---|
| **North** | Memorial Circle, and Raven Street running on north toward Birch and the Monastery road |
| **East** | The Circle and Main Street east — the Hospital and Academy roads are somewhere down there |
| **West** | The Circle and Main Street west, toward the Refinery road |

*Interaction prompt at each: [EXAMINE GATE]*

Each one is chained shut, and the chain and padlock are on the **street side** of the bars — a
foot past the railings, in plain view, out of reach. No lock to pick and nothing to cut. Somebody
closed these from outside and walked away.

> **JIM:** *"Locked from the street. All three."*

*One line, at whichever gate the player reaches first; the other two are silent. This is the beat
that sets the chapter's shape — the park is the centre of the city and every way out of it except
the one he came in by was shut by somebody else. He is not locked in. He is being kept to a route.*

*Design note: this is the whole reason the locks are on the far side. **Each of these three opens
permanently the first time Jim reaches its street side**, and he can only do that by leaving by
the south gate, crossing a piece of the city, and coming back at it from behind. After that it is
a two-way shortcut for the rest of the game, and the park stops being a place he walks to and
becomes the place he walks through.*

*Two systems, and they do different jobs. The **bollards** are the city's locks — municipal, keyed,
and opened at a panel with the keycard, one junction at a time. The **gates** are nobody's locks:
a chain somebody put on from the street and left. The keycard does nothing to them. They open
because Jim got round to the other side, which is the only way any of them ever opens.*

*The three do not open the same way. **East** opens by being reached, and teaches the rule for
free. **West** opens with the groundskeeper's keys, which are on the counter in Pearl's Diner
along with the man who chained all three gates and never came back. **North** is a combination
padlock and the number is in the Parks office at City Hall. See
[`Locations/Ravenwood_City_Blueprint.md`](../Locations/Ravenwood_City_Blueprint.md) → "The three
gate routes".*

---

## SCENE 8 — SECURING THE SOUTH GATE

*Interaction prompt (south gate, after the park is clear): [SECURE GATE]*

A sliding bolt on the inside of the frame, stiff with rust and disuse. Jim drives it home with the
heel of his hand. **CLUNK.**

*Jim can draw it back and go out whenever he likes. Nothing is coming in without force. This is
the moment Memorial Park becomes the permanent safe hub, and it is the player who does it rather
than a cutscene — the one thing in the chapter he closes behind himself.*

---

## SCENE 9 — THE GUARDHOUSE

![Guardhouse Interior — room concept](../Assets/Reference/memorial_park_guardhouse_concept.png)

*AI-generated room concept, for visual reference — see [`Locations/Memorial_Park.md`](../Locations/Memorial_Park.md) for the full room writeup.*

One room, barely enough for two people standing.

- a scarred wooden desk, a swivel chair, a two-drawer filing cabinet
- a wall-mounted **VERN terminal**, screen dark
- a metal **inventory chest** bolted to the floor beside the desk
- a **corkboard** over the desk, layered with paper
- a window onto the south gate and the street
- a battery lantern on the desk, still burning, and nearly out
- a **keycard** on the desk beside it

*The lantern is the detail that matters. It is a battery unit left running, and it is down to the
last of itself — so somebody was in this room recently enough that it has not died yet, and did
not turn it off on their way out. Nothing says what happened to them. Build the room so the
lantern is the brightest thing in it.*

### The keycard

*Interaction prompt: [TAKE KEYCARD]*

*ITEM ACQUIRED: BOLLARD OVERRIDE KEYCARD*

*No line. He has read the panels already and he knows exactly what this is; the player does too.
Examining it in the inventory shows the face of the card in full — orange and white, the Ravenwood
Emergency Management seal, and under it:* **STREET INFRASTRUCTURE OVERRIDE / SECTOR 4 — MEMORIAL
PARK PERIMETER.** *The item view is the right place for it, being one of the two things this
camera can show at full size.*

### The street map

Pinned to the corkboard, a municipal street map of Ravenwood — the kind printed for a visitor
board, folded wrong and pinned through the fold.

*Interaction prompt: [TAKE MAP]*

*ITEM ACQUIRED: RAVENWOOD STREET MAP*

**This is the item that turns on the town view of the in-game map.** Before it, the map screen
knows the hotel and the ground Jim has walked; after it, the whole street grid is drawn — every
street named, the park, the districts — with what he has actually walked inked in over the top of
it. The city he has not seen is on there from this moment, as a thing printed by the council, and
the game never has to explain how he knows the layout.

> **JIM:** *"Okay. That's the whole town."*

*His one line in the guardhouse, and it is the chapter's first look forward rather than back.*

---

## SCENE 9A — VERN TERMINAL

*Interaction prompt: [ACTIVATE VERN]*

> **VERN:** VANGUARD EMERGENCY RESPONSE NODE · MEMORIAL PARK — TERMINAL 02 · RAVENWOOD MUNICIPAL
> NETWORK · DEADLOCK PROTOCOL: ACTIVE · EXTERNAL COMMUNICATIONS: OFFLINE · LOCAL NETWORK: PARTIAL

*Save unlocked. The inventory chest unlocks with it.*

> **JIM:** *"Terminal 02."*

*He says the number, not the rest of it, and the game does not explain why. He has spent his
working life on networks: a node numbered 02 is a node with a 01 somewhere, and "local network:
partial" means the rest of them are still out there answering. Nobody tells the player this. The
line is there to be understood later.*

---

## SCENE 10 — CORKBOARD DOCUMENTS

The corkboard above the desk holds several items. The player may examine them individually.

### Document 1 — Park Maintenance Schedule

*Interaction prompt: [READ SCHEDULE]*

A printed weekly maintenance schedule — filled in by hand in several places. Routine entries:

> MON — Path lights west side. Check fountain pump.
>
> TUE — Fence inspection north and east.
>
> WED — Groundskeeping — central lawn.
>
> THU — Gate mechanism lubrication — all four.
>
> FRI — Generator fuel check. General cleanup.

Nothing unusual. Jim glances at it briefly and moves on.

### Document 2 — Park Map

*Interaction prompt: [EXAMINE MAP]*

A laminated park map — the kind sold in the small rack near the entrance. **RAVENWOOD MEMORIAL
PARK.** Marked on the map: central monument (labeled FOUNDERS MEMORIAL); four gate locations
(North/South/East/West); guardhouse (labeled PARK SECURITY); walking paths; central fountain;
bench areas; public restrooms (east side).

Jim studies the map. The four gates are clearly marked. The monument sits precisely at the
geographic center of the park.

*MAP ADDED TO INVENTORY.*

### Document 3 — Handwritten Note, Page 1

*Interaction prompt: [READ NOTE]*

A handwritten note — two pages — pinned separately. The handwriting is uneven. An older person's
hand. Someone who spent a lot of time alone with their thoughts.

> Been the groundskeeper here going on nineteen years.
>
> Know every inch of this park.
>
> Know the fountain pump makes a grinding noise in cold weather.
>
> Know the north gate sticks unless you lift it slightly when you turn the key.
>
> Know the big oak near the east path lost a branch in the storm of '09 and never quite grew back
> right.
>
> But I have never understood that statue.
>
> She's been here longer than me. Longer than anyone I've asked.
>
> The plaque she's holding — the five slots cut into it — nobody I've ever spoken to knows what
> goes in them.
>
> Parks department says it's decorative.
>
> I don't believe that.
>
> Something that precise isn't decorative.
>
> Those slots were made to hold something specific.
>
> You can see it in the tolerances — the way the edges are machined.
>
> Whatever fits in there was made at the same time as the plaque.
>
> Made together. Meant to go together.

Jim lowers the first page. Picks up the second.

### Document 3 — Handwritten Note, Page 2

> Mentioned it to a visitor once — a man who said he was a historian from the university over in
> Harlan.
>
> He got very quiet when I described the slots.
>
> Asked me if I'd ever seen anything like them anywhere else in town.
>
> I said I didn't think so.
>
> He said —
>
> "Look at the police station. The old building. Not the annex — the original 1887 structure.
> There's something on the wall inside the main hall that you might find interesting."
>
> Never got his name.
>
> Never saw him again after that afternoon.
>
> Always meant to go look.
>
> Never did.
>
> Nineteen years.
>
> Should've gone and looked.

Jim sets the note down on the desk. Stares at it for a moment, then folds the park map into his
pocket.

He looks at the park map still in his hand. The south gate. The street beyond. The direction of
the city.

---

## SCENE 11 — INVENTORY CHEST

*Interaction prompt: [OPEN CHEST]*

The heavy chest opens smoothly on well-oiled hinges. Currently empty. Available for item storage
throughout the game.

> **JIM:** *"At least something in this town works."*

---

## SCENE 12 — APPROACH TO THE FOUNDERS MEMORIAL

After securing the park and reading the guardhouse notes: Jim steps back out into the rain. The
park is quiet now. Only the sound of rain on stone pathways, wind through the trees, distant
thunder over the ridge, and the low hum of the remaining path lights.

Jim moves along the central walking path toward the monument. The amber path lights guide him
forward through the dark. The statue becomes more visible with each step. First: the silhouette. A
female figure rising above the treeline — larger than expected — dark against the storm sky. Then:
details emerge through the rain.

---

## SCENE 13 — THE STATUE

![The Founders Memorial — room concept](../Assets/Reference/memorial_park_founders_memorial_concept.png)

*AI-generated room concept, for visual reference — see [`Locations/Memorial_Park.md`](../Locations/Memorial_Park.md) for the full room writeup.*

Jim stops at the edge of the water basin surrounding the monument. He looks up at her. The statue
stands approximately ten feet tall on a wide stone base. Dark bronze. Weathered with age — green
oxidation along the shoulders and crown.

Her posture is civic. Deliberate. Not religious. Not military. The posture of someone who built
something and knew it would last. Her left arm extends outward slightly — open-handed — as if
presenting something to whoever approaches. Her right arm holds the plaque against her side —
angled outward — facing the approach path. Her expression is neutral. Forward-facing. Calm in the
way that old things are calm — not because nothing is wrong — but because they have seen worse.
Rain runs down her face in thin rivulets.

At her base: the water basin is full to the brim from the storm. Dark water reflects lightning
overhead. Jim stares up at her for a long moment.

> **JIM:** *"Who were you?"*

He lowers his eyes to the plaque.

---

## SCENE 14 — THE PLAQUE

Jim steps carefully along the narrow stone edge of the basin to reach the plaque directly. It
faces outward toward the approach path. Large. Circular. Dark metal — the same bronze as the
statue herself. A small five-sided pentagon sits at the exact center, a single weathered letter
cast into it — a **"V"**, worn nearly smooth, easy to miss if you're not looking for it. Around
that center hub, five recessed wedge-shaped sockets ring outward like a compass rose, each
precisely machined — beveled edges — an exact trapezoidal cavity, empty and waiting for something
that clearly used to sit there. Not a marking. An absence — like a missing puzzle piece. Currently:
all five are empty.

Around the outer rim of the plaque — cast into the metal in small capital letters — a single line
of text runs the full circumference:

> WHAT WAS DIVIDED SHALL BE WHOLE.
>
> WHAT WAS HIDDEN SHALL BE OPENED.
>
> — THE FOUNDERS OF RAVENWOOD — 1887 —

Jim reads it twice. Then looks at the five empty wedges. His eyes move across them slowly. Each
one has a faint engraving beneath it — small, almost worn away by time and weather, but readable
if you look closely. Jim leans in.

*Interaction prompt: [EXAMINE SLOTS]*

---

## SCENE 15 — THE FIVE SLOTS

Jim examines each wedge in turn. The engravings beneath each one read:

- **Wedge 1 — top (north):** FAITH
- **Wedge 2 — upper right (northeast):** MEDICINE
- **Wedge 3 — lower right (southeast):** KNOWLEDGE
- **Wedge 4 — lower left (southwest):** ORDER
- **Wedge 5 — upper left (northwest):** INDUSTRY

Jim straightens up slowly. He looks at the five words arranged around the empty medallion — and
then at how they're arranged. It isn't random. The wedge at the top faces due north, roughly
toward the hills. The one at the lower left faces southwest. Each wedge on this statue is pointed
the same direction as whatever it's missing.

A beat. He looks at the lower-left wedge — ORDER — and the direction it's facing, then back toward
the guardhouse. Thinks about the note. *Look at the police station. The old building.*

He looks up at the statue's face. The rain runs down her expression unchanged.

> *Design note: this is the game's built-in hint system for the five districts — each empty
> wedge's position on the statue points in the general compass direction of the district its
> emblem belongs to (see [`CANON.md`](../CANON.md) → "The Founders & the Five Crests"). It's read
> directly off the statue, available from the very first visit, not something that unlocks only
> after finding an emblem elsewhere.*

---

## SCENE 16 — THE BASIN

Before leaving: Jim looks down at the water basin surrounding the base. The dark water is deep —
deeper than it looks. The storm has filled it well beyond its normal level. Jim can see the very
top of the stone base beneath the surface — just barely — suggesting the base goes significantly
deeper when the water is drained.

*Interaction prompt: [EXAMINE BASIN]*

He crouches slightly — peering through the dark water at the submerged base. A faint seam is
visible along the stone — the outline of something deliberate in the construction. A door. Or the
suggestion of one. Jim stands back up.

He looks at the empty slots in the plaque. Then at the city beyond the park fence. The connection
is clear without anyone saying it aloud.

---

## SCENE 17 — DEPARTURE / LOWERING THE BOLLARDS

Jim turns away from the statue. Walks back along the central path toward the guardhouse and the
south gate. The park is quiet behind him. The statue remains at the center of it — patient — the
way something built to last is patient.

Jim reaches the south gate. Looks out through the iron bars at Raven Street beyond. The line
across it still raised. He takes the keycard from his pocket. Looks at it briefly. Then looks east
along the street toward the direction of the city. The dark buildings of Ravenwood stretch away
into the storm. Police lights flash somewhere several blocks away. Something burns faintly further
east — a low orange glow against the rain clouds.

> **JIM:** *"Alright, Ravenwood."*

He turns toward the bollard control panel beside the gate.

*Interaction prompt: [USE KEYCARD]*

> **PANEL DISPLAY:** AUTHORIZATION ACCEPTED / LOWERING BARRIERS

*SFX: heavy mechanical grinding; steel posts descending slowly into the road surface; hydraulic
hiss locking flush with the asphalt.*

Raven opens south to Cedar. Jim steps through the gate onto the street.

*Player control — open world, and the keycard is the thing that opens it. Each remaining bollard
line is lowered at its own panel: Cedar east of Raven, and Cedar west of the hotel — the one
pointing at the Police Station. The city unlocks in the order the player walks it.*

---

## SCENE 18 — DOWNTOWN RAVENWOOD ENTRY

Jim steps into the streets of Ravenwood proper. The storm continues hammering the city. Rain
sheets across empty roads. Traffic lights swing violently overhead on their cables. Some still
cycle through green, yellow, red, as if nothing has happened. Others hang dark and dead. Police
lights flash faintly several blocks north. A car alarm wails somewhere deeper in the city. Smoke
rises from a building two streets east.

The scale of what has happened to Ravenwood becomes immediately visible. This is no longer just
the hotel. This is an entire city.

---

## SCENE 19 — PEARL'S DINER

![Pearl's Diner — room concept](../Assets/Reference/downtown_pearls_diner_concept.png)

*AI-generated room concept, for visual reference — see [`Locations/Downtown_Ravenwood.md`](../Locations/Downtown_Ravenwood.md) for the full room writeup.*

Pearl's Diner sits on the corner of Main Street and Heron Street. A classic roadside diner.
Neon sign still buzzing faintly overhead: **PEARL'S — OPEN 24 HOURS.**

The front windows are partially shattered. Rain blows through the broken glass onto the
checkerboard floor inside. The door hangs open. Jim steps inside. The diner is empty but feels
recently abandoned. Coffee cups still sit on the counter. A half eaten plate of food sits at the
far booth. A ceiling fan rotates slowly overhead. The kitchen beyond the service window is dark.

Environmental details: a jukebox in the corner still cycling through songs quietly; menu boards
above the counter with daily specials still posted; a tip jar beside the register — still full;
personal photographs pinned beside the kitchen window — staff photos; a handwritten note taped to
the register.

*Interaction prompt: [READ NOTE]*

> "If anyone comes in — food is in the back. Help yourself. We went to find the Hargrove family on
> Willow Street. God help us all. — Pearl"

Jim lowers the note slowly. The jukebox quietly moves to the next song.

*Available supplies: food items; a Medkit behind the counter; a flashlight in the lost-and-found
box beneath the register.*

---

## SCENE 20 — RAVENWOOD PHARMACY (SECONDARY, OPTIONAL)

![Ravenwood Pharmacy — room concept](../Assets/Reference/downtown_pharmacy_concept.png)

> AI-generated room concept (2026-08-14), matching the elevated 3/4 top-down perspective and
> diamond-tiled floor established by
> [`Assets/Reference/police_station_bullpen_concept.png`](../Assets/Reference/police_station_bullpen_concept.png).

A small independent pharmacy half a block off Main Street, wedged between a shuttered barbershop
and an insurance office. The security gate over the front window is down but bent outward at one
corner — pried, not broken through from outside.

*Interaction prompt: [SQUEEZE THROUGH GATE]*

Inside: aisles of ordinary retail stock, mostly untouched. The pharmacy counter at the back is a
different story — the pass-through window boarded from the inside with a shelving unit.

### Optional — Marcus Feld

*Interaction prompt: [KNOCK ON COUNTER]*

A long pause. Then the shelving unit shifts an inch.

> **MARCUS:** *"If you're here for pills, I don't have the kind that'll help you tonight."*
>
> **JIM:** *"Not here for pills. You okay in there?"*
>
> **MARCUS:** *"Define okay."*

He pulls the shelving back enough to see out — **Marcus Feld**, the pharmacist, reading glasses
still on, a box cutter in one hand more out of habit than intent.

> **MARCUS:** *"I filled a lot of prescriptions this month I didn't ask questions about. Some
> outfit calling itself a research contractor started buying sedatives and anti-inflammatories in
> bulk, cash, no insurance claim, no patient name on file — just a requisition number. I figured
> somebody's clinic was short-staffed. Didn't think about it past that."*
>
> **JIM:** *"Vanguard?"*
>
> **MARCUS:** *"Never said the name on the form. Didn't have to. Everybody in this town's cashed a
> check with that name on it eventually, one way or another."*

He glances at the boarded pass-through, then back at Jim.

> **MARCUS:** *"I'm not going anywhere. Got enough water and canned stock back here to outlast the
> weather, if not whatever's making the noise outside. But there's a walk-in cooler in the back —
> door's warped shut, I can't force it myself. If there's anything worth having in there, it's
> yours. I just want to know it's not going to waste."*

*Interaction prompt: [LEAVE MARCUS]*

He slides the shelving back into place before Jim's even reached the gate.

> *Design note: Marcus is a one-scene flavor NPC, not a Tier 2/2b conditional survivor — no
> alive/dead branch, no return visit. He stays barricaded in the pharmacy regardless of crest count
> or how much of the city Jim has already cleared.*

### Optional — the walk-in cooler

*Interaction prompt: [FORCE COOLER DOOR]*

The door gives with some effort. Refrigerated medication, mostly ordinary — insulin, vaccines gone
past any useful shelf life. Behind a rack near the back: a sealed requisition log, the one Marcus
mentioned, itemizing three months of unmarked bulk orders against a single recurring account
number — the same number, Jim realizes, that appears on a purchase order he's already seen at
Steelgate Refinery.

*ITEM AVAILABLE (optional): MEDKIT x2.*

---

## SCENE 21 — RAVENWOOD PUBLIC LIBRARY

![Ravenwood Public Library — room concept](../Assets/Reference/downtown_public_library_concept.png)

*AI-generated room concept, for visual reference — see [`Locations/Downtown_Ravenwood.md`](../Locations/Downtown_Ravenwood.md) for the full room writeup.*

The Ravenwood Public Library sits mid-block on Chestnut Street. A civic building from the 1930s.
Stone steps leading up to heavy wooden doors. One door hangs partially open. Inside: the library is
dark except for emergency lighting near the exits. Tall shelves cast long shadows across the
reading room floor. Rain drums against the high windows overhead. The building feels enormous and
hollow.

Environmental details: reading tables overturned near the entrance; books scattered across the
floor; a librarian's cart abandoned mid-aisle; emergency exit signs casting red light across the
stacks; a children's reading corner near the east wall — small chairs overturned, picture books
scattered across the floor.

The reference section at the rear contains local history documents, Ravenwood founding records,
geological surveys of the surrounding mountain region, and archived newspaper editions.

*Interaction prompt: [EXAMINE GEOLOGICAL SURVEY]*

A large survey map of the Ravenwood mountain region sits open on the reference desk. Someone has
been here recently. Several sections of the underground tunnel system beneath the mountain have
been circled in red pen. Handwritten notes fill the margins. The handwriting is precise. Clinical.
The notes reference **Black Vein** by name. Jim stares at the map for a long moment, saying nothing.

*Interaction prompt: [EXAMINE NEWSPAPER ARCHIVE]*

A bound volume of the *Ravenwood Gazette* sits open nearby. The most recent edition visible is
dated three weeks before the outbreak. Headline: **STEELGATE REFINERY ANNOUNCES TEMPORARY
CLOSURE / MANAGEMENT CITES ROUTINE MAINTENANCE.** A smaller article below the fold: **UNUSUAL
ANIMAL DEATHS REPORTED NEAR NORTH RIDGE / WILDLIFE OFFICIALS INVESTIGATING.**

Jim reads both articles slowly. Sets the volume down.

---

## SCENE 22 — RIVERSIDE APARTMENTS (SECONDARY, OPTIONAL)

![Riverside Apartments — room concept](../Assets/Reference/downtown_riverside_apartments_concept.png)

> AI-generated room concept (2026-08-14), matching the elevated 3/4 top-down perspective and
> diamond-tiled floor established by
> [`Assets/Reference/police_station_bullpen_concept.png`](../Assets/Reference/police_station_bullpen_concept.png).

A three-story brick apartment building on the way to City Hall — the first ordinary residential
building Jim's been inside since the hotel. A row of mailboxes in the entryway, half hanging open.
The stairwell lights are dead; emergency lighting only.

*Interaction prompt: [EXPLORE HALLWAY]*

Most doors are shut. A few stand open onto ordinary, undisturbed apartments — a kitchen table set
for a dinner nobody sat down to, a television still looping the Emergency Alert tone to an empty
living room.

### Optional — Apartment 2B

*Interaction prompt: [SEARCH APARTMENT 2B]*

A door ajar. Inside: a birthday banner still strung across the living room, half-collapsed. A
cordless phone lies off the hook on the carpet, dial tone long since given up.

*Interaction prompt: [EXAMINE PHONE TABLE]*

A notepad beside the phone, several calls logged in a hurried hand: *"Mom — no answer." "Dana's
cell — no answer." "911 — busy." "911 — busy."* The last line trails into a scrawl that isn't
words anymore.

Jim sets the notepad down without a word.

### Optional — the building superintendent's office

*Interaction prompt: [SEARCH SUPERINTENDENT'S OFFICE]*

A ring of master keys hangs behind an unmanned desk — every apartment in the building, labeled by
unit. A logbook nearby tracks routine maintenance requests; the last several entries aren't about
maintenance at all: *"3F reported banging from the Hendersons' unit. Building manager unreachable.
Advised tenant to call police."* No further entries.

*Interaction prompt: [TAKE MASTER KEYS]*

*ITEM ACQUIRED: BUILDING MASTER KEYS.*

### Optional — Apartment 3F, the Hendersons'

*Interaction prompt: [UNLOCK 3F]*

The master keys turn easily. Beyond the door: overturned furniture, and confirmation of exactly
what the maintenance log was too polite to write down outright.

*Combat: 1–2 Shamblers (residential clothing) — the building's only hostile encounter.*

Once it's clear, a family photo on the mantle is the only thing left standing upright in the room.

*ITEM AVAILABLE (optional): MEDKIT, HANDGUN AMMUNITION.*

> *Design note: Riverside Apartments is a pure environmental/lore secondary location — no NPC, no
> crest-relevant item, no connection to any of the five districts' critical paths. Its purpose is
> atmosphere: unlike the five districts' institutional horror, this is the outbreak happening to
> ordinary residential Ravenwood, the part of the city none of the five crest locations ever show
> directly.*

---

## SCENE 23 — CITY HALL

![City Hall — room concept](../Assets/Reference/downtown_city_hall_concept.png)

*AI-generated room concept, for visual reference — see [`Locations/Downtown_Ravenwood.md`](../Locations/Downtown_Ravenwood.md) for the full room writeup.*

Ravenwood City Hall dominates the north end of the downtown plaza. A large civic building with
stone columns and wide stone steps leading to the main entrance. An American flag still flies from
the rooftop flagpole, whipping violently in the storm.

The main entrance doors have been barricaded from the inside — furniture visible through the
lobby windows piled against the doors. Someone barricaded themselves in here. A side maintenance
entrance on the building's east face remains accessible.

Inside: emergency lighting casts pale yellow light across government corridors. The building
feels abandoned but recently occupied. Environmental details: overturned office furniture;
scattered documents across hallway floors; a mayor's office on the second floor (door locked, key
required); a municipal emergency operations room in the basement (partially active on backup
power); a city council chamber on the main floor (chairs overturned, a podium knocked sideways).

The emergency operations room in the basement contains active radio equipment still broadcasting
intermittently; a city emergency response timeline documenting the official government response
hour by hour (it ends abruptly); a whiteboard with a hand-drawn map of Ravenwood — evacuation
routes marked in red, all crossed out one by one; and a personal recorder left on the desk.

*Interaction prompt: [PLAY RECORDER]*

> **AUDIO LOG — ENTRY 1:** *"This is Deputy Administrator Carl Hess. Time is approximately 11 PM.
> We are receiving reports of a public health emergency originating from the northeast district.
> State authorities have been contacted. Quarantine protocols are being discussed."*
>
> **AUDIO LOG — ENTRY 2:** *"It's moving faster than anything in the protocols covers. We've lost
> contact with the northeast substation. The governor's office is not responding."*
>
> **AUDIO LOG — ENTRY 3:** *"Deadlock Protocol has been authorized. God help anyone still out
> there."*

The recorder clicks off. Jim sets it down slowly.

---

**END OF WRITTEN MATERIAL FOR DOWNTOWN / MEMORIAL PARK**

*Once City Hall is explored, Jim is free to head into any of the five open-order districts, each
with its own standalone script file restarting its own Scene 1 count:*

- [`Chapter_2_Police_Station.md`](Chapter_2_Police_Station.md) — Southwest District / Authority
  Crest, including the optional Vanguard sub-plot.
- [`Chapter_2_Hospital.md`](Chapter_2_Hospital.md) — Northeast District / Medical Crest.
- [`Chapter_2_Foundry.md`](Chapter_2_Foundry.md) — Northwest District / Industry Crest.
- [`Chapter_2_Academy.md`](Chapter_2_Academy.md) — Southeast District / Knowledge Crest.
- [`Chapter_2_Monastery.md`](Chapter_2_Monastery.md) — North District / Faith Crest.
