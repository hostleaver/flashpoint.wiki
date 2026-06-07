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

[Terje Skills Workshop Page](https://steamcommunity.com/sharedfiles/filedetails/?id=3649958397)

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
