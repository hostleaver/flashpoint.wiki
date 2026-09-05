# Technical Skill

Technical is a shared progression container for fabrication, vehicle work, ammunition, security systems, explosives, electronics, communications, biology, and helicopter operation. Its branches function as separate three-rank subskills, while the main Technical level automatically improves generic item dismantling.

Each Technical level awards one perk point. The ten three-rank specialties cost four points each to complete, and Piloting costs another four points. Buying everything would require 44 points, while the level-20 maximum supplies only 20, so characters must choose their specialties.

For a short explanation of every skill and perk, see [Skills and Perks](Skills).

## Generic Dismantling

Technical level automatically makes the generic **Scrap** action faster, reduces the damage dealt to the dismantling tool, and improves material recovery. No specialty perk is required for these passive benefits.

Recovery starts with the dismantled item's condition plus a 10-percentage-point baseline. Each Technical level adds another 2 percentage points, up to a maximum recovery multiplier of 100%. For an output with a pristine quantity of one, this multiplier is its chance to be recovered. Larger outputs provide the guaranteed whole amount and roll any fractional remainder for one additional unit.

| Technical level | Scrap time | Tool damage | Recovery bonus | Ruined x1 recovery chance |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 4.00 s | 10.00 | +0% | 10% |
| 1 | 3.61 s | 9.70 | +2% | 12% |
| 5 | 2.25 s | 8.50 | +10% | 20% |
| 10 | 1.00 s | 7.00 | +20% | 30% |
| 15 | 1.00 s | 5.50 | +30% | 40% |
| 20 | 1.00 s | 4.00 | +40% | 50% |

A failed recovery roll still consumes the dismantled item and applies tool damage. Supported targets must also satisfy their normal safety conditions, such as being outside player inventory and having no cargo or attachments.

## Gaining Technical Experience

| Activity | Technical XP |
| --- | ---: |
| Scrap an item with the **Scrap** action | 1 |
| Salvage a detached car door | 1 |
| Salvage a Mechanics-gated vehicle component | 4 |
| Successfully bypass a supported lock | 2 |
| Successfully disarm a supported explosive or UXO | 4 |

Failed attempts, vehicle inspection, piloting, and current Technical-gated crafting give no Technical XP.

Technical reading also awards XP:

| Item | Configured range | XP | Reading result |
| --- | ---: | ---: | --- |
| Encyclopedia | 0-8 | 100 | Reusable; takes 20 condition |
| Tech Magazine | 0-12 | 80 | Consumed |
| Technical Paper | 8-20 | 200 | Consumed; effective at levels 8-19 |
| Textbook | 10-15 | 100 | Reusable; takes 20 condition |

The Livonia development server permits books to be reread. The overlapping ranges are intentional: magazines supplement early progression, while Technical Papers bridge the reusable books and remain useful during advanced progression. Encyclopedias and Tech Magazines can appear in civilian and educational locations; Textbooks extend into industrial and military locations. The Technical Paper is an exceptionally rare Underground find and is also intended for future quest or container rewards.

## Perk Requirements

The nine Technical specialties have three ranks at Technical levels 1, 5, and 10, costing 1, 1, and 2 points. Piloting has one rank available at Technical level 5 and costs 4 points. Technical levels above 10 continue supplying specialization points but do not unlock additional specialty ranks.

## Mechanics

Mechanics unlocks and improves vehicle inspection while holding a powered Flashlight, Universal Light, or TLR Light:

- Rank I reports overall condition, start status, and detected start blockers.
- Rank II adds engine condition, fluids, battery, and ignition information where supported.
- Rank III adds fuel-tank, radiator, and supported aircraft system details and is required to salvage vehicle components from wrecks.

A successful Mechanics-gated component salvage awards 4 Technical XP.

## Locksmithing

Locksmithing I is required before supported lock-bypass actions are available.

- Rank I provides three minigame attempts.
- Rank II provides four.
- Rank III provides five.

Three successful inputs are required. A committed run ending with no successes can jam the lock against further lockpicking. Mechanical-safe markers move 50% faster unless a usable Stethoscope is equipped in the eyewear slot.

A successful supported bypass awards 2 Technical XP.

## Demolitions

Demolitions I is required for supported mine and explosive disarm actions.

- Rank I provides three minigame attempts.
- Rank II provides four.
- Rank III provides five.

The tool is consumed or damaged according to the interaction. A successful supported disarm awards 4 Technical XP.

