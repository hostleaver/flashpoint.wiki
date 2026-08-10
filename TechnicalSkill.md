# Technical Skill

Technical is a shared progression container for fabrication, vehicle work, ammunition, security systems, explosives, electronics, communications, biology, and helicopter operation. Its branches function as separate three-rank subskills, while the main Technical level automatically improves generic item dismantling.

Each Technical level awards one perk point. The nine three-rank specialties cost four points each to complete, and Piloting costs another four points. Buying everything would require 40 points, while the level-20 maximum supplies only 20, so characters must choose their specialties.

The canonical level thresholds, book rules, perk requirements, and XP values are maintained on [Skills and Perks](Skills#technical).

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

Biology improves fertilizer use, pesticide treatment, and recovery of viable seeds without restricting planting or harvesting.

- No Biology: fertilizer provides half its normal fertility gain. Cash crops begin infested. Eligible food produce has a 50% chance to yield one viable seed; cash-crop seed harvesting is unavailable.
- Rank I: fertilizer has its normal effect and pesticide guarantees a cure for food crops. Food produce yields one seed; tobacco, cannabis, and coca each yield 0-1.
- Rank II: fertilizer provides 1.2x its normal fertility gain and pesticide also guarantees cures for tobacco and cannabis. Food produce yields two seeds; tobacco yields 1-2, cannabis yields one, and coca yields 0-1.
- Rank III: fertilizer provides 1.5x its normal fertility gain and pesticide also guarantees cures for coca. Food produce yields three seeds; tobacco yields 1-2, cannabis yields one, and coca yields 1-2.

Below a crop's required Biology rank, a completed pesticide treatment has a 50% cure chance. Food seed recovery consumes the vegetable; cash seed harvesting forfeits the plant's normal harvest even when no viable seed is returned. See [Agriculture](Agriculture) for the complete rules.

## Fabrication, Chemistry, and Gunsmithing

These branches gate supported crafting and Workbench recipes. A recipe may require more than one specialty, such as Fabrication plus Chemistry or Gunsmithing.

The Homemade Knife requires Fabrication I but does **not** currently award Technical XP. Current Technical-gated crafting generally provides access to the recipe rather than an XP reward.

## Electronics, Computers, and Communications

These branches are enabled and reserve progression for supported devices and interactions. They do not add another broad passive bonus beyond the dismantling benefits supplied by the main Technical level, and not every item matching their description has a live perk gate.

## Piloting

Piloting costs 4 points and is available at Technical level 5. It allows a player in the pilot seat to operate helicopter engines. It does not grant ownership, keys, fuel, or missing aircraft components.

## Related Systems

- [Lockpicking, disarming, and loot chest breaching](GameplaySystems#lockpicking)
- [Custom Crafting](CustomCrafting)
- [Custom Repairs](CustomRepairs)
