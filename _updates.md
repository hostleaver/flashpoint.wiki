# Historical Development Notes

This is an archive of older development changes, not a current player guide. Start with [Home](Home) or [Gameplay](GameplaySystems) for current instructions.

<details>
<summary>Read archived development changes</summary>

## 2026-05-01 01:28:21 +03:00

Commit window: `hl_salvage_weapons` commits `8fd079c` through `d9e72be`. `updates.md` had no previous entries, so the start point was the first mod commit newer than the wiki repo commit `b310c45` from `2026-04-25 09:53:25 +03:00`.

Additional mod scan: the mod working tree after `d9e72be` is also included in this same update. This pass only covers `hl_salvage_weapons`; DayZServer mission/profile config changes were intentionally left for a later pass.

### Drone Systems

- Added the powered tactical controller path around `ExpansionHLTacticalGPS`. The grey, black, and ranger green variants can pair, unpair, connect to, and control supported drones while consuming an attached `BatteryD`.
- Added the `CargoDrone`/`CargoDroneKit` logistics drone. It is a heavy, deployable drone with two drone battery slots, `ExpansionHydraulicHoses`, an optional `FOG_TarsierSlot`, and a `DroneCargo` attachment slot.
- Added `SimpleDrone`/`SimpleDroneKit` as a lighter utility drone. It has four battery slots, deploy/place behavior, two-handed handling, no drone NVG mode, and a `DroneExplosives` payload slot.
- Extended `ReconDrone` with optional `FOG_TarsierSlot` optics and `VestGrenadeD` payload support. `FOG_Tarsier` is now the drone optical module and gates drone night vision use when present and not ruined.
- Reworked drone control behavior in `hl_drones_129_fix.c`: synced movement and aim input, fast/slow modifiers, powered controller checks, stopped-drone pickup rules, runtime attachment locking, fall damage, cargo drop damage, and battery drain.
- Added drone hazard integration for Expansion AI and Inedia infected. Drones can pulse AI/infected reactions with configurable radii, pulse intervals, target lifetime, far-reaction chance, flee distances, and AI aim miss height from `DronesConfig`.
- Expansion AI now uses a drone-specific LOS check for hazardous drones. Unoperated drones do not provoke West-faction Expansion AI by default, while operator hostility still controls reactions when a player is flying the drone.
- Cargo drone special action now uses `ExpansionHydraulicHoses` to pick up compatible ground cargo into `DroneCargo` or drop attached cargo below the drone. Drops damage the cargo and contained items based on fall distance, and successful cargo actions wear the hydraulic hoses.
- Added client-side feedback when the cargo drone special action is triggered with usable hydraulic hoses, or when a powered `SimpleDrone` starts a non-explosive payload drop. Drone disassembly now refuses to pack drones that still have `DroneExplosives` or `DroneCargo` attachments.
- Reduced drone fall impact damage and reduced `CargoDrone` health transfer to attachments, making crashes less punishing to mounted systems and cargo than the previous pass.
- Added or exposed `DroneCargo` compatibility on several storage items, including field storage, cooler-style storage, travel bags, and medical bags. Any new cargo item intended for logistics drone transport needs the `DroneCargo` inventory slot.

### Drone Power And Payloads

- Added `hl_battery9v_high_capacity`, a 100-unit 9V battery using `data/hl_9v_high_capacity_co.paa`.
- Added `hl_rig_power_unit`, a 200-unit heavy drone battery for drone battery slots. It can be repaired with electronics kits and creates an immediate `TF_PhosphorusGrenade` reaction when ruined.
- Added `hl_battery_pack` support for unpacking four 9V batteries, with a chance for the high-capacity variant.
- Added `HL_DronePayload_HE` and the `Assemble HE Payload` recipe. A pinned `RGD5Grenade` or `M67Grenade` plus pristine `Plastic_Explosive` produces a drone-ready HE payload using plastic explosive ammo behavior.
- Added `DroneExplosives` as a payload inventory slot. `AmmoBox` and `WaterproofBag_ColorBase` can now be mounted there, giving the Utility Drone an explicit payload carrier path.
- `SimpleDrone` special action now deploys the `DroneExplosives` attachment: plastic explosive arms and ruins the drone batteries, grenade payloads are unpinned and dropped, and non-explosive payloads are dropped with the same fall-damage handling used by drone cargo.