## Biology

Biology improves fertilizer use, pesticide treatment, recovery of viable seeds, and exotic plant research without restricting ordinary planting or harvesting. It also gates biological sample work at the Laboratory Workbench.

- No Biology: fertilizer provides half its normal fertility gain. Cash crops begin infested. Eligible food produce has a 50% chance to yield one viable seed; cash-crop seed harvesting is unavailable.
- Rank I: fertilizer has its normal effect and pesticide guarantees a cure for food crops. Food produce yields one seed; tobacco, cannabis, and coca each yield 0-1. It reveals the names of Exotic Seeds and Unidentified Seedlings, unlocks improving two full Biological Samples, and allows writing a Chemistry Notebook.
- Rank II: fertilizer provides 1.2x its normal fertility gain and pesticide also guarantees cures for tobacco and cannabis. Food produce yields two seeds; tobacco yields 1-2, cannabis yields one, and coca yields 0-1. It unlocks exotic plant research and processing. With Pharmaceuticals I, it also unlocks preparing a Pathogen Vial from a full Pristine Biological Sample and Empty Vial.
- Rank III: fertilizer provides 1.5x its normal fertility gain and pesticide also guarantees cures for coca. Food produce yields three seeds; tobacco yields 1-2, cannabis yields one, and coca yields 1-2. Exotic Seed germination improves from 50% to 90%. With Pharmaceuticals II, it unlocks improving a damaged Pathogen Vial with a full Pristine Biological Sample.

Below a crop's required Biology rank, a completed pesticide treatment has a 50% cure chance. Food seed recovery consumes the vegetable; cash seed harvesting forfeits the plant's normal harvest even when no viable seed is returned. See [Agriculture](Agriculture) for the complete crop rules and the [Laboratory Workbench guide](ChemistryWorkbench) for biological procedures and exotic plant research.

## Fabrication, Chemistry, and Gunsmithing

These branches gate supported crafting and Workbench recipes. A recipe may require more than one specialty, such as Fabrication plus Chemistry or Gunsmithing.

Gunsmithing III also gives double-tap reload a 50% chance to clear a jam without holding reload. Normal hold-to-clear time is governed by Combat level instead, falling by 0.15 seconds per level from a five-second baseline.

### Workbench Construction

The Workshop, Laboratory Workbench, and Construction Workbench use the same staged construction process:

1. Combine 5 Metal Sheets with 2 Lumber to craft a Workbench Frame.
2. Attach exactly 60 Nails, exactly 10 Wooden Planks, and one Furniture Components box to the frame.
3. Use either **Fabrication II with one attached Schematics item** or **Fabrication III without Schematics**.
4. Hold a non-ruined Hammer, target the loaded frame, and choose **Build Workshop Kit**, **Build Laboratory Workbench Kit**, or **Build BBP Workbench Kit**.

Fabrication II is always required to craft the empty frame. When completing it, Schematics let a Fabrication II builder follow the plans and are consumed; a Fabrication III builder no longer needs them. If a Fabrication III builder leaves Schematics attached, they are returned to the builder's inventory or dropped beside the frame rather than consumed. The 10-second build action consumes the frame, Nails, Wooden Planks, and Furniture Components, produces the selected deployable kit in its place, and damages the Hammer by 5 condition.

**Chemistry I** identifies unusual **Jagged Stones** as **Minerals** and unlocks processing each Mineral into 10 Mineral Residue with a supported striking tool. Characters without Chemistry I can still use the unidentified stone as a crude Stone Knife, but cannot process it into residue. See [Field Crafting and Wilderness Survival](FieldCrafting#splitting-stones-and-identifying-minerals) for discovery chances and supported tools.

The Homemade Knife requires Fabrication I but does **not** currently award Technical XP. Current Technical-gated crafting generally provides access to the recipe rather than an XP reward.

## Electronics, Computers, and Communications

These branches are enabled and reserve progression for supported devices and interactions. They do not add another broad passive bonus beyond the dismantling benefits supplied by the main Technical level, and not every item matching their description has a live perk gate.

## Piloting

Piloting costs 4 points and is available at Technical level 5. It allows a player in the pilot seat to operate helicopter engines. It does not grant ownership, keys, fuel, or missing aircraft components.

## Related Systems

- [Lockpicking, disarming, and loot chest breaching](GameplaySystems#lockpicking)
- [Custom Crafting](CustomCrafting)
- [Custom Repairs](CustomRepairs)
