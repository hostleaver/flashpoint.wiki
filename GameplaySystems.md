# Gameplay Systems

Practical answers for exploring, opening loot, travelling, and surviving setbacks.

[Locks](#lockpicking) | [Breaching](#loot-chest-breaching) | [Reports](#investigation-reports) | [Radar racks](#radar-equipment-racks) | [Fast travel](#fast-travel-to-the-fog-outpost) | [Death](#survival-and-death) | [Capture](#capture-system)

## Medical System

Injuries need the right treatment. Start with [Medicine](MedicineSkill) for first aid, examination, and surgery, or the [medical icon guide](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN) for unfamiliar symptoms.

## Skills and Perks

Hold an **Old Book** and open your inventory to spend perk points. Skill levels give automatic bonuses; perks unlock specialties. See [Skills and Perks](Skills).

## Trapping

Traps can passively produce small game or fish after being placed with suitable bait. Hunting traps require Trapper I to craft, and higher Trapper ranks improve their chance of success.

[Trapping Guide](Trapping)

## Agriculture

Vegetables, cannabis, tobacco, and coca use the same horticulture rules. Biology improves fertilizer, pesticide treatment, and viable-seed recovery; greenhouse beds do not provide a hidden growth bonus.

[Agriculture Guide](Agriculture)

## Investigation reports

Find **Folded Notes** on some civilian infected, or use **Investigate** with empty hands at office desks inside police stations. Each station provides one note per restart, shared between players.

Hold a note and use **Unfold**, then read the report. It can lead to a locked container or abandoned vehicle. Bring opening tools or the missing vehicle parts it lists.

- Coordinates are **east, then north**: `0650 0420` marks a 10-metre square. Keep leading zeros.
- Follow a revealed lead **before the next restart**. Reports describe a snapshot; vehicles can move and container locations may change.
- A note kept folded survives a restart and chooses its destination when unfolded. Reading an opened report again does not refresh it.

## Radar equipment racks

Use **Investigate** with empty hands on equipment racks inside the Tisy radar building. Hold for three seconds to recover one random reward: a **blank Cassette Tape**, **1 Circuit Board**, or **2 Cabling**. Each outcome has an equal chance, and the reward is placed directly in your hands.

Each of the building's eight racks can be searched once per server restart, shared between all players. Searching the same rack again gives nothing; another rack has its own reward. If the reward cannot be created, the rack remains available.

## Lockpicking

You need a **Lockpick and Locksmithing I**. Starting the minigame consumes one Lockpick quantity.

Press **E** while the marker is inside the highlighted area. **Three successes** open the chest. Ranks I / II / III give **3 / 4 / 5 attempts**.

- Watch freely before your first input. Once you press E, passing through the target area without an input uses an attempt.
- Finish with one or two successes: the chest stays locked and you can try again.
- Finish with **zero successes after committing: the lock jams**. Exiting or timing out also counts. Keys and physical breaching still work.

A usable **Stethoscope in the eyewear slot** makes mechanical safes easier to pick. Card safes are unaffected.

<details>
<summary>Exiting and timeout</summary>

The minigame times out after five minutes. Leaving before your first input does not jam the chest, but the Lockpick quantity has already been spent. After your first input, leaving with zero successes jams it.

</details>

## Suppression

Incoming fire, explosions, and your own gunfire can affect vision and hearing. Use cover and a non-ruined M32 or COMTAC3 headset. See [Suppression and Hearing](Suppression).

## Explosive Disarming

You need **Demolitions I** and a suitable disarming tool. Supported explosives use the timing minigame: ranks I / II / III give **3 / 4 / 5 attempts**. The tool is consumed or damaged according to the interaction. Treat failed disarming as dangerous.

## Loot Chest Breaching

Use a **Crowbar, Ice Axe, or Tactical Axe** to force a lock, or a **Sledgehammer** to break it. Repeated attempts weaken the chest and wear the tool. Breaching is noisy, tiring, and damages the contents; forcing is gentler than a sledgehammer.

A **Blowtorch** weakens a chest but does not open it. Finish with a physical breaching tool. Keys and successful lockpicking avoid breaching damage.

<details>
<summary>Tool costs, success chances, and explosive breaching</summary>

Locked loot chests can also be opened with physical breaching tools:

- **Force Lock:** Crowbar, Ice Axe, or any Tactical Axe variant. This takes eight seconds.
- **Break Lock:** Sledgehammer. This takes one second.

Until a chest reaches the automatic-success threshold, every attempt damages a normal chest by 20% of its maximum health or a safe by 10%.

- A pristine non-safe chest has a 50% success chance. The chance increases as the chest loses health.
- A pristine safe cannot be forced open on the first attempt. Its chance increases after it has been damaged.
- At 30% health or below, the next physical breach attempt succeeds automatically.
- Force Lock tools gain a larger success bonus from existing damage and are gentler on the contents.
- A successful Force Lock breach leaves contents Worn, with a 30% chance for each item to become Damaged.
- A successful Sledgehammer breach leaves contents Damaged, with a 40% chance for each item to become Badly Damaged.

Every completed attempt also damages the tool, whether the lock opens or holds:

- Crowbar: 50 durability.
- Ice Axe: 15 durability.
- Tactical Axe: 15 durability.
- Sledgehammer: 15 durability.

All physical breach tools consume stamina and sleep energy, create noise, and can injure a tired operator. Force Lock consumes resources at both the start and end of the action. Do not begin repeated attempts while exhausted.

A Blowtorch can weaken a locked chest without opening it. Each one-second cycle removes 2% health from a normal chest or 1% from a safe, stopping at 30%. A physical breaching tool is still needed to finish the breach.

### Explosive Breaching

- A Satchel Charge always opens a supported chest and leaves it at no more than 20% health.
- Plastic Explosive always opens a non-safe chest. Against a safe it has a 70% chance to open it and leaves the safe at no more than 30% health even on failure.
- Explosives leave safe contents Worn, with a 30% chance of Damaged. Contents of other chests become Badly Damaged, with a 40% chance of Ruined.
- Satchel Charges and Plastic Explosives can both unlock and open supported KlimaX security doors.

</details>

## Tear Gas

Tear gas causes coughing and shock to unprotected players. Remaining exposed for several seconds can also cause vomiting. Gas landmines emit tear gas for roughly 90 seconds after activation.

## Other Interactions

- A powered **Tactical GPS** can open the map, including inside a vehicle.
- Surviving an EVR storm awards **100 reputation**.
- **Playing Cards** let you play Solitaire. For dice and chess, see [Tabletop Games](CustomCrafting#tabletop-games).
- Refill cigarette packs by combining them with loose cigarettes. Smoking has [health costs](MedicineSkill#smoking).

## DayZ Expansion

Currency, banking, traders, quests, AI, and airdrops use server-specific settings. Follow the in-game task and trader requirements. The [Expansion wiki](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki) is a general reference.

## Infected System

Infected can damage vehicles, break doors, and climb or crawl to reach you. Special infected need different tactics. See [Infected and Mutants](CustomInfected).

## Survival and Death

Death costs **500 reputation and 10% of accumulated skill XP**. Purchased perks remain recorded, but ranks above your reduced skill level stop working until you recover that level. A deployed sleeping bag offers a personal respawn point with a **30-minute cooldown**.

## Fast Travel to the FOG Outpost

This returns you to the **FOG Outpost**, not your own base.

1. Eat, drink, and rest first: you need at least **300 energy, 300 water, and 40% sleep**.
2. Activate a smoke grenade and drop it **outdoors**.
3. Hold a working, switched-on **radio**, look at the smoke, and hold **Return to Base Camp**.
4. Stay within **5 metres** of the smoke during the five-second departure countdown. Hostile AI within **50 metres** prevent travel.

**The trip costs 100 reputation**, uses up to 1,000 energy and water, and leaves you at **14% sleep**. Plan to eat, drink, and rest on arrival. Moving away from the smoke cancels the trip.

## Capture System

Enemy AI can capture an unconscious player. After a preparation delay, they restrain and stabilize you, then transport you to a holding area and remove combat gear.

A conscious teammate can interrupt capture by coming within **50 metres**, or by eliminating the hostile AI within **20 metres**. React quickly when the notifications appear.

After capture, look nearby for your confiscated gear and find a way out. The item you held when knocked unconscious may remain at the original location. Restrained players are still vulnerable to infected and animals.

Choosing to respawn while unconscious ends the capture attempt and kills your character.