### Salvage, Fuel, And Materials

- Added `ActionHLWeldMetalPlate` to blowtorches. Players can convert 80 quantity of `rag_baseitems_metal_sheet` into one vanilla `MetalPlate`.
- Updated `ActionSalvageCarPart` so grounded `CarDoor` parts salvage into one `MetalPlate` plus random stacks of `rag_baseitems_metal_sheet`, with output health inherited from the source part.
- Added `ScrapCanisterRecipe`: hacksaw plus `CanisterGasoline` produces 40 quantity of `rag_baseitems_metal_sheet` and damages the hacksaw.
- Reworked `ActionHLSiphonFuel` for cars and boats. It respects Expansion vehicle locks, only fills valid gasoline containers, uses actual drained fuel, and synchronizes the vehicle after siphoning.
- Patched vanilla fill fuel handling for cars and boats so fuel transfer updates vehicle state consistently after the action completes.

### Explosives And Breaching

- Added `ActionHLPackSatchelCharge` to `ExpansionCodeLock`. A valid pristine or worn bag containing exactly four pristine, empty `Plastic_Explosive` items can be packed into an `ExpansionSatchel`; the bag and code lock are consumed.
- Added KlimaX T1 satchel breach behavior. `Land_KlimaX_T1Door` opens all doors after taking `ExpansionC4_Ammo` explosion damage.
- Fixed Expansion satchel/explosive cleanup so the armed timer and sound stop after detonation on both server and clients.
- Added `Consolidate Plastic Explosive`, which consumes one non-pristine, non-ruined `Plastic_Explosive` to improve another non-pristine, non-ruined `Plastic_Explosive`.
- Cleaned `ExpansionSatchel` hand presentation and removed the temporary `ExpansionSatchel1`/`ExpansionSatchel2` config test variants.

### Intel And Research Items

- Added a medical research paper chain in `hl_intel`: `hl_intel_sciencePapersPile`, `hl_intel_sciencePapersMess`, `hl_intel_scienceIndexPage`, and `hl_intel_sciencePapersCompiled`.
- `hl_intel_sciencePapersPile` is a static, non-takeable world object. Players can collect it into `hl_intel_sciencePapersMess`.
- Using `hl_intel_scienceIndexPage` on either the pile or mess compiles the set into `hl_intel_sciencePapersCompiled`.

### Quest And Task UI

- Expansion quest lists now hide cooldown quests on the client during normal quest display checks, reducing false availability for repeatable tasks.
- The Expansion quest log view is relabeled to `Task Log` in the menu.

### Storage And Inventory Rules

- Tightened `hl_field_storage_crate`, `hl_pallet_storage`, and `hl_pallet_storage_idap` behavior. Closed or attached field storage hides and blocks cargo/attachment access, while the code lock slot remains accessible when closed.
- Added mission UI handling so nested cargo and attachment panels stay hidden when items are inside locked field storage or under `hl_weapons_crate`.
- Updated `rag_baseitems_ammo_cleaner` into a resource-driven ammo repair station. It processes repairable `Ammunition_Base` stacks in cargo, consumes 10 units of `DisinfectantAlcohol` per 10 second cycle, and locks cargo while running.
- Added nested clothing safeguards for travel bags, `SmershBag`, and raincoats. Empty clothing can persist in those bags, while raincoat-on-raincoat body nesting is blocked.
- Activated `NBCBagRecipe`: a raincoat plus 50 units from a `SewingKit` or `LeatherSewingKit` crafts `WaterproofBag_NBC`.
- `WaterproofBag_ColorBase` is now a proper container base with 5x4 cargo and can mount to `DroneExplosives`, so NBC bags and related waterproof bags can function as payload carriers.

### Weapons, Repairs, And Equipment

- Added the `mx_CompactAR` prototype behavior with a `BatteryD` powered stabilizer. When charged, recoil is reduced heavily and the battery is drained per shot.
- Added `HL_firearmsMaintenanceKit`, a larger, longer-lasting firearm service kit.
- Added the rifle `Tighten Screws` repair recipe. `Rifle_Base` items at damaged level can be improved with a `Screwdriver` or `FOG_Strongarm_Knife`; the tool takes wear.
- Updated the magazine `Tighten Screws` recipe to also accept `FOG_Strongarm_Knife`.
- Added chest-style hand animation fallback for knife attachments that are not mounted under hips or feet.
- Added or tightened attachment restrictions for several firearm parts, including Zastava M21 stocks/handguards and G36/RPK/SR25 bipod behavior.
- Added `TF_AK_Rotor43Suppressor` AK muzzle compatibility and a script guard so it cannot attach when the AK bayonet slot is reserved or occupied.
- Renamed vanilla-pattern rifles to surplus variants for gameplay clarity: `M4A1`, `AKM`, `AK74`, and `AKS74U`. `AKM` now explicitly accepts the TF polymer, steel, and bakelite AKM magazines.
- Added inventory offset fixes for 40-round TF AKM magazines.

