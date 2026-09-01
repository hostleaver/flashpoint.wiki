# Agriculture

Flashpoint uses the familiar DayZ garden system for vegetables, cannabis, tobacco, and coca. These crops share the same rules for watering, fertilizer, infestation, maturity, and harvesting.

Agriculture remains available to everyone, but the Technical [**Biology** perk](TechnicalSkill#biology) changes how effectively you fertilize, protect, and recover viable seeds from crops.

## Starting a Garden

1. Use a Shovel, Field Shovel, Pickaxe, or Farming Hoe to dig a garden plot on fertile ground. The same tools can prepare the soil inside a greenhouse or polytunnel.
2. Fertilize each empty slot if desired. Do this before the seed is watered and becomes a plant.
3. Plant one loose seed in each slot.
4. Water the slot until it becomes wet, or wait for sufficient rain.
5. Watch the plant for infestation while it grows.
6. Harvest it after it reaches maturity, then remove the spent plant before reusing the slot.

An outdoor garden plot and a greenhouse bed each have nine planting slots. A polytunnel bed has thirteen. Greenhouses and polytunnels provide convenient fixed beds, but they do not alter growth time, yield, water use, or infestation.

Plants do not check sunlight, time of day, or temperature. Plot placement still requires suitable ground or a supported greenhouse or polytunnel.

## Fertilizer

Every ordinary garden slot starts at 0.5 fertility. Fertilizer changes the number of crops produced; it does **not** make plants grow faster.

| Biology rank | Fertilizer effect |
| --- | ---: |
| None | x0.5 |
| I | x1.0 |
| II | x1.2 |
| III | x1.5 |

The Biology multiplier changes only the fertility gained from fertilizer. It does not change the quantity consumed, action time, or an unfertilized plot's yield.

| Treatment | Quantity used | Final fertility at Biology I | Yield multiplier |
| --- | ---: | ---: | ---: |
| None | - | 0.5 | x0.5, rounded up |
| Plant Material | 100 | 1.0 | x1 |
| Garden Lime | 250 | 1.5 | x1.5, rounded up |

Garden Lime therefore gives the largest harvest. Plant Material is still useful when lime is scarce. Neither fertilizer changes crop quality, seed recovery, infestation risk, or the four-hour harvesting window.

Fertilizer cannot be added after the seed has germinated into a plant. Fertilizing the empty slot first is the safest order.

## Crop Times and Harvests

Growth time receives a random adjustment of between one minute shorter and almost three minutes longer. The table shows both the nominal time and the complete possible range. The fertilizer harvest columns show Biology I, where fertilizer has its normal effect; no-fertilizer yields are the same at every Biology rank.

| Crop | Harvest product | Base crop count | Nominal growth time | Possible growth time | No fertilizer | Plant Material at Biology I | Garden Lime at Biology I |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Zucchini | Zucchini | 1 | 22m 30s | 21m 30s to 25m 29s | 1 | 1 | 2 |
| Tomato | Tomato | 4 | 27m 30s | 26m 30s to 30m 29s | 2 | 4 | 6 |
| Tobacco | Tobacco Leaf | 4 | 30m | 29m to 32m 59s | 2 | 4 | 6 |
| Green Bell Pepper | Green Bell Pepper | 3 | 37m 30s | 36m 30s to 40m 29s | 2 | 3 | 5 |
| Potato | Seed Potato | 3 | 47m 30s | 46m 30s to 50m 29s | 2 | 3 | 5 |
| Pumpkin | Pumpkin | 1 | 47m 30s | 46m 30s to 50m 29s | 1 | 1 | 2 |
| Cannabis | Cannabis Buds after drying | 2 | 40m | 39m to 42m 59s | 1 | 2 | 3 |
| Coca | Coca Leaves | 1 | 50m | 49m to 52m 59s | 1 | 1 | 2 |

The crop count is decided when the watered seed becomes a plant. Adding fertilizer later is not possible and would not change an existing plant's yield.

Once mature, a healthy plant remains harvestable for four hours. It then spoils and can no longer be harvested. Each plant produces one harvest and does not regrow.

## Water and Rain

A seed will not begin growing until its slot has enough water. You only need to establish the wet slot once; the current system does not continuously drain water while the plant grows. Rain can fill garden slots automatically.

If a seed was placed in dry soil, it can be removed again before watering. Once watering creates the plant, the seed has been consumed.

## Infestation

Every crop can become infested during growth. Cannabis, tobacco, and coca planted by a player without Biology are immediately infested; ordinary food crops are not.

An infested plant that reaches the end of its growth cycle dries out instead of becoming harvestable, causing a complete crop failure. Apply Anti-Pests Spray while the plant is still growing, from its second visible growth stage onward. A plant accepts one full five-unit treatment only.

Biology determines whether that treatment succeeds. Food crops are guaranteed at Biology I; tobacco and cannabis at Biology II; coca at Biology III. Below the required rank, treatment has a 50% cure chance. A failed treatment leaves the plant infested and cannot be repeated. A successful treatment clears infestation and prevents it returning on that plant.

## Seeds and Seed Recovery

Each planting consumes one seed.

Pristine vegetable, Cannabis, Tobacco, and Coca seed packs all contain ten seeds. A damaged seed pack produces proportionally fewer seeds when opened, rounded to the nearest whole seed with a minimum of one.

Tomatoes, Green Bell Peppers, and Zucchinis can be cut open with a suitable cutting tool. The vegetable is consumed whether or not a viable seed is recovered:

| Biology rank | Viable seeds recovered from one eligible vegetable |
| --- | ---: |
| None | 50% chance of 1; otherwise 0 |
| I | 1 |
| II | 2 |
| III | 3 |

For these three vegetables, less than 30% remaining gives no seed. Baked, boiled, or burned produce gives no seed. Dried and rotten produce remain eligible and use the Biology table above. Frozen produce cannot be processed.

Preparing a Pumpkin still produces its normal two Pumpkin Slices. Its viable seed return uses the same Biology table; failure at no Biology does not remove the slices. Seed Potatoes are unchanged: replant one directly, or peel it into an edible Potato.

At maturity, a cash crop can be harvested normally or sacrificed through the separate **Harvest seeds** action. Seed harvesting forfeits the plant's entire normal cash-crop harvest, including on a failed roll.

| Biology rank | Tobacco seeds | Cannabis seeds | Coca seeds |
| --- | ---: | ---: | ---: |
| None | 0 | 0 | 0 |
| I | 0-1 | 0-1 | 0-1 |
| II | 1-2 | 1 | 0-1 |
| III | 1-2 | 1 | 1-2 |

Every `0-1` or `1-2` result is an even 50/50 roll. The **Harvest seeds** action is available from Biology I onward; without Biology its result is zero and the action is hidden.

Normal harvesting remains available and produces the usual Tobacco Leaves, Fresh Cannabis Plant, or Coca Leaves instead of seeds. The two harvest choices are mutually exclusive.

## Exotic Plant Research

Exotic Seeds and Unidentified Seedlings belong to the Laboratory and Botanical Rack production chain rather than ordinary garden plots. Without Biology I they appear as **Unknown Seed** and **Unknown Seedling**. Biology I reveals their identity, while Biology II is required to analyze plant material, germinate an Exotic Seed, and identify a mature seedling. See the [Laboratory Workbench guide](ChemistryWorkbench#exotic-plant-research) for the complete process.

## Crop-Specific Processing

- **Cannabis:** Harvesting produces one Fresh Cannabis Plant carrying the bud yield shown in the table. Place it on a Cannabis Drying Post and start drying. With the current settings, drying takes 30 seconds and produces the corresponding Cannabis Buds.
- **Tobacco:** Tobacco Leaves are ready for the existing tobacco and cigarette processing recipes after harvest.
- **Coca:** Coca plants currently produce Coca Leaves. There is no active recipe that converts Coca Leaves into Cocaine Powder; the cocaine packaging system begins with loose Cocaine Powder.

See [Custom Crafting & Interactions](CustomCrafting#cannabis--cocaine-processing) for cannabis and cocaine packaging, bricks, and package opening.
