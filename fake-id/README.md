# Fake ID 1.0.7 beta

An identity-forgery plugin for **Endless Sky 0.11.4** (also loads on 0.10.4). Buy a new name,
inherit a dead person's life, cover a stolen military hull, work for
Mr. Salieri, go undercover for the Navy, found a Freehold, seize
worlds, or build a business empire on forged paper. 876 missions, two
alternative starts, two governments (the Freehold and the Salieri
Family).

## What's new in 1.0.7

**1.0.7.2 patch:** two bounty-desk services removed by design ruling — Transfer the Bounty and Prove Him Dead. Both let you erase a Dead Man's record while keeping the name, which breaks the tier design: a Dead Man's record is the point of the cheaper tier. The exits from a name's baggage are unchanged: work it off through the Salieri jobs, or burn the name. Bounty Information and Fabricate a Bounty remain.

**1.0.7.1 hotfix:** license deactivation on identity change actually works now — in 1.0.7 the cleanup never fired, so licenses stayed active under a new name (and one registration job wiped them instead). Fixed and verified end-to-end; your permanent license record is unaffected.

- **The Admiral:** board a Republic cruiser, carrier, or Leviathan and you may
  loot a missing flag officer's papers — one of eight (four men, four
  women), each boarded and killed fighting you, which is why the Navy
  lists them missing in action, not dead. Claim the name and the Navy
  salutes (Republic 65, Militia 55, Free Worlds -50, Pirate -50), the
  effects wait at New India, and customs scrutiny starts pinned at the
  cap. Rank is not paperwork: the name carries no licenses. Officers
  who knew the face may recognize it in Republic space, and landing an
  unlicensed, unregistered Navy hull draws a registry inquiry.
- **Papers stack:** looting Dead Man's Papers is no longer blocked while you
  already carry some. The Militia Officer now loots only from Militia and
  Free Worlds hulls — a Republic officer is a different life entirely.
- **Papers are cheap, registration is the cost:** Dead Man's Papers
  trade at 100,000 — but only in pirate space, through the forger, and
  the papers alone are just documents. Registering a name to you costs
  300,000 at claim, and that fee covers burning your old identity too.
- **Officers are locked out:** wearing an Officer or Admiral face, Salieri
  does not recruit you and the slave market and captive brokers will not
  deal with you. Forger services — claim and ledger — stay open.