### Infected And Encounter Loot

- Added gear scripting for `ZmbM_usSoldier_Officer_Woodlands`. The officer can carry `HL_document_folder`, 5.56 ammunition, a Livonian beret, coyote plate carrier gear, and an `Expansion_G36` on a rifle sling.
- Expanded scripted military and police infected loadouts with randomized vests, headgear, backpacks, radios, grenades, pistols, and slung weapons. This affects the custom `*_hl` infected classes rather than vanilla infected globally.
- Added `ZmbM_NBC_Yellow_hl` cleaner gear setup with damaged oxygen tank and plate carrier attachments.

### AI Combat Behavior

- Expansion AI now keeps an armed post-combat alert state for a short window after losing its last meaningful target, with a chance to keep aiming toward the last target position.
- Expansion AI now raises and aims toward the last known player position while searching after LOS loss when the remaining threat is high enough.
- Added a short randomized opening-fire delay for Expansion AI when first gaining LOS on a player, with tighter delays at close range and longer delays at medium or long range.

### Designer Review List

- New or newly gameplay-relevant classes to review for economy, spawns, traders, and quests: `CargoDroneKit`, `CargoDrone`, `SimpleDroneKit`, `SimpleDrone`, `FOG_Tarsier`, `ExpansionHLTacticalGPS`, `ExpansionHLTacticalGPS_Grey`, `ExpansionHLTacticalGPS_Black`, `ExpansionHLTacticalGPS_RG`, `hl_battery9v_high_capacity`, `hl_rig_power_unit`, `HL_DronePayload_HE`, `WaterproofBag_NBC`, `hl_intel_scienceIndexPage`, `hl_intel_sciencePapersPile`, `hl_intel_sciencePapersMess`, `hl_intel_sciencePapersCompiled`, `HL_firearmsMaintenanceKit`, `TF_AK_Rotor43Suppressor`, and `mx_CompactAR`.
- Drone logistics depends on `DroneCargo` slot support. Any storage item intended for drone transport should be checked for slot position, weight, and drop-damage implications.
- Utility drone payload gameplay depends on `DroneExplosives` slot support. Payload candidates should be reviewed separately from heavy logistics cargo.
- Drone/AI tuning now depends on the new `DronesConfig` knobs for Inedia reaction, Expansion AI reaction radius, flee behavior, target duration, pulse timing, far reaction chance, and AI aim miss height.
- Expansion AI combat feel should be reviewed around the new post-combat alert, LOS-lost search alert, and opening-fire delay behavior.
- `hl_rig_power_unit` is intentionally volatile on ruin. Avoid placing it in low-tier loot pools unless the phosphorus reaction is desired there.

### Mission And Profile Configs

Commit window: `DayZServer` commit `d2291a4` from `2026-04-25 13:48:09 +03:00`, filtered to `mpmissions/dayzOffline.enoch` and `profiles_livonia` according to the repo `.gitignore`.

- No committed `mpmissions/dayzOffline.enoch` changes were present in the scan window.
- `profiles_livonia/ExpansionMod/Traders/FOG_Supplies.json` added `FOG_Small_Patch_FORWARD2` to the FOG supplies trader list at price `0`.
- There are additional uncommitted changes currently present under both mission/profile paths. They were not included in this documentation entry because the procedure scans committed changes from the selected boundary.

## 2026-06-21 14:57:33 +03:00

Commit window: `hl_salvage_weapons` commits `228bc54` through `559d54a`, covering all commits after the previous update's final documented commit `d9e72be`.

Additional mod scan: the current `hl_lootchests` working tree is included because it contains the latest lootchest and security-door behavior discussed below. Those items are identified as current working-tree functionality where relevant.

### Skills And Progression

