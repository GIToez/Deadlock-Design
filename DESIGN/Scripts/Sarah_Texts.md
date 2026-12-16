# The Sarah Thread — every text Jim writes and never sends

> Working draft, 2026-12-02. **The wording below is provisional and is meant to be adjusted to
> whatever scene each text ends up attached to** — except the lines marked LOCKED, which are the
> project owner's own and are not to be rewritten.
>
> Mechanics and canon: [`CANON.md`](../CANON.md) → "Major Character Relationships."
> Motive: [`Characters/Jim_Mercer.md`](../Characters/Jim_Mercer.md) → "Why He Keeps Going."
> Delivery and payoff: [`Scripts/Chapter_3_What_Was_Hidden.md`](Chapter_3_What_Was_Hidden.md),
> Scene 21.
> In-engine: `Story.text_sarah(message)` (Godot port, commit 4405f66) puts the phone on screen,
> fails the send, and pushes the message onto `GameState.world.unsent_texts`.

## What this is

Jim texts his wife through the whole night and **not one of them sends.** Deadlock Protocol cut
the town's service before he woke. Every attempt fails the same way and joins a queue on his
phone that the player can read at any time.

After the first failure he knows they aren't going out, which means from the second one onward he
isn't communicating — he's **keeping a record for someone who will read it later, all at once.**
That's why he keeps writing, and it's why they stay plain: he is a field engineer, and logging is
what he does when a situation is beyond him.

The queue is pending, not lost. At the uplink in Chapter 3 it all delivers.

## The register (locked 2026-12-02)

The failure mode to avoid is texts that are *written* rather than *typed* — lines that perform for
the player instead of coming out of a frightened man. Four drafts were rejected for exactly this:
gallows humour about the truck, in-jokes used as shorthand, a lore question with a knowing "never
mind" on the end, generic thriller instructions.

What real crisis messages do, and what these must do:

- **Minimise.** *Something happened. I'm okay.* Never a description of the thing.
- **Don't explain.** He has no vocabulary for it and no time. *Too much to explain* is the whole
  explanation he ever offers.
- **Get shorter**, not longer, as the night goes on.
- **Lose their punctuation** under stress, and get it back at the uplink, because by then he has
  decided and he is calm.
- **Say it plainly.** No cleverness, no irony, no running jokes, no callbacks to their shared
  history. Sincere and unguarded.
- **Send "I love you" as its own message** sometimes, the way people actually do, rather than
  tacking it onto a practical one.

**The short/full rule.** Their everyday shorthand is *love you* — it closes the Highway 13 call
and it closes the first text from Room 104. The unabbreviated **"I love you"** has been used once,
plainly, on the hotel parking-lot call that turned out to be their last conversation. It is used
exactly once more, as the last line of the final message in Chapter 3. **Nothing in between may
use the full form.**

## The spine — mandatory, so the arc is never missed

District order is open, so like Jim's spoken dialogue these hang off **crest count**, never off
which places he has been.

| # | When | Message | Status |
|---|---|---|---|
| 1 | Room 104, sitting on the bed before he sleeps | *Made it to a hotel. Roads closed. Home tomorrow. Love you.* | **Built** (ch1_upstairs) |
| 2 | After the hotel — first attempt once he's out | *I don't know if you're receiving this but something happened. Too much to explain. Trying to make it home.* | **LOCKED — owner's words** |
| 3 | Immediately after #2, as its own message | *Just know that I love you.* | **LOCKED — owner's words** |
| 4 | Early city, 0–1 crests | *Still here. Still okay. I'll keep trying.* | Provisional |
| 5 | Middle, 2 crests | *I keep writing these and they keep failing. I'm going to keep writing them anyway.* | Provisional |
| 6 | After something bad, 3 crests | *There are things here I'm not going to be able to explain to you.* | Provisional |
| 7 | **The turn**, 4 crests | *I'm not going to be home tomorrow.* | Provisional |
| 8 | **The near-miss** — one bar, a few seconds, fails anyway | *(unwritten)* | Open |
| 9 | Chapter 3, the uplink — **the only one that sends** | see [`Chapter_3_What_Was_Hidden.md`](Chapter_3_What_Was_Hidden.md), Scene 21 | Drafted |

### #1 and #7 are a pair

He promises *home tomorrow* in the first message of the game and **withdraws it in plain words**
in the seventh. He never writes it again. Nobody comments on it, no music cue, no line of
dialogue — the player either notices or doesn't, and it works either way.

Stated flatly, not as an effect. An earlier draft had the player watch him type it and backspace
it; rejected as a gimmick that draws attention to the writing.

### #8, the near-miss

The one time the signal nearly holds. It should be the only message in the thread that isn't
composed — the register breaks, briefly, and then the next one is tidy again, which is worse than
if he had stayed broken.

Placement: somewhere high, using his own trade, **before #7** — so the one time he nearly reaches
her is while he still believes he is coming home.

## The collectibles — optional, tied to intel

Beyond the spine, texts are **earned by finding things.** Miss the lore, miss the text: the thread
the player ends up with is a record of what they actually uncovered, and since the whole queue
delivers at the end, **a thorough player's Sarah receives the entire night and a rushed player's
Sarah receives nine messages.** The Epilogue is a different document depending on how the game was
played, and it costs nothing to build, because the thread is just data.

Candidate slot per district (one each), plus the downtown finds. **Not yet written.**

> **The rule that makes or breaks these: a text must never relay the lore.** The intel *triggers*
> the message without being its content. He has just learned something he can't say, so what comes
> out is short and slightly wrong in a way only his wife would notice. The player supplies the
> meaning, because the player read the document. If Jim ever summarises a discovery to his wife he
> becomes an exposition machine and the restraint that holds the whole character together is gone.

**Achievement.** Sending every text — i.e. finding every piece of intel — is the natural
completion award. Design it now, **declare it at EA, not before**: incomplete achievement setups
get flagged in Valve review, which is why the playtest app deliberately declares none (see
`claude/steam-deploy.md` in the Godot repo).

## Open

- Wording for #4–#7 to be fitted to whatever scenes they land in.
- #8's wording and placement.
- The per-district intel texts.
- **Does he ever write anything angry?** He is gentle the whole way down as currently drafted, and
  a man that frightened might not be. Unresolved.
