# Gameplay Systems

This page covers the major mods and custom mechanics that most affect moment-to-moment play on Flashpoint.

## Medical System

The Inedia Medical System significantly expands injuries, symptoms, and treatment compared to vanilla DayZ. Learning its status icons and treatment options is important for survival.

- [Medicine Skill and Advanced Care](MedicineSkill)
- [Medical Visual Reference](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN)
- [Full Medical Guide](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Medicine-guide)

## Skills and Perks

The server uses a custom version of Terje's Skills mod. Your character starts weaker than a vanilla survivor but can gain experience and become considerably stronger.

The skills and perks interface is accessible through the inventory screen while holding an Old Book. Old Books are fairly common in residential locations.

- [Skills, Perks, Exact Effects, and XP Sources](Skills)

[Terje Skills Workshop Page](https://steamcommunity.com/sharedfiles/filedetails/?id=3649958397)

## Trapping

Traps can passively produce small game or fish after being placed with suitable bait. Hunting traps require Trapper I to craft, and higher Trapper ranks improve their chance of success.

[Trapping Guide](Trapping)

## Agriculture

Vegetables, cannabis, tobacco, and coca use the same horticulture rules. Biology improves fertilizer, pesticide treatment, and viable-seed recovery; greenhouse beds do not provide a hidden growth bonus.

[Agriculture Guide](Agriculture)

## Lockpicking

Locked loot chests can be opened with the correct key, breached with suitable tools, or picked with a Lockpick. **Lockpicking requires Locksmithing level 1.** Finishing the initial Pick Lock action consumes one Lockpick quantity and opens the minigame.

Press `E` while the moving marker is inside the highlighted section of the circle.

- You may watch the marker loop freely until your first input.
- The first `E` press commits you to the attempt.
- After committing, allowing the marker to pass completely through the highlighted section without pressing consumes an attempt.
- Three successful inputs open the chest immediately.
- Ending the minigame with one or two successes is a normal failure and leaves the chest locked.
- Ending the minigame after committing without any successes is a critical failure. The lock jams and that chest can no longer be lockpicked.

At Locksmithing level 1, the minigame provides three attempts. Level 2 provides one extra attempt, and level 3 provides two extra attempts, giving four or five attempts respectively to reach the three required successes.

The minigame has a five-minute timeout. Exiting or timing out before the first input does not jam the chest, although the Lockpick quantity used to begin the action is still consumed. After committing, exiting or timing out without at least one success jams the lock. A jam affects only lockpicking, so the correct key or physical breaching methods can still be used.

Mechanical safes are harder to pick without a usable Stethoscope equipped in the eyewear slot because their lock marker moves 50% faster. An equipped Stethoscope restores normal speed. Card safes are unaffected.

## Suppression

Bullets passing close to a player can cause short-lived visual and audio pressure. Suppression does not deal damage or drain stamina, but sustained near misses can narrow vision, muffle audio, and trigger tinnitus.

[Suppression Guide](Suppression)

## Explosive Disarming

**Disarming mines and explosives requires Demolitions level 1.** Starting a supported disarm action with a suitable tool opens the same timing minigame used for lockpicking.

At Demolitions level 1, the minigame provides three attempts. Level 2 provides one extra attempt, and level 3 provides two extra attempts. The tool is consumed or damaged according to its normal disarming cost.

## Loot Chest Breaching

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

## Tear Gas

Tear gas causes coughing and shock to unprotected players. Remaining exposed for several seconds can also cause vomiting. Gas landmines emit tear gas for roughly 90 seconds after activation.

## Other Interactions

- A powered Tactical GPS has an `Open Map` action and can be used while inside a vehicle.
- Surviving a standard or deadly EVR storm awards 100 reputation when Expansion Hardline reputation is enabled.
- Playing Cards open a local draw-one Klondike Solitaire game. It has no rewards, persistence, item consumption, or server-side state.
- Cigarette Cartons unpack into five full packs. Cigarettes can be moved individually into and out of supported packs. Cigarettes and cannabis joints have distinct risks and possible pain-relief effects; see [Medicine Skill and Advanced Care](MedicineSkill#smoking).

## DayZ Expansion

DayZ Expansion provides many of the server's larger systems, including currency, banking, traders, quests, enemy AI, and airdrops.

[DayZ Expansion Wiki](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki)

## Infected System

Inedia Infected changes infected behavior and capabilities. Infected can attack and damage vehicles, break through doors, and jump, climb, or crawl to reach survivors. The server also includes several special infected and mutants with unique threats and rewards.

[Infected and Mutant Guide](CustomInfected)

## Survival and Death

Survival is meant to matter. Several systems support this, including capture, respawn mechanics, and roughly doubled player health compared to vanilla.

Death is still costly. When a player dies, they lose 500 reputation points and 10% of their accumulated skill experience.

## Fast Travel to the FOG Outpost

Base Camp and the FOG Outpost refer to the main trader on the map.

You will need a smoke grenade, a working radio, food and water levels over 300 (at least yellow), and sleep level over 40%.

1. Activate the smoke grenade and drop it somewhere outside.
2. Equip and turn on your radio.
3. Stand near the grenade and look at it. You should get the prompt to "Return to Base."

Once activated, you will be moved near the FOG Outpost after five seconds if there are no enemy AI within 50 meters. Move away from the smoke grenade to cancel fast travel.

The trip consumes a large amount of food, water, and sleep energy. Eat and rest after arriving.

## Capture System

Players can sometimes be captured by enemy AI in situations where the AI would otherwise kill them.

1. The player is knocked unconscious with enemies nearby.
2. The player is restrained and stabilized. Bleeding is stopped, low health is restored to a minimum level, and food and water are set to yellow.
3. The player is moved to a secondary location, typically a holding area, and stripped of combat gear.

Each step advances after 10 seconds and is accompanied by a server notification. Once captured, the player and their friends must find a way to escape.

Enemies will not attack a restrained player. Infected and animals will still attack if they find them.

Removed gear is stored somewhere near the holding area. The item held when the player was knocked unconscious is likely gone or remains at the original location.

Friendlies can stop the capture process at any stage by moving within 50 meters of the unconscious player or eliminating all enemies within 20 meters.

To avoid capture, open the escape menu while unconscious and choose to respawn. This stops the process at its current stage.