- Added the `MEDICINE` Terje skill tree with First Aid, Clinical Examination, Trauma Assessment, Pain Assessment, Infection Screening, Pharmaceuticals, Wound Closure, Projectile Extraction, and Internal Bleeding Control progression.
- Added the `TECHNICAL` Terje skill tree with Fabrication, Mechanics, Chemistry, Gunsmithing, Locksmithing, Electronics, Demolitions, Computers, Communications, and Piloting progression.
- Added technical papers, technical magazines, medicine books, immunity books, EOD/defusal tools, and medical tools to support the new progression paths.
- Added `Clinical Examination` on other players. Report detail scales with the medical perks and can cover physical condition, blood, bleeding, trauma, fractures, deep wounds, retained bullets, internal bleeding, pain, medication masking, fever, and illness categories.
- A usable `TerjeStethoscope` in hands or the eyewear slot shortens clinical examinations, improves some report detail, and takes wear from use.
- Added `Inspect Vehicle`, which requires Mechanics level 1 and a working light in hand. Higher Mechanics levels expand the report from overall/start condition to engine, electrical, fuel, cooling, and aircraft-specific systems.
- Added a Piloting perk gate to helicopter engine start for the driver.
- Added skill-aware surgical-tool behavior, surgical-kit refill support, and Inedia pain/infection restrictions around medical treatment.
- Push-ups can now train Terje Strength when the player has enough energy, hydration, general stamina, and sleep; the exercise consumes those resources.
- Lockpicking now requires Locksmithing level 1. Disarming explosives now requires Demolitions level 1.
- Locksmithing and Demolitions level 2 grant one additional minigame attempt; level 3 grants two additional attempts.
- Mechanical safe lockpicking is deliberately faster and harder without a usable stethoscope equipped in the eyewear slot. A stethoscope in that slot restores the normal lock rotation speed; holding one in the hands does not help, and card safes are excluded.

### Lootchests, Locks, And Breaching

- Expanded the CJ LootChests integration with synchronized lockpick jam state, skill gates, defusal-tool handling, disarm minigame targets, and custom trapped lootchest support.
- Added `HL_LootChest_SupplyCrate`, `HL_LootChest_SafeMini`, `HL_LootChest_Gunrack`, `CJ_LootChest_Locker_Yellow`, `HL_CJ_ArmedBearTrap`, and supporting custom textures/models.
- Manual chest breaching now damages the chest per attempt instead of immediately forcing it to 20% health. Normal chests lose 20% maximum health; safe-type chests lose 10%.
- Normal chests retain a 50% pristine breach chance, with odds increasing as health falls. Safes begin at 0% pristine chance. Any chest at or below 30% health breaches automatically.
- Crowbars use a 1.25 health-based success multiplier and preserve contents better: successful attempts leave cargo Worn or, 30% of the time, Damaged.
- Sledgehammers use the base success curve and are harsher on cargo: successful attempts leave cargo Damaged or, 40% of the time, Badly Damaged.
- Crowbar and sledgehammer attempts create substantial Inedia stamina/sleep costs, noise, and fatigue-dependent injury risks. The crowbar taxes the player at both the opening and closing pulse of its attempt.
- Sledgehammer `Break Lock` progress is currently one second in the working tree.
- Current working-tree blowtorch support adds `Weaken Lock`: every one-second cycle removes 2% maximum health from normal chests or 1% from safes, stops at 30%, and never opens the chest by itself.
- `ExpansionC4_Ammo` now breaches any supported lootchest and leaves the chest at 20% health.
- `Plastic_Explosive_Ammo` always breaches non-safe chests. Against safes it deals the scripted reduction to 30% health and has a 70% chance to breach.
- Explosive breaching damages contents. Safe contents become Worn with a 30% chance of Damaged; other chest contents become Badly Damaged with a 40% chance of being Ruined.
- Current working-tree lootchest FragGrenade armor is reduced to `0.01` across the relevant patched class branches so explosion hits can reach the scripted `EEHitBy` breach handler without normal blast damage destroying the chest.
- `Land_KlimaX_T1Door` can now be breached by either `ExpansionC4_Ammo` or `Plastic_Explosive_Ammo`. A breach unlocks and opens all doors, breached doors reopen if closed, and the event alerts infected within 100 meters.
- Current working-tree compact safes have a local vicinity-inventory exception for nearby opened safes embedded in walls. The native server distance check still controls actual inventory operations.
- Current working-tree compact safes spawn a scaled `HL_SafeMini_back` cosmetic when opened, hiding wallpaper or wall interiors visible behind wall-mounted safes.

