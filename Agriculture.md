# Agriculture

Flashpoint uses the familiar DayZ garden system for vegetables, cannabis, tobacco, and coca. These crops share the same rules for watering, fertilizer, infestation, maturity, and harvesting.

Agriculture remains available to everyone, but the Technical [**Biology** perk](TechnicalSkill#biology) changes how effectively you fertilize, protect, and recover viable seeds from crops.

## Starting a Garden

1. Dig a plot on fertile ground with a **Shovel, Field Shovel, Pickaxe, or Farming Hoe**, or prepare a greenhouse bed.
2. Fertilize the empty slots if you want a larger harvest.
3. Add one seed per slot, then water until the soil is wet. Rain can do this too.
4. Watch for infestation and treat it while the plant grows.
5. Harvest within **four hours of maturity**, then remove the spent plant.

Outdoor plots and greenhouse beds have nine slots; polytunnel beds have thirteen. Covered beds do not give a growth or yield bonus.

## Fertilizer

**Fertilizer increases yield, not growth speed.** Add it before the seed germinates. Garden Lime gives a larger harvest than Plant Material.

| Treatment | Quantity per slot | Effect at Biology I |
| --- | ---: | --- |
| None | - | Half the base crop count, rounded up |
| Plant Material | 100 | Normal crop count |
| Garden Lime | 250 | 1.5 times the crop count, rounded up |

Biology changes the fertility gained from fertilizer: **half strength untrained**, normal at **I**, **1.2x at II**, and **1.5x at III**. It does not change the quantity used or an unfertilized plot's yield.

## Crop Times and Harvests

Allow a few extra minutes: growth varies by roughly one minute below to three minutes above these times. Harvest quantities below assume Biology I when fertilizer is used.

| Crop | About | No fertilizer | Plant Material | Garden Lime |
| --- | ---: | ---: | ---: | ---: |
| Zucchini | 23 min | 1 | 1 | 2 |
| Tomato | 28 min | 2 | 4 | 6 |
| Tobacco | 30 min | 2 | 4 | 6 |
| Green Bell Pepper | 38 min | 2 | 3 | 5 |
| Cannabis | 40 min | 1 | 2 | 3 |
| Potato | 48 min | 2 | 3 | 5 |
| Pumpkin | 48 min | 1 | 1 | 2 |
| Coca | 50 min | 1 | 1 | 2 |

Cannabis quantities refer to buds recovered after drying. Other crops produce their usual fruit, leaves, or seed potatoes. Plants give **one harvest** and do not regrow.

## Water and Rain

Water the soil once to start growth; it does not need continuous topping up. A seed can be removed while the soil is still dry. Once it germinates, that seed is consumed.

## Infestation

Infestation can destroy the whole harvest. Cannabis, tobacco, and coca planted without Biology start infested; food crops can become infested during growth.

Use **Anti-Pests Spray** while the plant is growing, from its second visible stage. Bring at least **5 quantity** for a treatment.

| Crop | Biology rank for a guaranteed cure |
| --- | --- |
| Food crops | I |
| Tobacco and cannabis | II |
| Coca | III |

Below the required rank, treatment has a **50% chance**. **A failed treatment cannot be repeated on that plant.** A successful treatment prevents infestation returning.

## Seeds and Seed Recovery

Pristine seed packs contain ten seeds; damaged packs give fewer. Cutting suitable produce can recover vegetable seeds. Cash crops instead have a **Harvest seeds** action from Biology I.

**Harvesting cash-crop seeds sacrifices the normal harvest**, even if no seed is recovered.

<details>
<summary>Seed quantities and eligible produce</summary>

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

</details>

## Exotic Plant Research

Exotic Seeds and Unidentified Seedlings belong to the Laboratory and Botanical Rack production chain rather than ordinary garden plots. Without Biology I they appear as **Unknown Seed** and **Unknown Seedling**. Biology I reveals their identity, while Biology II is required to analyze plant material, germinate an Exotic Seed, and identify a mature seedling. See the [Laboratory Workbench guide](ChemistryWorkbench#exotic-plant-research) for the complete process.

## Crop-Specific Processing

- **Cannabis:** Harvesting produces one Fresh Cannabis Plant carrying the bud yield shown in the table. Place it on a Cannabis Drying Post and start drying. With the current settings, drying takes 30 seconds and produces the corresponding Cannabis Buds.
- **Tobacco:** Tobacco Leaves are ready for the existing tobacco and cigarette processing recipes after harvest.
- **Coca:** Coca plants currently produce Coca Leaves. There is no active recipe that converts Coca Leaves into Cocaine Powder; the cocaine packaging system begins with loose Cocaine Powder.

See [Custom Crafting & Interactions](CustomCrafting#cannabis--cocaine-processing) for cannabis and cocaine packaging, bricks, and package opening.
