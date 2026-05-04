# Updates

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