### Crafting And Material Processing

- Added the `hl_crafting` addon with Processing Barrel, Organic Sludge, Oil Slurry, Chemical Reagents, Mineral Residue, Crafting Supplies, Workbench Kit, Workbench, and Chemistry Scale classes.
- An empty, dry `Barrel_ColorBase` plus `MetalWire` crafts `hl_processing_barrel`. The processing barrel consumes water, rotten meat, and rotten non-meat food to produce Organic Sludge; other food states are ignored.
- The Processing Barrel currently uses a three-second processing tick even though its source comment identifies five minutes as the intended live-server value. This needs production balancing before broad deployment.
- Reworked wood processing: a log and saw produce two `ExpansionLumber1_5`; lumber and a saw produce planks; supported RaG machinery processes logs into lumber and lumber into planks. The vanilla plank recipe is unregistered.
- Added or updated recipes for cleaning empty cans, salvaging cans, dismantling RF solar panels, de-crafting burlap sacks, rebinding damaged skillbooks, archiving books, packing cigarettes, and the pallet/boomlay construction family.
- Added `Schematics` as a technical crafting/quest item compatible with the RaG workbench path.

### Quest And Task Systems

- Added an in-game tactical GPS map action and mission UI path.
- Added weighted collection objectives. Alternative item classes can contribute different values to one shared target, with aggregate HUD progress and weighted cleanup on completion.
- Expanded target objectives with weighted kill values, allowed damage zones, position/range constraints, and fallback kill attribution.
- Added custom timer action objectives.
- Added `SupportOnly` AI-camp objectives, allowing support encounters to spawn and complete without normal kill-clear logic.
- Added AI VIP escort support with configurable spawn radius, faction, stance, lootability, persistence position, and a player `Follow`/`Wait` toggle action.
- Added quest lifecycle hooks for cancellation cooldowns, quest-giver display names, inventory exit behavior, reward configuration, and task-log presentation.
- Added field interactions for reporting bodies, submitting recommendations, and handing materials to the quartermaster.
- Surviving an `EVRStorm` or `EVRStormDeadly` awards 100 Expansion Hardline reputation when that reputation system is enabled. `RSRQuestEVRStorm` provides a quest-specific EVR event with a two-minute initialization phase.

### Intel And Paperwork

- Added Tasking Sheet variants for general, hunt, and support assignments.
- Added Blank Paperwork, Completed Paperwork, Corrected Paperwork, Stacked Paperwork, and Recommendation items with write, correct, and compile flows.
- Added paperwork and recommendation submission actions for quest/task use.
- Expanded the operational-document set with requisition folders, after-action reports, IDAP reports, shipping manifests, GPS trackers, printed tokens, and supporting document storage/slots.

### AI, Creatures, And Hazards

- Further tuned Expansion AI opening-fire delay, last-known-position aiming, and post-combat alert behavior.
- Added the Shaman AI faction and supporting faction behavior.
- Mutant dog melee attacks now have a 35% chance to force the player prone through a temporary five-second leg break when the player is otherwise eligible.
- Added `hl_GasLandMineTrap` and `hl_ArmedGasLandMineTrap`. Triggered mines emit an Expansion tear-gas zone for 90 seconds, synchronize smoke/sound, attract AI through noise, persist active state, and delete after their end phase.
- Expansion tear gas now makes unprotected players vomit after sustained exposure in addition to coughing and shock effects.
- Added or adjusted custom monster behavior, sleeping-dog handling, Kontroler radio management, artillery behavior, and encounter-specific equipment support.
- Expansion AI defensive smoke is not active. The implementation remains fully commented out after runtime smoke activation tests failed; it should not be treated as live gameplay.

### Minigames And Consumables

- Added `hl_playing_cards` and a fully client-side Klondike draw-one solitaire minigame. It supports stock draw/redeal, legal tableau and foundation moves, moving tableau runs, automatic flips, and new deals.
- Solitaire has no server RPCs, rewards, item consumption, persistence, or drag-and-drop yet.
- Added cigarette cartons and refillable cigarette packs. Cartons unpack into ten full packs, players can transfer cigarettes into or out of packs, and the old conflicting pack recipes are disabled.
- Extended cigarette smoking with item wear and health/hydration penalties.
- Added sealed `hl_vodka` and `hl_plumBrandy` bottles that convert to full usable drink containers when opened.
- Reworked canned food presentation around Canned Stew and reusable empty cans, including cleaning and salvage recipe paths.

