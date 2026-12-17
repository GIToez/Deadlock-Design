# Deadlock Protocol — Canon

> Only important, established facts that must not be casually changed belong here.
> Keep this document concise. Do not duplicate the entire storyline — see [`MASTER_STORY.md`](MASTER_STORY.md)
> for the full narrative.
>
> If another document contradicts this file, report the contradiction rather than silently
> changing canon. See "Source Precedence" near the end of this file for how conflicts between the
> two source materials are resolved.

## Presentation & Perspective

Deadlock Protocol is a **2.5D top-down survival horror game**. Two concrete implications for
future writing, confirmed by reference screenshots:

- **The camera does not show a wide, cinematic view of a room.** It stays close to the player
  character — in the reference screenshots, roughly half of the Ravenwood Hotel lobby is visible
  at once, not the whole room. Scene descriptions should generally reflect what's near/visible to
  Jim as he moves, not an omniscient wide shot of an entire space, unless a moment is explicitly
  meant to be a wider vista/cutscene beat (e.g. the Overlook Trail scene in Chapter 2, which is
  already written as a deliberate, singular exception).
- **There is no implied 3D camera movement** (pans, dollies, over-the-shoulder shots, etc.).
  Description should read as what's visible from a fixed top-down/isometric perspective near the
  player, not as film-style shot direction.
- This does not mean characters/creatures lack visual detail on-screen — the reference
  screenshots show clearly readable character and creature sprites (clothing, posture, attack
  animation) even at this camera distance — it specifically means **scale of visibility**, not
  detail fidelity, is the thing to watch for in future prose.

See [`README.md`](README.md) → "Presentation & Camera" for the corresponding writing rule, and
[`Assets/`](Assets/README.md) for reference screenshots once uploaded.

## District Main-Location Design Standard

Each of the five districts' **main location** (Police Station, Hospital, Academy, Refinery,
Monastery) is a substantial, interconnected exploration space — explicitly modeled on classic
survival-horror "mansion/police station" density (Resident Evil's Spencer Mansion and RPD are the
direct reference points for *scope and interconnection*, not for the specific mechanic every
district should use), not a short, mostly-linear pass. Concrete implications:

- **Target scope: roughly 2–3 hours of gameplay per main location** — comparable in depth to the
  Ravenwood Hotel (Chapter 1's 46-scene main location), not to the shorter, faster secondary
  locations within the same district.
- **Each district's puzzle mechanic must be distinct — see "Five Puzzle Philosophies," below.** The
  Hotel's repair-and-backtrack puzzle is the **benchmark to differ from**, and each of the five
  crest locations gets its own puzzle philosophy built from something unique to that institution
  (see below). Physical keys are fine as *one ingredient* within a district's mechanic (the Police
  Station's Lockdown Puzzle still uses a few), but no district should be a pure "find the item
  shaped like the lock" hunt end to end.
- **Backtracking across the whole district is still the point, not a flaw.** A main location's
  secondary locations (e.g. the Police Station's Fire Station, Municipal Garage, City Courthouse)
  should stay woven into the same interlocking puzzle, not fully separate optional side content —
  clues/tools found at one building should often be required to progress at another, forcing the
  player to physically walk the district multiple times.
- **A recognizable anchor space or traversal structure the player learns and revisits** — not
  necessarily a central hub that gates several locked points at once. A true hub is the right shape
  where it fits the institution (the Police Station's security console, the Foundry's seized
  casting line, both naturally dominant in their own room). Other districts use a different shape:
  a branching corridor system the player gradually gets swallowed by (the Hospital), a spreading
  complex explored by following an aftermath outward (the Academy), or a vertical progression the
  player spirals through (the Monastery's Chapel → Cloister/Library → Bell Tower → Crypt). What
  must stay true regardless of shape: the player should be able to see, before the end, roughly how
  much of the district is left to solve.
- **The emblem is the meaningful payoff for completing the district's main puzzle, not necessarily
  the literal last object found.** It can't be obtained casually or early — it has to follow from
  actually solving the puzzle philosophy below — but a district can still have genuine, deeper
  optional story content *after* the crest (e.g. the Foundry: solve the Casting Puzzle, get the
  Industry Crest, then choose to continue into the Black Vein Cavern out of curiosity). What would
  violate this rule is handing over the crest before the puzzle is actually solved.
- This standard applies to all five Chapter 2 district main locations, each with a full
  scene-by-scene script matching its own puzzle philosophy below:
  [`Scripts/Chapter_2_Police_Station.md`](Scripts/Chapter_2_Police_Station.md) (Lockdown Puzzle),
  [`Scripts/Chapter_2_Hospital.md`](Scripts/Chapter_2_Hospital.md) (Quarantine Puzzle),
  [`Scripts/Chapter_2_Foundry.md`](Scripts/Chapter_2_Foundry.md) (Casting Puzzle),
  [`Scripts/Chapter_2_Academy.md`](Scripts/Chapter_2_Academy.md) (Archive Puzzle), and
  [`Scripts/Chapter_2_Monastery.md`](Scripts/Chapter_2_Monastery.md) (Bell Tower Puzzle) — each with
  a full room-connectivity blueprint in its own `Locations/` file, matching
  [`Locations/Ravenwood_Hotel.md`](Locations/Ravenwood_Hotel.md)'s existing convention. See
  [`STORY_NOTES.md`](STORY_NOTES.md) for the full restructuring history.

### Five Puzzle Philosophies

Each crest location uses a mechanic built from something unique to that institution, with its own
interaction verb — full design detail for each is in
[`STORY_NOTES.md`](STORY_NOTES.md) → "Five Puzzle Philosophies":

| Location | Puzzle | Verb |
|---|---|---|
| Ravenwood Hotel (benchmark, already built) | Auxiliary power repair-and-backtrack | Repair |
| Police Station | Emergency security lockdown — undo the department's own self-triggered lockdown in the correct sequence | Route / Unlock |
| St. Dymphna Hospital | Negative-pressure quarantine — create safe pressure gradients through sealed isolation zones | Contain |
| Steelgate Refinery | Industrial casting line — operate furnace, crane, and cooling stages to free the crest from a seized mold | Operate |
| Worthy Academy | Ravenwood historical archive — reconstruct the true founding chronology to open a hidden mechanical catch | Understand |
| Our Lady of Solace Monastery | Ancient bell/counterweight mechanism — interpret non-numeric clues into the correct bell-ringing order | Interpret / Activate |

Beyond avoiding repetition, each puzzle also teaches the player something true about Ravenwood
just by being solved: the Hotel teaches exploration, the Police Station teaches how the town was
controlled, the Hospital teaches how Ashen behaves, the Foundry teaches where the problem
physically came from, the Academy teaches Ravenwood's history, and the Monastery teaches that
Ravenwood's connection to what lies underground predates Vanguard.

## Fundamental Premise

Deadlock Protocol follows **Jim Mercer** — retired military (communications/logistics), now a
civilian **telecommunications field engineer** for a regional contractor — traveling alone through
rural Appalachia during a severe storm, headed to a relay site that has been offline for three
days. Flooding and poor visibility force him off Highway 13 into the isolated mountain town of
**Ravenwood**, where he checks into the **Ravenwood Hotel** for what he believes will be a single
overnight stay. The town has already begun collapsing due to an outbreak, and the game escalates
from grounded, slow-burn horror into full quarantine horror over the course of one night.

## Player Starting Equipment

Jim carries a **heavy-duty flashlight** clipped to his belt from the very start of the game — part
of his default loadout as a field engineer's everyday-carry, not something picked up in play.
Established in [`Scripts/Chapter_1_One_Night_Only.md`](Scripts/Chapter_1_One_Night_Only.md)
(Scene 2); [`Scripts/Chapter_2_Ravenwood.md`](Scripts/Chapter_2_Ravenwood.md) (Scene 2) gives him
spare batteries rather than a first flashlight, since he already has his own.

## Origin of the Outbreak

### Black Vein and the Ashen virus — what they are

*(Locked 2026-12-17 by the user.)*

- **Black Vein is an ancient virus, sealed in the rock, and Vanguard found it — they did not make
  it.** It is the dark seams running through the deep cave system under the mountains: the virus
  has been shut in down there, cut off from the surface, since long before there were people to
  catch it.
- **What it does is regenerate.** Living tissue it infects heals far faster than it should —
  wounds close, broken bone comes back harder, injuries that should be fatal aren't.
- **Raw Black Vein is a poor virus by its own standards, which is why it never got out on its
  own.** It barely transmits (it takes direct, heavy exposure — dust, water, an open wound — and
  proximity to an infected person is not enough), it is slow to take hold, and it usually kills
  or burns out in its host before it can go anywhere.
- **Vanguard developed it for military use** — soldiers who recover from wounds that should kill
  them and keep fighting. This work is **Project Ashen**. They bred it for the traits they wanted:
  faster regeneration, works on anyone, takes hold in hours instead of weeks. Making it faster and
  more aggressive inside a body is the same thing as making it far better at spreading, and that
  is how a virus that had been stuck in a cave for millennia became one that can take a town in a
  night.
- **The Ashen virus (the "Ashen strain")** is that engineered version, and it is what infects
  Ravenwood. It is named for the **ash-grey skin** of the infected. The regeneration doesn't stop
  where it should — it keeps "repairing" past the point of being human: the mind goes, and what's
  left is a body that won't stay down.
- **Raw Black Vein and the Ashen strain do not produce the same thing.** Almost everything in
  Ravenwood is Vanguard's clean, fast strain — the grey infected. Heavy *raw* exposure is rarer,
  slower and far worse: the uncontrolled growths and gross physical mutation seen in advanced
  cases, rather than a standard shambler.

**Not yet established** (do not invent): what Black Vein physically is at the microscopic level
and how old it is; exactly which of the Ashen strain's traits were engineered and which were
already there; the precise relationship between raw-exposure mutation tiers and the named creature
classifications below.

### How Ravenwood, Vanguard and the outbreak connect

The collapse of Ravenwood is tied to an outbreak connected to **Vanguard BioSystems** and
**"Project Ashen."** Its source is **Black Vein**, and the infection is the **Ashen virus** (see
above; this replaces the earlier wording that called Black Vein itself "the mutagen/infectious
agent"). Ravenwood and Vanguard
share the same five founders (see "The Founders & the Five Crests" below) — the town was not an
incidental host; it was built by the same people who built Vanguard, and the underground facility
beneath Memorial Park was constructed at the same time as the town itself (1887). 

**Project Ashen did not begin as a weapon; it became one.** The 1887 founders' goal was
*controlled adaptation* — the monastery's documented effects (wounds that close, bone that comes
back harder, survivable mortal injury) without the cognitive collapse that always came with them.
They failed at it for over a century, and the archive beneath Memorial Park is that failure logged
in a steady administrative hand. By the time Vanguard was a company rather than five men, the
failures had been reappraised as the asset: a subject who survives catastrophic injury, feels
nothing, does not stop, and can be produced from any healthy adult in days is a deployable one, if
you stop caring what happens to the person. From roughly the 1968 Steelgate excavation onward the
facility runs two programmes side by side — **ADAPTATION**, the founders' original work, maintained
almost sentimentally, and **DEPLOYMENT**, which is what the money is actually for. The V-CASE
pipeline exists to feed DEPLOYMENT.

**How containment failed, and why that night.** *(Rewritten 2026-12-17 by the user, replacing the
previous "the mountain exhaled" account — see below.)* This happens in **two eras**, and keeping
them apart is what makes the timeline work:

**Era 1 — the 1890s: the discovery, which did *not* cause an outbreak.**

1. **They dug too deep.** Excavation opened the sealed vein face — the point where the deep
   network met open air — and let out something that had been shut in the rock since before
   Ravenwood existed.
2. **Patient zero is the man who dug it open — [ASHEN-00](#ashen-00--patient-zero).** He took the
   worst *raw* Black Vein exposure of anyone, which is why he is not like anything else in either
   game: everything in Ravenwood today is Vanguard's engineered strain, and he is the original.
   Raw exposure at that dose doesn't produce a standard infected — it produced something Vanguard
   kept in containment rather than buried.
3. **And then nothing happened, for over a century.** This is the load-bearing point: **raw Black
   Vein barely transmits** (see "what they are," above). Cutting the vein open infected the man
   standing in it and went no further. The mountain being open is *not* why Ravenwood falls — if
   raw exposure alone could take a town, it would have taken Ravenwood in the 1890s. The intervening
   decades are Vanguard failing to replicate ASHEN-00 and, later, building something that spreads.

**Era 2 — outbreak night: the breach.** What gets out now is the **engineered Ashen strain**,
which did not exist until Project Ashen made it. Every link is Vanguard's:

4. **The storm cut the power**, and the backup didn't hold. **This by itself releases nothing.**
   A power failure fails *locks* — mag-locks, cell doors, restraints, lab doors. The strain is
   sealed in culture tanks and vials and stays sealed. Losing power is what lets something out of
   a cell; it is not what puts a virus in the air.
5. **A deployment unit got out — [ASHEN-D01](#ashen-00--patient-zero).** A weaponised copy, in a
   cell that cannot hold it without power.
6. **D01 wrecked the production floor, and *that* is the release.** The culture tanks and vials of
   engineered strain smashed open, the ventilation torn through, the lines into the water system
   broken. Vanguard's entire stock of Ashen went loose because something with hands put it there.
   **The release is physical damage, not a leak.**
7. **ASHEN-00's capsule held.** His containment is a different class — sealed, mechanical, built
   over a century for the one thing Vanguard could never kill — and it does not fail open when the
   power goes. He is still inside it when the spin-off's squad arrives, which is itself a
   statement about how afraid of him Vanguard is.
8. **The Ashen strain escaped two ways at once**: **airborne**, through the wrecked ventilation,
   and **waterborne**, through flooded lower levels into drains, wells and the town's water
   supply. This is why there is no single infection site and no orderly spread — a large part of
   Ravenwood was exposed within the same few hours of the same night.
9. **The airborne phase is short.** The strain does not survive long in open air once exposed to
   daylight; it lasted the night because the exposure happened at night, in a storm, in enclosed
   spaces. By dawn the air is no longer the danger. **From that point on it transmits by blood and
   bites**, which is the outbreak Jim actually walks into.
10. **Deadlock Protocol is the cover-up**, not a response to an unknown event. Vanguard knew
    exactly what was in the air and water; the town was locked down rather than evacuated.

The same storm that forced Jim off Highway 13 is the storm that cut the facility's power. He
arrived the one night it mattered.

*(Locked 2026-12-02 and substantially revised 2026-12-17; see
[`STORY_NOTES.md`](STORY_NOTES.md) → "Resolved / Superseded Items" for what the 2026-12-02 version
said and why it changed. Full treatment:
[`Locations/Vanguard_Facility.md`](Locations/Vanguard_Facility.md) and
[`Scripts/Chapter_3_What_Was_Hidden.md`](Scripts/Chapter_3_What_Was_Hidden.md).)*

**Black Vein is a natural formation, not something Vanguard manufactured or imported** (see "what
they are," above: the seams in the rock hold the original virus). It runs
through the natural cave system beneath the mountains
around Ravenwood — the 1887 Memorial Park facility was built directly on top of it as the town's
original, oldest access point. A second, later access point was established at
**[Steelgate Refinery](Locations/Foundry_Refinery.md)** starting in **1968**, when Vanguard began
using the working industrial site as long-term cover to excavate toward the same vein network from
a different direction. The two sites are **not physically connected** — Vanguard deliberately
compartmentalized them, so nothing Jim finds/experiences at the Foundry in Chapter 2 provides a
shortcut into Chapter 3's facility, or vice versa. This means Ravenwood's outbreak has two
supporting origin threads rather than one: the original 1887 facility (Chapter 3's reveal) and a
separate, decades-long industrial exploitation/exposure operation at the Foundry (see
[`Locations/Foundry_Refinery.md`](Locations/Foundry_Refinery.md) → "Outbreak Night"), both
converging on the same underlying phenomenon.

**Ravenwood encountered Black Vein's effects generations before either Vanguard access point
existed.** [Our Lady of Solace Monastery](Locations/Monastery.md),
built on the northern ridge around a natural spring and cave system centuries before the modern
town, documented strange occurrences in its own archives — malformed/aggressive animals, unnaturally
rapid wound healing, hardened growths, survivable injuries that should have been fatal — long
before anyone had the scientific language to describe them, recorded instead as religious/folkloric
language ("The Mercy That Should Not Be Asked For," "the stone that mends wrongly"). At some
unrecorded point, the monks deliberately sealed the deepest of those caves and let the practical
memory fade into forbidden-crypt tradition. This makes the Monastery's ridge caves a **third,
much older point of human contact with the same underlying cave system** — distinct from, and
originally unconnected to, both the 1887 Memorial Park facility and the 1968 Foundry excavation.
Vanguard later obtained the monastery's historical archives (see
[`Locations/Monastery.md`](Locations/Monastery.md) → "Outbreak Night") and covertly tunneled from
the Foundry side to bypass the monks' old seal entirely — the only case where two of Ravenwood's
Black Vein sites become physically connected, and only because Vanguard deliberately built that
connection. This doesn't change the 1887/1968 sites' own compartmentalization from each other,
above; it means Vanguard's culpability isn't "made an unforeseeable scientific discovery" but
"found generations of documented warnings, understood them, and proceeded anyway."

## ASHEN-00 — Patient Zero

*(Locked 2026-12-17 by the user.)*

**ASHEN-00 is patient zero: the man who dug open the vein face, and the original from which every
Project Ashen subject after him is a copy.** The designation is the point — he is **00**, and
everything numbered **01** and after is a replication attempt. He took raw Black Vein at a dose no
one else has, did not die of it, and has been held under the facility ever since. He is the thing
ADAPTATION was trying to make, and did make, once, and then spent the rest of its existence
failing to repeat and failing to kill.

**He appears in both games, on the same night.** *Deadlock Protocol: Vanguard* runs
**concurrently with** *Deadlock Protocol* — what is happening at Vanguard's own site while Jim is
in the town:

- **Where the spin-off takes place: the secondary facility.** A separate Vanguard compound
  **just outside Ravenwood**, not the 1887 facility under Memorial Park. It is partly above
  ground — yards, open sky, a landing pad the squad exfils from — over its own lab levels, and
  Vanguard was driving a shaft from it **intended to connect to the Memorial Park facility under
  the town**. ASHEN-00 is held here because this is where the production line is: DEPLOYMENT needs
  the original to grow copies from.
- **In the spin-off**, the squad's main quest ends with ASHEN-00 waking in the containment capsule
  and breaking out. He is a full boss fight and the squad **does put him down** — and then he gets
  back up. He regenerates. "Defeating" him buys the squad their exfil; it does not kill him, and
  nothing they carry can.
- **He goes back to the vein face.** Out of the secondary facility and toward the oldest point of
  contact, under Memorial Park.
- **In the horror game**, Jim reaches that facility in Chapter 3 and **finishes him off.** This is
  the final boss of *Deadlock Protocol*.

He cannot simply be killed by ordinary means — he takes every wound inflicted on him and closes
it. The intended realisation in Chapter 3 is not "I need the right weapon" but **"this cannot be
killed, and that is what the purge is for."**

**What a hundred and thirty years did to him.** *(Locked 2026-12-17 by the user.)* ASHEN-00 did
not spend that time sitting in a cell. **He is the experiment, continuously, and always has been.**
Every iteration of Project Ashen was worked out on him: dosed, opened up, sampled, injured on
purpose and watched while it closed. He is both the subject and the source — the strain was
developed *out of* him as much as tested *on* him, and the D-series is grown from his stock.
Consequences:

- **He is not a man any more, and he is not one mutation either.** The change is cumulative:
  a hundred and thirty years of being altered, each round leaving something behind. Whatever he
  is now, it is layered — Vanguard's work grown into and over itself, including the hardware
  (ports, anchors, restraint points) that a century of procedures left in him.
- **His regeneration is the most developed thing about him**, because it has been stressed,
  measured and pushed harder than any tissue has ever been. This is why nothing the player carries
  can finish him, and why the purge exists.
- **They have been trying to kill him for most of that time, too** — ADAPTATION's failure to
  repeat him is also a failure to end him.
- **Whether he has been aware for any of it** is deliberately open, and should stay open. It is
  the single most horrifying question the facility raises, and it is worse unanswered.

**Naming and the copies.** Designations after 00 are copies grown from him, not independent
discoveries:
- **ASHEN-01** and subsequent ADAPTATION subjects — the founders' and Vanguard's attempts to
  reproduce what 00 is. *(Note: the Chapter 3 "sixth stone cell" boss was previously written as
  ASHEN-01, "The Mercy," the founders' first subject admitted 1891. That role is now ASHEN-00's.
  Whether ASHEN-01 still exists as a separate, lesser copy — and whether the monastery's "Mercy"
  name attaches to 00 — is open; see [`STORY_NOTES.md`](STORY_NOTES.md).)*
- **ASHEN-D01** (DEPLOYMENT unit 01) and the D-series — the weaponised production line grown from
  00's stock. This is what DEPLOYMENT is actually producing. **D01 is the one that got out on
  outbreak night** and tore the production floor apart (see the breach chain above), so it is
  loose at the secondary facility for the whole of the spin-off: it appears there as a boss in its
  own right, still dragging the containment rig it was strapped into.

**Not yet established** (do not invent): his name; the year he dug the face open and the year he
was first contained; what exactly wakes him in the spin-off's capsule sequence; what he looks
like; whether ASHEN-01 survives as a separate creature; the secondary facility's name, its date,
and whether the connecting shaft was ever finished.

**Open conflict to resolve (do not silently fix):** the secondary facility is a *third* Vanguard
site, alongside the 1887 Memorial Park facility and the 1968 Steelgate excavation. Existing canon
(below) states the Memorial Park and Steelgate sites are deliberately **not** physically
connected, and frames the outbreak as having two origin threads. A third site driving a shaft
toward Memorial Park needs reconciling with that compartmentalization — and with which site's
breach put the strain into the town's air and water. See
[`STORY_NOTES.md`](STORY_NOTES.md).

## Major Character Relationships

- [Jim Mercer](Characters/Jim_Mercer.md) is married/partnered to
  **[Sarah Mercer](Characters/Sarah_Mercer.md)** ("love you" is exchanged on both sides of
  every call). Sarah is off-site for the events of the game, reachable only by phone during the
  drive and at the hotel parking lot — after that, **Deadlock Protocol cuts all external
  communication in and out of Ravenwood**, and there is no contact between them for the rest of
  the game. The whole game takes place over one night; Sarah is asleep for most of it, unaware.
  **She is also Jim's entire reason for continuing** — see
  [`Characters/Jim_Mercer.md`](Characters/Jim_Mercer.md) → "Why He Keeps Going," which constrains
  how the ending is allowed to work.
- **No contact becomes no *exchange*** (amended 2026-12-02). Nothing Jim sends during the night
  reaches her, and nothing reaches him in return, with one exception: a single ordinary message
  Sarah sent before she went to sleep — a goodnight, hours stale — which was stuck in the network
  when Deadlock cut the town and is delivered the moment Jim connects to Vanguard's uplink in
  Chapter 3. He reads it before he writes his own, which means his last message is an answer to a
  goodnight rather than a final transmission. It is the only thing he receives all night.
- **The unsent messages are pending, not lost, and they all deliver at the end.** When the uplink
  carries his final message out it also flushes the queue, so Sarah receives the entire night at
  once, in order, timestamped hours old — every failed attempt the player watched, ending on the
  one telling her not to come. She is reading history and knows it. This is the Epilogue's engine.
- **No dream sequences or flashbacks anywhere in the game** (decided 2026-12-02). Sarah is carried
  by the texts, the photo, and the Chapter 1 phone calls.
- **Jim tries to text Sarah all night and none of them send.** Deadlock Protocol cut the town's
  service before he woke, so every attempt fails the same way and joins a stack of unsent
  messages on his phone, readable at any time. The first is written from the edge of the bed in
  Room 104 before he sleeps. They are the only continuous thread of her presence in the game.
- Late in the game, **inside** the underground facility (Chapter 3) and **after** the screening
  arch has told him he is exposed, Jim reaches Vanguard's own hardened uplink — the one line
  Deadlock never cut, because Deadlock is Vanguard's — and sends **one outbound message** to
  Sarah. One-sided, no delivery confirmation, he doesn't know if it gets through. He sends it
  anyway. It is the only message of the entire night that leaves Ravenwood, and it is the one
  telling her not to come.
  *(Amended 2026-12-02. This line previously read "before descending into the underground
  facility," which conflicted with `MASTER_STORY.md` and with `Characters/Jim_Mercer.md`'s own
  two statements. Resolved in favour of underground-and-after: a surface send raises "why not
  earlier" against the comms blackout, and the message means something categorically different
  once he knows what he is carrying.)*
- Sarah arrives in Ravenwood days later, looking for Jim — this is the game's **Epilogue** and a
  sequel hook (the intended sequel would be played from Sarah's perspective).

## Major Story Structure

The story is told in three chapters plus an epilogue:

1. **Chapter 1 — One Night Only.** The Ravenwood Hotel. Opens on Highway 13; closes on Jim
   stepping through the hotel's north courtyard gate onto the street.
2. **Chapter 2 — Ravenwood.** The city. Jim follows the trail from the courtyard gate east along
   Cedar and north up Raven into Memorial Park (the permanent
   safe hub), then explores five open-order districts recovering five founders' emblems. Closes
   on all five emblems being returned to the Founders Memorial statue, the water basin draining,
   and a hidden staircase being revealed.
3. **Chapter 3 — What Was Hidden.** The underground Vanguard facility beneath Memorial Park.
   Project Ashen and Black Vein are revealed. Jim sends his one message to Sarah before the
   finale. The facility is destroyed (or partially destroyed). **Jim's fate is left deliberately
   ambiguous.**
4. **Epilogue — One More Night.** Sarah arrives at the outskirts of Ravenwood days later, looking
   for Jim, and goes through the quarantine perimeter anyway. No resolution of Jim's fate — a
   clean hook for a sequel starring Sarah.

See [`MASTER_STORY.md`](MASTER_STORY.md) for the full progression and [`Locations/Ravenwood_Hotel.md`](Locations/Ravenwood_Hotel.md) for complete
hotel-chapter detail.

## The Founders & the Five Crests

- **[Memorial Park](Locations/Memorial_Park.md)** (est. 1891 per its own archway; the central
  Founders Memorial statue is dated 1887 — an intentionally minor, unreconciled date gap between
  the statue and the park's formal establishment; see [`STORY_NOTES.md`](STORY_NOTES.md) if it ever
  needs resolving) is Ravenwood's central hub, reached a block north and a block east of the
  [Ravenwood Hotel](Locations/Ravenwood_Hotel.md).
- At its center stands the **Founders Memorial**: a ~10-foot bronze female civic statue holding a
  large circular medallion-plaque, divided into a small central **five-sided pentagon hub**
  surrounded by **five trapezoidal wedge-shaped recesses** arranged like a compass rose (one wedge
  sits due north/top, the rest spaced evenly around it at the other four confirmed directions).
  Inscription: *"WHAT WAS DIVIDED SHALL BE WHOLE. WHAT WAS HIDDEN SHALL BE OPENED. — THE FOUNDERS
  OF RAVENWOOD — 1887 —"* Each recess bears a faint engraved label: **ORDER, KNOWLEDGE, INDUSTRY,
  FAITH, MEDICINE.** The small central hub bears a single weathered letter **"V"** — an
  unexplained, deniable early visual hint at the Vanguard connection, sitting in plain sight on an
  1887 civic monument. See concept art:
  [`Assets/Reference/founders_memorial_plaque_concept.png`](Assets/Reference/founders_memorial_plaque_concept.png)
  (two wedges shown filled, three shown empty, for reference — not a literal screenshot). The
  statue sits in a water basin; draining the basin (by filling all five recesses) reveals a
  submerged door/staircase beneath it, descending into the Vanguard facility.
- **Each of the five founders built one civic institution and kept one emblem.** The five
  founders of Ravenwood are the same five founders of Vanguard BioSystems — the town and the
  company are one shared history, not two that later collided.
- **Each emblem is a separate, physical wedge-shaped piece that inserts into and completely fills
  its matching recess** — not a marking that appears on the existing stone, but a distinct object
  slotted into an empty socket, like a puzzle piece. Once inserted, a visible seam/lip remains
  where the emblem's edge meets the surrounding medallion frame, so it always reads as something
  placed there rather than part of the original surface. Each emblem bears a relief portrait of
  its founder, the founder's name, and a symbol of their institution. They were made together with
  the statue as the facility's original (crude, deliberate) access control system; over
  generations the original purpose was forgotten and the emblems became civic artifacts, kept out
  of tradition. A short founding-record document at the Academy covers this in-world.
- **The directional hint lives in the statue's empty wedge slots, not in the emblems themselves.**
  Each wedge's position on the medallion (top/north, upper-right/northeast, lower-right/southeast,
  lower-left/southwest, upper-left/northwest) points in the general compass direction of the
  district its emblem belongs to. Jim can read this directly off the statue at Memorial Park at
  any time, before collecting anything — it's a hint built into the monument itself, not something
  revealed only after finding a given emblem.
- **The medallion does exactly one thing, deliberately kept simple.** Every recess behaves
  identically. Nothing happens after the first, second, third, or fourth crest is inserted — no
  bonus items, no partial reveals, no hidden compartments, no milestone rewards, and no special
  behavior tied to any specific crest (including FAITH). Only the fifth and final crest completes
  the medallion, activates the mechanism, and drains the basin.
- **Crest / district / slot reference table:**

| Direction | Crest Name | Location | Statue Slot Label | Institution Symbol | Wedge Position |
|---|---|---|---|---|---|
| North | Faith Crest | [Our Lady of Solace Monastery](Locations/Monastery.md) | FAITH | Cross | Top |
| Northeast | Medical Crest | [St. Dymphna Hospital](Locations/Hospital.md) | MEDICINE | Serpent/Caduceus | Upper-right |
| Southeast | Knowledge Crest | [Worthy Academy](Locations/Academy.md) | KNOWLEDGE | Torch | Lower-right |
| Southwest | Authority Crest | [Ravenwood Police Station](Locations/Police_Station.md) | ORDER | Key | Lower-left |
| Northwest | Industry Crest | [Steelgate Refinery](Locations/Foundry_Refinery.md) | INDUSTRY | Anvil | Upper-left |

- **The Faith Crest's founder, Abbot Matthias Kane, did not found the Monastery building itself —
  he formally established its current religious order in 1887.** The physical monastery, its
  spring, and its cave system predate the founders' era by centuries; Kane's 1887 role (matching
  the other four founders' own institution-founding year) was chartering "Our Lady of Solace" as
  the monastery's modern order atop that much older site — why he's credited on the Faith Crest
  despite the building predating him.
- Jim learns about the emblems through **environmental discovery, not exposition**: guardhouse
  notes at Memorial Park (written by a park groundskeeper who never understood the statue, but
  recalls a historian once telling him to "look at the police station... there's something on the
  wall inside the main hall") plus finding the first emblem himself at the Police Station — the
  natural first destination, being closest to the park.
- District exploration order is **fully open** from the start of Chapter 2. The single unlocked
  south park gate creates only a soft suggestion (Police Station first), never a hard requirement.

## VERN Terminals

**VERN** = *Vanguard Emergency Response Network*. VERN terminals are a **city-wide save-point
network** found throughout Ravenwood (not hotel-specific) — the game's only save mechanic. They
are part of pre-existing Ravenwood emergency infrastructure, which itself is a subtle, unexplained
early hint that Vanguard's reach into the town predates the outbreak.

## Vanguard's Grip on Ravenwood PD

> A deliberate reframe of the Police Station: **the officers are not secretly Vanguard villains.**
> They're real Ravenwood cops who believe they're protecting their town. Vanguard spent years
> turning the department into an unofficial containment arm without most officers realizing how far
> they'd already crossed the line. See [`Locations/Police_Station.md`](Locations/Police_Station.md)
> for where this is physically discovered in-game, and
> [`Characters/Aaron_Cole.md`](Characters/Aaron_Cole.md) for the detective whose investigation is
> the primary discovery trail.

- **The Ravenwood–Vanguard Public Safety Agreement.** Years before the outbreak, Vanguard began
  funding the Ravenwood Police Department — not cartoonishly, but through completely reasonable-
  looking support: new cruisers, upgraded radios, body armor, station renovations, overtime
  reimbursement, medical coverage, donations to injured officers' families, and a Vanguard-funded
  emergency-response training program. A small town's department became quietly dependent on that
  money — Vanguard ends up effectively owning the department's emergency-response capability
  without ever technically owning the department itself.
- **The Vanguard Public Safety Liaison Program.** A non-sworn Vanguard liaison is permanently
  stationed inside the police station, with his own office — and, per department legend, a badge
  that opens more doors than the Chief's. Not yet named; his own fate on the night of the outbreak
  is deliberately unresolved (see `Locations/Police_Station.md`).
- **V-CASE classification.** Police are never told what Black Vein actually is. Vanguard trains
  officers to recognize "acute industrial neurochemical exposure resulting in violent psychosis" —
  anyone displaying specific symptoms is classified a **V-CASE (Vanguard Containment Case)** and
  stops being treated as an ordinary citizen: isolated, restrained, kept away from hospitals,
  handed directly to a Vanguard response team, filed under a generic public-intoxication/
  psychiatric-hold charge, with body-camera footage destroyed or sealed. Officers believe Vanguard
  is taking these people for specialized medical treatment. They're actually being fed into
  **Project Ashen**.
- **The Cold Cells.** The station's old basement holding area — originally drunk tanks and
  evidence storage — was quietly renovated by Vanguard (officially "TEMPORARY MEDICAL HOLDING,"
  nicknamed "the Cold Cells" by the cops): heavy steel doors, floor drains, no windows, restraint
  rings built into the walls, negative-pressure ventilation, all Vanguard-supplied. V-CASEs were
  held there until Vanguard arrived at night and the prisoner disappeared — no transfer paperwork,
  no court appearance, no hospital record. See `Locations/Police_Station.md` for its in-game
  placement (gated behind a **Vanguard Access Card**, not part of the mandatory Authority Crest
  chain).
- **The confidential watchlist.** Vanguard supplies the department a watchlist of people flagged
  for repeated hospital visits, unusual injuries, neurological symptoms, mine/refinery employment,
  homelessness, or reporting strange things near Vanguard property — framed to officers as
  possible industrial theft/sabotage suspects. During routine stops, officers check names against
  it and radio a code (e.g. *"Dispatch, confirm a 13-Black"*) if there's a match; Vanguard is
  notified and sometimes requests a hold. The department has unknowingly spent years feeding
  people into Project Ashen this way.
- **Vanguard's own interrogation room.** An ordinary-looking interview room (table, two chairs,
  camera, one-way glass) conceals a small Vanguard control booth behind the observation glass —
  medical equipment, injectors, blood-collection supplies, restraints hidden under the chair.
  Vanguard requested certain suspects be questioned there, ostensibly gathering information about
  "industrial accidents." In fact, some of the "interrogations" were testing whether extreme
  stress can trigger Black Vein exposure symptoms — experiments, not interviews.
- **The town as a field study.** In neighborhoods near Black Vein contamination zones,
  Vanguard-directed police to *increase* patrols rather than evacuate — deliberately gathering data
  on how early-stage exposure affects aggression under environmental stress, while residents'
  complaints about strange behavior were dismissed by the department itself as an ordinary drug
  problem. A contributing thread toward "how containment failed / why now" (see "Origin of the
  Outbreak," above) — not a full answer; the exact mechanism is reserved for Chapter 3.
- **Discovery trail:** primarily [Detective Aaron Cole's](Characters/Aaron_Cole.md) abandoned
  investigation — missing-persons cases he connected via the shared "V-CASE TRANSFERRED" marking,
  a Vanguard security image proving at least one "transferred" person was still alive but
  monstrously mutated, and his own disappearance after Vanguard used an internal-affairs
  investigation to discredit and remove him rather than risk a more visible move against him.
  Pieced together through found documents/notes, not delivered via an NPC dialogue dump.

## Named Characters Confirmed (beyond the core hotel cast)

- **[Della Marsh](Creatures/Della_Marsh.md)** ("Della M." on stage) — the Red Room lounge singer;
  local Ravenwood performer, four-year weekly residency. Infected/deceased by the time Jim finds
  her.
- **Roy Bullock** — real name of "[the Caretaker](Creatures/The_Caretaker.md)," the hotel's
  longtime maintenance man, mutated by the outbreak. The hotel had **no direct Vanguard
  presence** — it was simply caught in the outbreak's radius like the rest of town.
- **[Officer Dale Pruitt](Characters/Dale_Pruitt.md)** — Ravenwood PD, night shift; the same
  officer seen at the hotel parking lot at the start of the game and later found infected inside
  the crashed cruiser. The person he pulled over in the parking lot was already in early
  infection stages (his exposure point); that person is never named or seen clearly and remains
  anonymous.
- **[Fennimore](Characters/Fennimore.md)** — the hotel's night-shift security guard. Never seen
  alive; found dead near the courtyard's north gate after chaining the maintenance shed shut on
  discovering Roy Bullock transforming. Reanimates and is fought as a Shambler when Jim returns to
  the courtyard. His full first name is never confirmed on-screen.
- **[Sergeant Ruth Calloway](Characters/Ruth_Calloway.md)** — Ravenwood PD desk sergeant; the
  Southwest District's Tier 2 conditional survivor (see "Survivor System," below). Alive and
  interactive if the Police Station is Jim's first district; already turned otherwise.
- **[Corporal Eli Reyes](Characters/Eli_Reyes.md)** — Ravenwood PD's K-9 unit handler. Never seen
  alive; found dead in the station's K-9 Unit Room, the Armory Key still on his belt, killed by his
  own K-9 partners (see Ashen Hound, below) after they turned.
- **[Detective Aaron Cole](Characters/Aaron_Cole.md)** — Ravenwood PD detective who secretly
  investigated Vanguard's role in a string of local disappearances; discredited via an internal-
  affairs setup and disappeared before the outbreak. Never seen alive or dead — known only through
  his abandoned office and the investigation he hid from Vanguard. See "Vanguard's Grip on
  Ravenwood PD," above.
- **Chief Marcus Doyle** — Ravenwood PD's chief of police; self-identifies in the final-broadcast
  recording found in Records/Dispatch (see
  [`Scripts/Chapter_2_Police_Station.md`](Scripts/Chapter_2_Police_Station.md), Scene 5). Never seen
  alive or dead; known through his own Chief's Office logbook (last entry: going to check on
  Corporal Reyes himself) and that recording (publicly overriding Vanguard's containment order,
  ending on gunfire and static). His ultimate fate stays deliberately unresolved, same convention as
  Cole and the Vanguard Liaison.
- **Marshal Josiah Hale** — the Ravenwood Police Department's first peace officer (1887); one of
  Ravenwood/Vanguard's five founders. His name and portrait appear on the **Authority Crest**,
  recovered from a display case in the old 1887 station house.
- **Dr. Nathaniel Voss** — St. Dymphna Hospital's founding physician (1887); one of
  Ravenwood/Vanguard's five founders. His name and portrait appear on the **Medical Crest**,
  recovered from a display case in the hospital's own chapel — see
  [`Locations/Hospital.md`](Locations/Hospital.md).
- **Elias Thorne** — Steelgate Refinery's founder (1887); one of Ravenwood/Vanguard's five
  founders. His name and portrait appear on the **Industry Crest**, recovered from a display case
  in the Refinery's own founder's boardroom — see
  [`Locations/Foundry_Refinery.md`](Locations/Foundry_Refinery.md).
- **Plant Manager Daniel Fitch** — Steelgate Refinery's manager on the night of the outbreak; a
  Vanguard collaborator by omission for years (confidentiality agreements, ignored irregularities)
  rather than by malice, who breaks with Vanguard once he understands what "evacuation poses an
  unacceptable contamination risk" actually means. See
  [`Locations/Foundry_Refinery.md`](Locations/Foundry_Refinery.md) → "Outbreak Night." His
  ultimate fate is deliberately unresolved, same convention as the Police Station's Chief and the
  Hospital's Liaison.
- **Eleanor Worthy** — Worthy Academy's founder (1887); one of Ravenwood/Vanguard's five founders,
  the source of the school's own name. Her name and portrait appear on the **Knowledge Crest**,
  recovered from a display case in the Academy's own Founder's Hall — see
  [`Locations/Academy.md`](Locations/Academy.md).
- **Principal Diane Ashford** — Worthy Academy's principal on the night of the outbreak, the
  closest thing the shelter has to a single leader across its ensemble of teachers, officers, and
  parents; makes the Academy's final, unanswered emergency broadcast. See
  [`Locations/Academy.md`](Locations/Academy.md) → "Outbreak Night." Her ultimate fate is
  deliberately unresolved, same convention as Fitch, the Police Station's Chief, and the
  Hospital's Liaison.
- **Abbot Matthias Kane** — Our Lady of Solace Monastery's founder (1887, in the reconciled sense
  described under "The Founders & the Five Crests," above — the monastery building and caves
  predate him by centuries). His name and portrait appear on the **Faith Crest**, recovered from
  the Monastery's own Reliquary — see [`Locations/Monastery.md`](Locations/Monastery.md). **The
  five founders:** Josiah Hale (Order), Nathaniel Voss (Medicine), Elias Thorne (Industry), Eleanor
  Worthy (Knowledge), and Matthias Kane (Faith).
- **Brother Cormac** — the Monastery's senior monk and archivist on the night of the outbreak; the
  one who secretly built the hidden archive proving Vanguard's decades of documented Black Vein
  warnings, and who stays behind to keep the old crypt seal closed and the archive out of
  Vanguard's hands. See [`Locations/Monastery.md`](Locations/Monastery.md) → "Outbreak Night." His
  ultimate fate is deliberately unresolved, same convention as Fitch, Ashford, the Police
  Station's Chief, and the Hospital's Liaison.

## Creature Classification: Ashen Mutant

**[The Maw](Creatures/The_Maw.md)** — a heavily mutated, territorial stalker/ambush predator
encountered in the Ravenwood Hotel, classified as an "Ashen Mutant" — is the first confirmed
example of this classification tier. It's responsible for both Cindy Sweets' Room 106 abduction
and Gerta's death. Whether "Ashen Mutant" applies more broadly (e.g. to the Caretaker) is not yet
confirmed.

**[Ashen Hound](Creatures/Ashen_Hound.md)** — a distinct, separate classification: Black Vein's
presentation in an infected animal (specifically a domestic dog) rather than a human, producing a
fast, pack-hunting profile instead of the slow "Ashen Mutant"/Shambler baseline. Shares the "Ashen"
naming convention but is not itself a variant of "Ashen Mutant," which this document uses
specifically for human mutation-stage creatures.

## Creature Classification: Apex Mutation

**[The Zombie Conglomerate ("the Zombie King")](Creatures/Zombie_Conglomerate.md)** — a mass of
infected bodies fused by unchecked Ashen mutation into a single rolling, grasping entity that forms
and grows during Chapter 2's single night, "not born, but built." Unlike every other creature in
the game, it is explicitly **unkillable and un-fightable during Chapter 2** — a roaming,
unpredictable world/city boss rather than a combat encounter, first appearing after Jim recovers
his first emblem. See its file for full growth-stage and behavior detail.

## Creature Distribution System

Applies to all five Chapter 2 districts:

- **Every district has Shamblers, themed to that location.** The baseline
  [Shambler](Creatures/Shambler.md) appears everywhere in the game, but its *dressing* should
  reflect where it turned: police-uniform Shamblers at the Police Station, hospital gowns/scrubs at
  St. Dymphna, work coveralls at Steelgate, staff/parent/student clothing at Worthy Academy, and
  monastic robes at the Monastery. Same creature, same baseline behavior — the wardrobe is what
  keeps five districts' worth of "generic infected" from feeling identical.
- **Every district's main location has one boss-tier encounter**, not just the Hospital: Police
  Station → **Alpha Ashen Hound** (Diesel, elevated to boss scale, with Baxter as an add — see
  [`Creatures/Ashen_Hound.md`](Creatures/Ashen_Hound.md)); Hospital → **The Surgeon** (see
  [`Creatures/Unnamed_Hospital_Boss.md`](Creatures/Unnamed_Hospital_Boss.md)); Foundry → **The
  Foreman** (an Exposure Cohort specimen exposed longest — see
  [`Creatures/Exposure_Cohort.md`](Creatures/Exposure_Cohort.md)); Academy → **The Matron** (see
  [`Creatures/The_Matron.md`](Creatures/The_Matron.md) — designed to keep the district's horror
  centered on people rather than an exotic monster type); Monastery → **The Penitent** (see
  [`Creatures/The_Penitent.md`](Creatures/The_Penitent.md)).
- **Each district's new creature type(s) unlock into the wider city once discovered**, the same
  crest-count-scaling logic already used for the Zombie Conglomerate (see
  [`Creatures/Zombie_Conglomerate.md`](Creatures/Zombie_Conglomerate.md)) and for Jim's own
  emotional arc (see [`Characters/Jim_Mercer.md`](Characters/Jim_Mercer.md)): once Jim has
  encountered a district's boss/signature creature, that creature type starts appearing — sparsely
  at first, more often as more districts are cleared — as a roaming hazard on Ravenwood's open
  streets between districts, not just inside its home location. This makes the city itself
  progressively more dangerous in a way that's legible to the player (a Shambler-only street
  suddenly having an Ashen Hound in it is a clear signal real progress has been made) and ties the
  open-world danger level to crest count rather than a fixed timer. Not yet scripted as an actual
  system.

## Survivor System (design rule, applies from Chapter 2 onward)

- **Tier 1 — Key story survivors:** a small number of fully developed characters, essential to the
  narrative, whose existence and role are fixed regardless of player action.
- **Tier 2 — Conditional survivors:** existence/condition/fate depends on player sequencing.
  Confirmed example: **[Sergeant Ruth Calloway](Characters/Ruth_Calloway.md)**, the Police
  Station's desk sergeant, is alive (interactive, has information) if Jim visits the Police Station
  first; if Jim visits another district first, she has turned by the time Jim reaches the station.
  Rule: the player always gets the needed information either way (directly from the survivor, or
  via notes/environmental clues from the dead version); no survivor's death ever hard-blocks
  progression; the game never explicitly blames the player. (Her alternate/"already turned" scene
  is described but not yet scripted — see [`Locations/Police_Station.md`](Locations/Police_Station.md).)
  - **Tier 2b — Threshold conditional encounters:** a variant gated by *how many emblems Jim is
    carrying* rather than strictly "first district visited or not," and — unlike Tier 2 above —
    not necessarily about whether the character survives at all. Confirmed example:
    **[Richard Dalton](Characters/Richard_Dalton.md)**, at St. Dymphna Hospital: alive when Jim
    meets him (fleeing the building looking for help for Maria) if the Hospital is Jim's first or
    second district (0–1 emblems on arrival); already dead at the Ambulance Bay if Jim already
    holds two or more. Either way, Richard does not survive the district — what the emblem count
    changes is only whether Jim ever meets him alive and whether he dies with Maria or alone.

## Source Precedence

Two source materials exist:
[`Deadlock Protocol - Story Design Rebuild.docx`](Deadlock%20Protocol%20-%20Story%20Design%20Rebuild.docx)
(uploaded first) and [`AI.json`](AI.json) (a later, more thorough planning pass covering the same
material plus much more — Memorial Park, the five districts, the crest system, character names).
**Where the two disagree, `AI.json` is authoritative.** Full list of specific superseded docx
content and the reasoning behind each change: [`STORY_NOTES.md`](STORY_NOTES.md) → "Resolved /
Superseded Items."
