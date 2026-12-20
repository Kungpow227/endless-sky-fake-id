# Fake ID 1.0.2 beta

**Buy a new name, inherit a dead person's life, or disappear.**

An identity-forgery plugin for **Endless Sky 0.11.4** — 593 missions,
two alternative starts, two new governments. Reputation in vanilla is
forever. Here, names are bought and sold — and every name has a price,
a past, and people who remember it.

> **Content note:** this mod includes a deliberately narrow, deliberately
> dark brig/slave system (see below). It is entirely avoidable —
> nothing requires it — and the genuine exit is liberation, which the
> game rewards. If that content is not for you, you can play everything
> else in the mod without touching it.

![The forger reads you a dead aristocrat's dossier](docs/screenshots/deadman-aristocrat-dossier.png)
![Bloodsea's pirates recognize and welcome the mutineer](docs/screenshots/bloodsea-recognition-scene.png)
![Two inherited ships, two docks, two claim missions](docs/screenshots/asset-claim-missions.png)

## What's in it

- **The clean slate.** A Forged Identity (1,000,000 credits at pirate
  outfitters) resets your standing with all seven human governments to
  zero — the good reputation too. Tribute from worlds that feared your
  old name is cleared with it.
- **Dead Man's Papers (400,000).** Cheaper because they aren't blank.
  You inherit a real dead person's life: one of 360 names across nine
  profiles — nobody, wanted, runner, officer, heir, defector, explorer,
  bounty hunter, aristocrat. The forger reads you the whole dossier:
  who they were, who their friends and enemies are, what they owed.
  Sometimes you draw an aristocrat with a yacht at Martini and 500,000
  in inheritance. Sometimes you draw a runner the Syndicate wants
  erased, with a 500,000 lien attached. It's a gamble, and the
  identity ledger will read your dossier back any time. The forger asks
  once what kind of name fits your face, and remembers.
- **Inheritances you have to claim in person.** Rarely, the name owns
  property — a ship at a dock, a locker, a business stake that pays
  weekly only while you wear the name. Ownership isn't possession: you
  travel there and claim it, and the dockmaster may remember the
  original owner's face. Garage, dockmaster, and impound claims carry
  different risks; pushing a failed bluff at an impound can burn the
  identity. Burn the name before claiming and everything titled to it
  is gone for good. The warnings are explicit.
- **Hull recognition, owner-specific.** Your papers say civilian; a
  stolen Navy frigate says otherwise — but only to the Republic. The
  Free Worlds don't care about Republic frigates. Unlicensed Navy
  hulls risk recognition in Republic space (50% per landing, 15% with
  a Transponder Spoof, less with premium papers); unlicensed Militia
  hulls risk it in Free Worlds space. Forged licenses and clean
  registrations change the odds; parking the ship and landing without
  it avoids the roll entirely. A ship you bought legitimately is
  assumed registered to you — the problem is only ever a hull that
  isn't yours on paper.
- **Stolen Colors start.** A Republic frigate at Glaze, captain in the
  brig, your real name — the pilot name you enter at creation — on the
  treason dispatch. Lift off and the Republic is at war with *you*:
  every Republic landing is a security check until you buy an assumed
  name at Bloodsea, two jumps south-west through Republic space. Or
  earn it back the hard way: claw your Republic reputation to zero
  hunting pirates while both sides shoot at you, and the warrant is
  withdrawn by deeds — though the forger's doors stay shut until a
  first clean slate. Sell the captain, release him, or keep him in
  the brig.
- **Dead Man Walking start.** Bloodsea, a dead man's Sparrow, his
  debts — including to Mr. Salieri.
- **Mr. Salieri and the Family.** Debt jobs, a questline to made man,
  contracts, protection over named worlds. Or go undercover for the
  Navy, found a Freehold on dominated pirate worlds, and seize worlds
  under four banners depending on your standing. Republic and Free
  Worlds seizure flags are strict-gated on actual service — forged
  licenses alone don't earn them.
- **A business layer on forged paper.** Trade routes that get
  disrupted and must be repaired in person, merchant captains whose
  risk you can insure, loans that default into collection contracts,
  an elite mercenary on salary (her contract is with the name you're
  wearing — burn it and she's gone), stations run by policy, stocks,
  gambling, smuggling into Republic space, witness protection out of
  it. Passive income shares one cooldown; failure never pays out.
- **The brig.** Captives can be ransomed or sold; bought people can be
  kept in a Brig (required outfit, four per Brig, flagship only) and
  put to work offsetting crew wages — roughly 350 days to break even,
  before anything goes wrong. Past certain ratios to your real crew,
  tension escalates at every landing toward a mutiny you fight,
  surrender to, or bribe off; warnings come first, and you can always
  respond by freeing people, selling them on, or hiring more crew.
  Lawful inspections can discover them; Poisonwood, liberated from
  slavery in 2985, is far worse. Pirate ports tolerate it, which is
  its own horror. A Freehold faces a legitimacy crisis; the Salieri
  Family just taxes it. The genuine exit is liberation, with
  reputation consequences in daylight.

![Amnesty by deeds — the hard way out](docs/screenshots/amnesty-by-deeds.png)
![The identity ledger](docs/screenshots/cleanup-argosy-ledger.png)

## Install

1. Download `fake-id-v1.0.2-beta.zip` from the
   [Releases](../../releases) page.
2. Extract it **into your Endless Sky `plugins` folder itself**. The
   zip already contains a `fake-id/` folder, so you should end up
   with:

   ```text
   plugins/fake-id/data/fake-id.txt
   plugins/fake-id/about.txt
   plugins/fake-id/README.md
   plugins/fake-id/images/...
   ```

3. **Folder-nesting pitfall:** do not create `plugins/fake-id/`
   yourself and extract into it. That produces
   `plugins/fake-id/fake-id/...`, the game does not load it, and
   nothing in this README will happen. If the mod seems absent, check
   for the double folder first.
4. Start the game. Fake ID appears in the plugin list; the two
   alternative starts (Dead Man Walking, Stolen Colors) appear under
   New Pilot.

Start fresh: saves from older builds keep their old flags, and fixes
are not retroactive. The detailed manual — odds, prices, systems, and
how to rename your pilot save to match new papers — is in
[`fake-id/README.md`](fake-id/README.md).

## Compatibility

Tested loading clean in Endless Sky 0.11.4 alongside Pirate Expansion
and a stack of popular mods (Better Vanilla Pirates,
Boarding-Enhancements, Becca's Endless Expansion, Shields Up,
Eternals), with no mission/outfit/government/ship/planet name
collisions, and asset-claim and business jobs spot-checked under the
full stack. Note: Pirate Expansion's own "Slave" outfit and slave
missions are a separate system — the two don't feed each other, and
its outfit doesn't count toward Fake ID's Brig population.

## Known limitations (beta honesty)

- Menu load is noticeably slower with 593 generated missions.
- The Dead Man draw is reload-fragile: save-scumming the job board
  can re-roll your inheritance. Consider it a gentleman's agreement.
- The identity ledger shows your brig ratio *band*, not exact
  numbers — conversation text can't interpolate condition values.
- Endless Sky can't rename your pilot mid-save; the manual explains
  the optional save-file edit.
- A few design calls are still open and feedback is genuinely
  welcome: an 800k smuggling job available on day one of Stolen
  Colors, what should happen to the captain if you sell the Brig,
  and some job geography.

Feedback welcome — especially edge cases where identities, assets, and
governments collide. That's exactly what the beta is for. Please
include your game version, other plugins, and what you were wearing
(name, hull, and Brig population) when it broke.

## Credits

Fake ID by Austin Forbes.

With thanks to **Evan, creator of the Businessman Mod (2016)**, whose
work seeded this whole plugin: the original idea that a million
credits could buy you a new identity came from Businessman, and so
did the shape of the business layer — route disruption and repair,
merchant risk, loan defaults and collection, elite mercenaries,
station policy. Those mechanics were adapted and rewritten here with
credit, per its license; no Businessman sprites or map data are
included. The ideas are Evan's, and this mod would not exist without
his.