- **The Collector comes early for officers:** an officer life with Salieri
  baggage draws the Collector by the third landing under the name —
  two full landings of breathing room first (the counter increments
  after each landing's check: 0 to 1, 1 to 2, then he fires).
- **Licenses belong to the name:** changing identities deactivates the
  old name's hull licenses; the forger re-issues any on your permanent
  record under your current name for a flat fee (200,000–1,500,000).
- **Faction mercenaries:** hire a faction's ships as temporary escorts
  if you wear that faction's identity *or* hold reputation 40+ with
  them — Republic Navy, Free Worlds Militia, Syndicate, Merchant
  Guilds, and the Deep. Pirates crew for reputation only (40+); the
  Family for made men only. Nothing is owned; wings go home when the
  contract ends.
- **New work:** six Navy contracts for the Admiral or a Navy license
  holder, and forger heat work to cool a name down — Plant a Sighting,
  Recover Their Effects, Move the Witness, Thin the File, and the
  Admiral-only Spouse's Tour.
- **Captives capped by the brig:** boarding takes the surrendered crew,
  scaled by ship size, but only as many as your brig capacity holds.

## What's new in 1.0.6

- **Pristine personas:** the Immaculate Identity now comes as a choice of
  exemplary lives — a shelf of eight (War Hero, Aristocrat, Celebrated
  Explorer, Philanthropist, Republic Navy Commander, Militia Commander,
  Shipping Magnate, the Surgeon); the forger lays out a random four at
  each claim. Rank is not paperwork: the commanders carry standing, not
  licenses. Every persona also holds property in the name — a ship or an
  account at a named port, claimed in person like any inheritance.
- **Identity work:** every Dead Man profile and every Pristine persona now draws its own job-board work — three jobs each, gated on wearing the name (the explorer surveys, the bounty hunter collects, the surgeon flies the vaccine run; Gunther Wachenstein's name draws a specimen job of its own). Burn the name, lose the work.
- **Claims come to you:** hold identity papers and land at a pirate or
  Freehold port, and the forger's claim conversation opens on landing —
  no more hunting the job board. Same for the captured captain: the
  brokers' 1,500,000 offer is now a landing scene at pirate ports.
- **A second door to Mr. Salieri:** proven smugglers (3+ completed runs)
  get recruited directly, on paid work, no inherited debt required.
- **The Navy path, clarified and earned:** job listings now say plainly
  that good deeds are counted toward a Navy approach — and it takes
  five, earned over time. The captain surrendered counts double.
- **Customs recognizes you:** inspection scenes now read your file —
  per-profile lines for dead men's lives, per-persona lines for
  pristine ones.
- **Stocks scale:** the weekly market report pays (and charges) per
  block held, up to ten blocks.
- **Playtest fixes:** the identity ledger prints your exact brig
  captive count; the rename prompt is a transponder registry scene;
  witness job descriptions stand alone; review jobs say up front that
  the report arrives at your next landing.
- **Repo layout:** the data now ships as topical files under
  `data/systems/` instead of one giant text file.

## Install

1. Extract `fake-id-v1.0.7-beta.zip` **into your Endless Sky `plugins` folder
   itself**. The zip already contains a `fake-id/` folder, so you
   should end up with:

   ```
   plugins/fake-id/data/systems/ (a folder of topical .txt files)
   plugins/fake-id/about.txt
   plugins/fake-id/README.md
   plugins/fake-id/images/...
   ```

2. **Folder-nesting pitfall:** do not create `plugins/fake-id/`
   yourself and extract into it. That produces
   `plugins/fake-id/fake-id/...`, the game does not load it, and
   nothing in this README will happen. If the mod seems absent, check
   for the double folder first.
3. Start the game. Fake ID appears in the plugin list; the two
   alternative starts (Dead Man Walking, Stolen Colors) appear under
   New Pilot.

Saves started under older builds keep their old flags — fixes are not
retroactive. In particular, a Stolen Colors save begun before 1.0 may
carry a forged identity it never bought; start fresh for the real-name
arc.

## Renaming your pilot to match new papers

Your pilot name changes in-game now. When you take new papers — a
clean slate with a Forged Identity or First Papers, an Immaculate
Identity, or a dead man's name — a registry form follows at your next
landing, and you type the name yourself:

- **Forged / First Papers / Immaculate:** the name is yours to invent.
  Type whatever first and last name the new papers should carry.
- **Dead Man's Papers:** the name is already written. The claim scene
  shows it, and the identity ledger's dossier repeats it — copy it
  letter for letter.
- **After a forced burn** (a failed papers check): the form asks for
  the name you were born with. That is who the registry falls back to.

You can always answer "Not yet" — the form waits at the next port.

Two paper trails survive every rename, and the fiction knows it: the
game writes your pilot to a save file named after the new name (the
old file stays in your saves folder until you delete it), and every
save keeps an `"original name"` line recording the name you started
the game under. A name change fools patrols and port clerks. It does
not fool your own save folder.

The old manual method still works if you ever want it: quit, rename
the save file to the new name, edit the first `pilot ...` line inside
to match, relaunch. In Stolen Colors, the name you enter at creation
**is** your real name — the one on your Navy record and the treason
dispatch. Optional flavor either way; nothing mechanical depends on
the displayed name.

## The clean slate

Buy a **Forged Identity** (1,000,000 credits) from a pirate outfitter,
then take the **"A clean slate"** job on a pirate world. Accepting
consumes the outfit and resets reputation with Republic, Free Worlds,
Syndicate, Merchant, Militia, and Deep to 0 — good reputation
is wiped too. Pirate standing becomes +25: you bought the name through
their forger, so pirates leave their own customers alone. Alien governments are not reset. Tribute from dominated
worlds is cleared: worlds that feared your old name no longer know
you. (In 0.10.4 the tribute clearing may only fully register after a
save/reload.)

Other identity outfits, all at pirate outfitters:

| Outfit | Price | Notes |
|---|---|---|
| Forged Identity | 1,000,000 | The standard clean slate |
| First Papers | 250,000 | Not sold; earned via the forger's apprentice path (below) |
| Dead Man's Papers | 100,000 | Inherit a dead person's life (below) |
| Immaculate Identity | 2,500,000 | Premium papers, no reputation gate. Grants +25 reputation with all seven human governments while worn — burn or abandon the name and the standing dies with it |
| Transponder Spoof | 100,000 | Scan interference + radar jamming; cuts inspection odds |

Broke pilots: land on a pirate world holding under 2,000,000 credits
and the forger may take you on as a courier (jobs pay 60k/90k/120k).
Earn his trust (3+ jobs) and your first papers cost 250,000 instead
of a million.

## Hull recognition — owner-specific

Your papers say civilian. A military hull says otherwise, but only to
its owners:

- **Republic space:** unlicensed **Navy** hulls (Rainmaker, Gunboat,
  Lance, Combat Drone, Surveillance Drone, Dropship, Frigate,
  Auxiliary, Cruiser, Carrier) risk recognition.
- **Free Worlds space:** unlicensed **Militia** hulls (Dreadnought,
  Skein) risk recognition. **The Free Worlds do not care about
  Republic frigates** — no check, no warning, before or after an
  assumed name. They don't extradite mutineers and they don't police
  the Republic's stolen property.
- **Republic space** likewise ignores Militia hulls.
- Pirate, neutral, Syndicate, and alien ports run no hull checks.

The first eligible landing is a warning only, no roll. After that,
each landing rolls independently (no accumulating suspicion):

| Papers | Recognition chance |
|---|---|
| Forged Identity | 50% |
| + Transponder Spoof | 15% |
| Immaculate Identity | 10% |
| Immaculate + Spoof | 2% |
| Faction credentials | 10% |
| Credentials + Spoof | 1% |
| Dead Man's Papers | 25% |
| Dead Man's + Spoof | 8% |
| Dead Man Officer | 35% |
| Officer + Spoof | 12% |

A dead man's name has a real paper history — it just never owned
*this ship* — so it draws a shorter look than a blank Forged slate,
and an officer's known face draws a longer one. The Admiral is the
exception: nobody asks an admiral for a license, so he faces the
registry inquiry instead.

Recognition burns the identity and drops standing with the hull's
owners to hostile. Ways out: park the ship elsewhere and land without
it (no hull, no roll), hold the license for that hull (peace for
that hull while the name that holds it lasts), or buy a one-shot
clean registration.

**Forged licenses** (pirate job board, after your first clean slate;
chain prerequisites apply): Navy 3,000,000; Navy Auxiliary 8,000,000
(needs Navy); Navy Cruiser 10,000,000; Navy Carrier 15,000,000;
Militia 2,000,000 (standalone).

**Licenses belong to the name.** Changing identities — claiming a
replacement, burning a name, or losing one — deactivates every hull
license the old name held. The forger keeps a permanent record of
every license you have ever acquired, though, and at Pirate,
Salieri, or Freehold ports he will re-issue any of them under the
name you currently wear for a flat administrative fee: Militia
200,000; Navy 300,000; Auxiliary 800,000; Cruiser 1,000,000;
Carrier 1,500,000 — singly, or everything on record in one visit.
He only re-issues what the record proves you had; the drawer is not
a shop.

**Clean registrations** (one-shot, re-buyable; consumed when they
answer an inspection): Navy 500,000; Militia 750,000; Auxiliary
1,500,000; Cruiser 2,000,000; Carrier 3,000,000. Registration rolls
are 50% / 15% spoofed / 10% premium.

A ship you bought legitimately is assumed registered to you. The
problem is only ever a hull that is not yours on paper.

## Living under a false name

- **Papers Please** (Republic space): base 3% per landing, 2% spoofed,
  1% premium or credentialed, 0% premium+spoof or credentialed+spoof.
  A pirate-rigged ship adds attention (7%, or 3% spoofed, stacking
  with the base). A hot identity raises it to 8%. Caught: bluff (60%),
  bribe (100,000), or walk away (50%).
- **Pirate signature:** pirate hulls (Modified Argosy, Scrapper,
  Scavenger, Warbird) and pirate outfits draw attention — 15% in
  Republic or Free Worlds space, 2% spoofed; Free Worlds credentialed
  5%/1%. Premium papers don't help. Your identity never burns from
  this alone.
- Old friends, widows, enemies, and investigators: people who knew
  the name you wear, or the one you buried.

## Dead Man's Papers

100,000 credits buys a dead person's life — and it is a gamble. One of
400 names (202 male / 198 female; pronouns follow the draw). The first time you claim papers — bought, looted, or in Dead Man Walking — the forger asks once what kind of name fits your face (a man's, a woman's, or doesn't matter) and remembers it; the identity ledger shows the preference and lets you change it for future draws, a biography,
relationship residue, a keepsake, and reputation jitter (±10). The
forger reads the whole dossier aloud when you claim the name — who they
were, how they died, who their friends and enemies are, what they owed
or left behind — and the identity ledger will read it back any time, at any port you can
land at — even a bounty-hunter name the pirates would shoot on sight
gets its page read.
Ten profiles: nobody (21.2%), wanted (13.0%, +300,000 stash, Republic
warrants), runner (13.1%, −500,000 lien, Syndicate wants the name erased),
officer (9.6%, −250,000, pirates remember the uniform), heir (7.7%,
+200,000 estate, pirates read the name as prey), defector (9.1%,
pirates read it as a soft target),
explorer (7.6%, +150,000 chart cache, friends everywhere), bounty hunter
(8.4%, +200,000 bounties owed, pirates want the name dead), inventor
(6.0%, −300,000 grant clawbacks, the Syndicate is still angry, the Deep
cites their papers — and if the name is Gunther Wachenstein, the dossier
has a little extra to say: an immortality project involving a very large
animatronic specimen, a partner named Helga, and a ship full of wacky
experiments stashed somewhere under the name), and aristocrat (4.4%, +500,000 inheritance,
doors open — and pirate patrols treat the title as a ransom note). Sometimes you draw
a really good name. Sometimes you draw a bad one. Names never repeat
in a save until a profile's pool is exhausted.

Before the folder opens, the forger explains the gamble — reputation
is somewhat randomized and comes with the name, friends and enemies
alike. Walk away and the papers stay unused in your hold; resell them
at the outfitter for the full 100,000 back if the gamble isn't
for you. Identity documents take no outfit space and no mass, so a
fully kitted ship can always carry papers; the Transponder Spoof is
hardware and still takes space.

**Rare inheritances.** Most dead people own nothing of consequence,
and the dossier says so plainly. Sometimes the name owns property:
a ship at a dock (~21% of draws overall; aristocrat 45% including a
10% two-ship draw and a rare Argosy, heir 35% including 8% two-ship,
explorer/bounty hunter 30%, runner 25%, wanted 20%, officer 15%,
defector 12%, nobody 8%), a small locker/account (8–15%), and/or a
limited business stake (~12% overall; heir/aristocrat 25% down to
nobody 5%). Ship and business together: ~2.5%. Ownership is not
possession: each asset gets its own claim mission to its dock, and
you must travel and claim it in person, paying storage fees/liens
(10,000–400,000). Claim scenes vary: sometimes a private garage and
a key that still turns (no fees, no questions — commonest at pirate
docks), sometimes a dockmaster who may remember the original owner
(25% recognition; bluff, bribe 50,000, or walk away into a dispute
that adds 50,000 once), sometimes an impound lot with a 25,000
surcharge, 50% recognition, and a warned choice to push a failed
bluff at the risk of burning the identity itself. Aristocrat yachts
dock at luxury worlds (Martini). Selling a title as-is pays a fifth
of hull value, warned and permanent. Business stakes pay weekly for
a fixed term only while you wear the name (2,000×6 nobody up to
30,000×8 aristocrat; inventor patent royalties 12,000×8; max 12,000–240,000), claimed in person from a
manager who may recognize the face; disputes pause payments until
settled in person (30,000 audit fee or bluff). Burn or abandon the
identity before claiming and everything titled to it — ships, locker,
stake — is forfeited permanently; the dossier, ledger, and burn
confirmation all warn you first. An identity can hold two ships at
different docks plus a stake, each claimed or lost independently;
the ledger lists them all.

Baggage has teeth. The **Collector** comes for the dead person's debt:
4% per landing at first, 12% on repeats, guaranteed by the 8th baggage
landing (6th on repeats). Only paying 400,000 or working three debt
jobs for Mr. Salieri settles it; running or fighting (40% to win)
brings repeat hunters. **Dead Man's Debts** (8%) clears baggage after
two settlements and a landing; refusing costs Merchant −25 / Syndicate
−10 but never burns the identity.

## The forger's other services

- **Faction credentials:** Republic 3,000,000 (needs ≥1 identity bought
  or broker standing), Free Worlds 750,000, Syndicate 1,500,000
  (Syndicate reputation ≥ 25; +25 reputation), pirate alias 250,000
  (repeatable while Pirate reputation ≤ 75; +25), Hai authorization
  1,000,000 (repeatable while Hai reputation ≤ 75; +25).
- **Reputation broker:** 1,000,000 per +10 reputation, usable while
  your reputation is 0–40 (so 50 is the ceiling). Unlocks via the
  broker's ledger job (pays 600,000) or by holding 2,000,000 credits.
  Retire the broker for 2,000,000 after 5+ purchases (+10 with all
  four brokered factions).
- **Bounty manipulation:** bounty information 100,000; fabricate a
  bounty 500,000 (15% backfire: Republic −25; otherwise Pirate +10);
- **Wholesale identities:** buy-back at 950,000; factory wholesale at
  2,000,000 once you control the operation (below).
- **The Identity Operation:** after 2+ broker purchases the architect
  finds you. Sell the operation (+5,000,000), destroy it (Pirate −50),
  or run it: passive income (250,000) and factory wholesale. Selling
  or destroying closes the forger's whole job network to you.
- **Identity ledger:** "Review your identity ledger" appears on pirate
  boards only after you have bought a first identity (or inherited
  one), and never while you hold unclaimed identity papers — so it
  cannot override a clean-slate or dead-man dossier. It reports where
  your ship's story doesn't match your papers, your name preference,
  and every unclaimed asset/stake with its dock.

**The Experiment.** An inventor's name sometimes owns a ship (20% of
inventor draws, ~1.2% of all papers): a Blackbird laboratory variant
called *The Experiment*, every system aboard a one-off prototype. The
reactor out-generates almost anything its size and out-heats its own
cooling; the battery is enormous and shortens the thermal fuse; the
toast array cools actively and eats energy to do it. The
Almost-Teleport Drive jumps like a jump drive — any lane, 300 fuel a
jump, and slow enough to plan a sandwich around. The Wachenstein Veil
cloaks for seconds, not minutes. The arc projector is devastating and
cannot aim. The point defense shoots missiles and only missiles. The
nanobot interns repair the hull and weld doors shut; the doors are
flavor, the repair is real, and neither will ever trap you. The engine
flame is violet. None of it can be bought, none of it can be replaced,
and selling the ship sells the only one there is. He was not building
the future of civilization. He was building something that might
explode before the future arrives.

## Good deeds, in your own name

Redemption is a campaign, not a purchase. **Witness protection** now
has two doors on the same board: carry her to a forger for 400,000 as
always, or hand her to Republic authorities for nothing — Republic
+10, Pirate −10, and the forger network cools; do it three times and
the forger's witness work closes to you for good. She can only board
once: whichever door she actually walks through is the only one that
counts. **Deniable work** — hunting pirate raiders or Free Worlds
raiders for an intermediary who is not a Republic officer — pays no
credits, improves your Republic standing by 10 a job, costs you with
the pirates, and runs at most once a week. Amnesty from Republic −100
is roughly ten deeds over two months, not a shortcut. Handing the
captured captain back to the Republic alive (+15 Republic, −10 Pirate)
counts too, and is a different choice from selling him or letting him
go. After three good deeds, someone from the Navy introduces herself —
no uniform, a file with a second column — and offers you the undercover
door into the Salieri arc early. Clearance and licenses are earned
inside, not at the dock; refusing costs nothing, because she has no
leverage yet. She remembers that she asked nicely.

## Mr. Salieri, the Family, and the Navy

Debt jobs for Mr. Salieri pay nothing — they settle the Collector.
The questline (Dinner 100,000; Rival 400,000; War 750,000; Sit-Down
1,000,000; Made Man) and contracts (1.5M/2M/2.5M/3M) build Family
standing. Family protection covers 12 named worlds. Abdication:
changing identity abandons worlds held under the old name — Freehold
worlds revert, Family collectors quietly close their ledgers.

**Navy undercover:** after the war begins (or as a made man), the Navy
may approach you (20% per landing). Agreeing needs Republic reputation
≥ 200 and clears your forged identity. Reports pay allowances at 80%
of forged-license prices (2.4M/6.4M/8M/12M) or grant the licenses. The
final arrest transfers the Cruiser *Second Verdict* with legitimate
registry history.

## Worlds: founding, seizure, protection

- **Freehold founding:** 18 named pirate worlds can be founded as
  Freehold worlds once you dominate them.
- **Seizure:** 123 dominated worlds can be seized under four banners —
  Freehold, Salieri Family, Republic (Navy service standing), or Free
  Worlds (Militia license + joined the Free Worlds) — depending on
  your standing. Seizing pays +25 with the banner's government; Free
  Worlds and Family seizures drop the original government to hostile.
  Owner flags and per-banner counters track every world; re-landing
  does not re-offer, and counts do not duplicate.
- Domination itself is the engine's: demand tribute, defeat the
  defense fleet, collect. The mod reads real tribute state.

## The business layer

Forger-adjacent money, mostly gated on credits held rather than clean
slates: trade routes (1,000,000 to buy in), stocks (500,000; sell at
300,000/550,000), gambling (1,000,000 held, 100,000 stake), hired
merchants (750,000) and mercenaries, loans, stations (5,000,000, three
types), upgrades, smuggling (five tiers, below), witness protection pickups on Republic
worlds delivered to pirate forgers (400,000), competitors, upkeep, market shocks, and war-economy effects.
Passive income shares one cooldown (~8 days): one payout per window,
flat regardless of how much you own. Captives from boarding (10%)
feed a captives economy: sell tiers 150k/320k/550k/1M, or ransom.

Smuggling comes in tiers, all gated on Pirate reputation ≥ 25 or made
man — which the Stolen Colors start meets on day one — plus free cargo
space for the load:

| Run | Route | Cargo | Pays | Caught |
|---|---|---|---|---|
| Short hop | pirate port → pirate port, 1–5 jumps | 10t | 200,000 | 10%: −50,000, Pirate −5 |
| Customs run | → Syndicate / Free Worlds, 2–14 jumps | 10t | 450,000 | customs, below |
| Republic run | → Republic, 2–8 jumps | 10t | 800,000 | customs, below |
| Long haul | pirate port → pirate port, 12–19 jumps | 20t | 1,000,000 | 25%: −350,000, Pirate −10 |
| Cross-map | pirate port → pirate port, 20–30 jumps | 20t | 1,400,000 | 30%: −500,000, Pirate −15 |

The customs run reaches 14 jumps because the Syndicate is a long way
from the southern pirate ports (Bloodsea's nearest Syndicate world is
11 jumps out) and there are no Free Worlds systems at the start of the
game — the Free Worlds end of that route opens up as the campaign
changes the map. The long pirate-to-pirate hauls pay the most because
the route itself is the danger: the longer you fly, the more crews
hear about the cargo.

### Customs

Every landing with illegal goods aboard rolls customs — smuggling cargo
(any tier), captives or slaves in the brig, nerve gas. Base chance by
government: Republic 15%, Syndicate 10%, Free Worlds 8%,
Merchant/Militia/Deep 5%, pirate and neutral ports 0%. Poisonwood
always catches you, at double fines. Your identity moves the odds:
real name clean −5%, real name with the Republic hostile +15% at
Republic ports, assumed name +5%, Immaculate Identity −10%,
Transponder Spoof −5%, floor 1%, cap 40%. Route choice is the game:
pirate and neutral fuel stops are safe but slow; Republic shortcuts
gamble at every landing.

Detected, you can bluff (40%, better with standing or an Immaculate
name, worse with a record), bribe the officer (scaled to the cargo,
no receipt), run (−15 standing, and they remember), or submit: goods
seized, fine of half the job's pay, −10 standing. At a Republic port
under an assumed name, submitting means a papers check — fail it and
the identity burns, forfeiting everything titled to it.

Each catch adds +2% scrutiny, capped at +6%, decaying 1% per clean
month. It belongs to the name: burning the identity wipes the rap
sheet completely, and the rolls stay independent — scrutiny never
makes capture inevitable. The identity ledger shows your catches and
scrutiny band. (Loose illegal commodities in the hold are the vanilla
scan's business; the engine doesn't expose them to plugins.)

Businesses can go wrong in ways you have to travel to fix. Trade routes
get disrupted: income pauses until you fly out and pay to rebuild
(450,000), escort the first convoy yourself (200,000), or write the
route off — miss the 30-day deadline and the route is simply lost.
Hired merchant captains work under a risk policy you choose when you
hire them: standard routes (full profit, full risk), insured (150,000
more; a robbery costs the remittance, not the contract), or safe routes
only (smaller profit, far fewer pirates). Loans sometimes default
instead of repaying; the collection contract that follows lets you
collect hard, sell the debt to the forger's network, or forgive it.
Captain Vex, an elite mercenary, can be hired for 1,500,000 plus
5,000 a day — the contract is with the name you are wearing, so burning
that identity ends it, salary and all; dismissing her does too.
Stations take a policy (military, economic, or research; 250,000 to
set or change) that bends their income and problem costs. None of this
prints money: passive income still shares the one cooldown, every
purchase checks you can afford it, and failure never pays out.

## The brig

Captives are not the only people who can end up in your brig. At pirate
and Salieri ports you can buy enslaved people (35,000 a head), keep
captives instead of ransoming them, or sell people on (25,000 a head —
the market always wins). This is deliberately narrow and deliberately
dark. A **Brig outfit is required to acquire and to keep them** — four
people per Brig, flagship only — and if the Brig is sold, removed, or
outgrown, the next landing forces the choice in person: free them or
sell them at distress prices. There is no silent third option. Their
labor offsets crew wages at 100 credits a day per person, capped at
your crew size; at 35,000 a head that is roughly 350 days to break
even, before anything goes wrong. Things go wrong by ratio: past half
your crew number the chief warns you, past your crew number the
tension builds at every landing with escalating signs, and ignored
long enough it becomes a mutiny you must fight, surrender to, or bribe
your way out of. The identity ledger always shows the brig population
band. Burning your identity frees no one — they stay in the brig under
a name that no longer exists. Republic, Merchant, and Free Worlds
inspections can discover them (freed, fined, standing lost, and a
forged identity goes hot); Poisonwood, liberated from a slave cartel
in 2985, is far worse. Pirate ports tolerate the trade, which is not
the same as safety; Freehold magistrates may make it a legitimacy
crisis; the Salieri Family taxes it. The genuine exit is liberation:
free them in a lawful port, with passage money if you can cover it,
and Republic and Hai standing rise because that story can be told in
daylight.

**With Pirate Expansion installed, the two systems merge.** PE's
"Slave" outfit — bought at PE outfitters — feeds the brig population
above: once the outfit is detected aboard, the people it represents
count in the ratio warnings, the tension and the mutiny, customs
inspections (fines scaled to the count), and the liberation path, and
this mod's own job-board market and captive-keeping close down, so the
outfit stays the single source of supply. PE's own rebellion counter
is held at zero while the outfit is aboard — one ship, one mutiny
system. The limits, honestly: only Slaves on your **flagship** are
counted (escorts are invisible to the ledger), the count syncs when
you land, and outfit-bought people are not Brig prisoners for capacity
or wage-offset purposes — PE already works them as crew. Without PE,
nothing changes: the market and the brig work exactly as described
above.

## Alternative starts

**Dead Man Walking.** Bloodsea, a dead man's Sparrow, 150,000 credits
(450,000 with the wanted profile's stash), and his debts — including
to Mr. Salieri. You start wearing the name; the ledger job is
available because the identity is inherited.

**Stolen Colors.** A Republic frigate docked at Glaze (Aldhibain, on
the Republic's southern fringe — pirate Bloodsea is two jumps
south-west via Alniyat; the Free Worlds are not adjacent and do not
exist as a government yet in 3013), captain in the brig, 250,000 credits, no loan — and **your real name**. The pilot
name you enter at creation is the name on your Navy record. Docked,
nobody knows. Lift off without clearance and the mutiny is discovered:
Republic reputation −100, and the Republic is at war with your real
name. Every Republic landing you manage ends in a security check —
every time, no roll, spoof or no spoof (bluff at long odds, bribe
250,000, or run). Free Worlds ports don't extradite mutineers and
don't care about the frigate; pirate, neutral, and Syndicate ports run
no Republic checks. South is Bloodsea, where the pirates recognize the
mutineer on sight and welcome you among their ranks — and where names
are bought. Your first assumed name ends the war; after that the
frigate is a paperwork problem (hull inspection) instead of a treason
problem. Sell the captain (1,500,000; Republic −50, Pirate +25),
release him (Republic +10), hand him to the Republic (good deed,
below), or keep him in the brig. There is no ransom path for the
captain — and if you sell or remove the Brig with him still in it,
he escapes in port and every option closes. Takeoff is not free: a Navy frigate —
your ship's own sister — with a gunboat on her flank is waiting in
Aldhibain. Running south immediately escapes with damage; standing
to fight a mirror match plus escort is costly and uncertain, and
capturing either ship is earned the hard way. Repairing and hiring
crew at Glaze before takeoff is allowed — nobody knows until you
lift.

There is a second way out, and it is the hard one: earn it back. If
your Republic reputation under your real name climbs back to 0 or
better before you ever buy papers — hours of pirate hunting on Republic
lanes while both sides shoot at you — the next Republic landing ends
the war by deeds: the warrant is withdrawn, the frigate's registration
is regularized under your real name, and no security check follows.
What amnesty does not give you is the forger's world: licenses, the
broker, and the rest stay shut until a first clean slate, because you
never bought a name.

## Playing with other mods

Fake ID is built to sit alongside other plugins. Load-tested together
on the current build: Pirate Expansion (merged, above), Boarding
Enhancements, Lost in Midnight, Better Vanilla Pirates, Shields Up,
Becca's Endless Expansion, Czartrak's Ship Pack, Human Ship
Expansion, Hand to Hand Outfits, and Animated Stars — no name
collisions with anything in this mod, and no Fake ID data errors.
Boarding gear from Boarding Enhancements and Hand to Hand Outfits
feeds the same vanilla boarding that produces this mod's captives;
the two gear mods overlap each other's outfit names (last loaded
wins), which is theirs to sort out, not a conflict with anything
here. Fake ID uses only standard screens — planet panel, job board,
conversations — so UI and graphics mods have nothing of its to
overlap.

## Credits

Fake ID 1.0 by Austin Forbes, 2026. GPL-3.0 (see `copyright`).
Endless Sky is by Michael Zahniser and contributors.

**With thanks to Evan, creator of the Businessman Mod** (2016), whose
work seeded this whole plugin: the original idea that a million credits
could buy you a new identity and a clean reputation came from
Businessman, and so did the shape of the business layer built on top of
it here — trade routes that can be disrupted and must be repaired in
person, merchant captains whose risk you can insure or route around,
loans that default and debts you can collect, sell, or forgive, named
elite mercenaries on salary, and stations run by policy. Those
mechanics were adapted and rewritten for Fake ID (affordability gates,
no payout on failure, identity-burn interactions), but the ideas are
Evan's, and this mod would not exist without his. Businessman's license
permits use and redistribution with credit; no sprites or map data from
it are included here.