### Weapons, Equipment, And Vehicles

- Added the `hl_svd_nvg_scope` with dedicated optic behavior and camera support.
- Added G36C flashlight actions, a flashlight shadow fix, M14 DMR bipod support, and PVS-14 NVG handling.
- Added Expansion code-lock compatibility to the RaG hunting cabin.
- Added vehicle inventory-access compatibility, battery-charger wear, RF solar-panel dismantling, and non-weapon melee-slot fixes.
- Added green NBC clothing textures, Vympel/Spetsnaz equipment support, MSP baseball-cap handling, and several encounter/loadout-oriented item patches.

### Designer Review List

- Review economy, trader, lootchest, and quest placement for `hl_DefusalKit`, `hl_eodtoolkit`, `TerjeStethoscope`, technical/medicine books, `hl_technical_paper`, `hl_technical_magazine`, `HL_LootChest_SupplyCrate`, `HL_LootChest_SafeMini`, `HL_LootChest_Gunrack`, `hl_GasLandMineTrap`, `hl_playing_cards`, cigarette packs/cartons, sealed spirits, and the `hl_crafting` material chain.
- Balance manual-breach costs and odds together. Crowbars are more reliable and gentler on cargo but currently pay resource costs at both action pulses; sledgehammers are faster and more destructive.
- Balance explosive access against outcomes: satchels are guaranteed against safes and leave the container at 20%, while a single plastic explosive leaves a safe at 30% but succeeds only 70% of the time.
- Review the Processing Barrel tick before live economy use; its present three-second cycle is a development-scale value.
- Treat blowtorch chest weakening and compact-safe backing as working-tree functionality until those files are committed.
- Defensive AI smoke remains disabled and must not be added to AI loadout expectations.

### Mission Config Analysis: `dayzOffline.enoch`

Commit window: `DayZServer` commits `a16b15a` through `16488dd`, the relevant mission/profile commits after the previous entry's boundary `d2291a4`.

- The Livonia mission received 46 committed file changes across editor compositions, Central Economy XML, territory files, Expansion maps/settings, and custom RSR economy definitions.
- Added or revised major compositions including the FOG FOB, Sila factory, smugglers barge, Henrykow garrison, Swarog SSG, and Wolfenstein locations.
- Added mutant-dog territories and retuned wolf/infected territories, event spawns/groups, custom events, spawnable types, and clothing/consumable/enemy/infrastructure/medicine/tool/valuable/weapon economy pools.
- Updated Expansion AI patrols, base-building/map settings, trader maps, weather, and mission initialization/Hardline-related configuration.

### Profile Config Analysis: `profiles_livonia`

- The profile tree received 334 committed file changes. Most of the work is an Expansion Quest redesign plus associated loadouts, markets, traders, AI settings, Terje settings, lootchests, minefields, drones, vehicles, and infected-AI configuration.
- Added the contractor progression structure: onboarding, Priority/Additional/Special/Hidden tasking, Operator I through Lead Operator ranks, compensation quests, and repeatable support assignments.
- Added or rebuilt Grabin, Wrzeszcz, Zapadlisko, Tarnow, Gieraltow, Topolin, Brena, Polana, and factory task lines covering patrol, hunt, sweep, recon, retrieval, rescue, recovery, gasoline, and raid work.
- Added quest objectives for radio reports, obstacle clearance, quartermaster turn-ins, paperwork, provisions, ammunition, target kills, mutant dogs, Kontroler/bear encounters, support-only AI camps, and a Gieraltow scientist VIP escort.
- Added Spetsnaz NBC loadouts and broadly reorganized active versus unused Expansion AI loadouts.
- Updated FOG and Black Market inventories/prices, Expansion AI and nametag settings, CJ lootchest and minefield placement, drone and vehicle configuration, Terje skill/start/radiation settings, and Inedia infected-AI tuning.
- Current uncommitted mission/profile work was excluded from the deployed-feature summary. It includes economy edits, CJ lootchest placement, Black Market changes, a large collection-objective cleanup, and new smuggler/support quest files.

</details>
