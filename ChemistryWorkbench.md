# Laboratory Workbench

The Laboratory Workbench is used for refined chemical and biological processing. Hold a **Chemistry Notebook**, look at the workbench, and select the procedure you want to perform. The notebook also has a **Read** action containing brief operating instructions and the current procedure tables.

![Laboratory Workbench](images/crafting/chemistry-workbench.jpg)

*A development screenshot of the Laboratory Workbench. The interface still shows its former Chemistry Workbench name.*

Players with **Chemistry I or Biology I** can handcraft a Chemistry Notebook from a full stack of **Paper x20** and a black, blue, or red pen with at least **30 ink**. Writing the notebook consumes all 20 sheets and 30 ink.

The deployable Laboratory Workbench Kit is built through the shared [workbench-frame process](TechnicalSkill#workbench-construction). Load a Workbench Frame with 60 Nails, 10 Wooden Planks, and Furniture Components. A Fabrication II builder must also attach and consume Schematics; a Fabrication III builder may omit them. Complete **Build Laboratory Workbench Kit** with a Hammer.

Chemical procedures require a non-ruined **Portable Gas Stove** switched on. A **Chemistry Scale** is also required for every chemical procedure except preparing Disinfectant Alcohol. Biological procedures instead require a non-ruined **Microscope** and do not use the stove or scale. Liquid procedures require a Cooking Pot with empty cargo attached to the stove. To fill it without dismantling the setup, hold a compatible liquid container, target the workbench, stove, or pot, and use **Pour into attached pot**. Place the required materials in the ingredient slots and leave enough room in the result. Gasoline also requires a non-ruined Gasoline Canister in the workbench's dedicated canister receiver.

The workbench uses only the first matching ingredient it finds. It does not combine quantities from duplicate stacks or containers in different ingredient slots, so consolidate identical materials into one stack or container before starting.

Chemical procedures are only offered to players who have reached the listed Chemistry perk rank.

| Procedure | Required perk | Ingredients consumed per cycle | Result per cycle | Cycle time |
| --- | ---: | --- | ---: | ---: |
| Chemical Reagents (Dirty) | Chemistry III | Chemical Feedstock x1 + Vodka 100 ml in the Cooking Pot | Chemical Reagents x10 | 2 seconds |
| Chemical Reagents (Pure) | Chemistry II | Chemical Feedstock x1 + Water 100 ml in the Cooking Pot + Disinfectant Alcohol x8 | Chemical Reagents x10 | 2 seconds |
| Pure Alcohol | Chemistry I | Vodka 100 ml in the Cooking Pot, heated to at least 75 C + clean Water 10 ml in a Water Bottle or Canteen | Disinfectant Alcohol x10 | 1 second |
| Oil Slurry (Lard) | Chemistry I | Lard x100 + Garden Lime x200 + an empty, dry Cooking Pot heated to at least 75 C | Oil Slurry x10 | 1 second |
| Mineral Salts | Chemistry II | Mineral Residue x20 + Disinfectant Alcohol x5 + clean Water 100 ml in the Cooking Pot, heated to at least 75 C | Mineral Salts x10 | 1 second |
| Volatile Precursor | Chemistry II | Mineral Salts x10 + either Rags x2, Oak/Birch Bark x4, Plant Material x100, or Paper x2 | Volatile Precursor x10 | 1 second |
| Propellant Powder | Chemistry III | Volatile Precursor x10 + Chemical Reagents x5 | Propellant Powder x10 | 1 second |
| Blasting Compound | Chemistry III | Volatile Precursor x10 + Chemical Reagents x5 + Oil Slurry x5 | Blasting Compound x10 | 1 second |
| Epoxy Putty | Chemistry II | Mineral Residue x10 + Chemical Reagents x5 + Oil Slurry x5 | Epoxy Putty x10 | 1 second |
| Gasoline | Chemistry III | Chemical Feedstock x1 + Oil Slurry x8 + Disinfectant Alcohol x20 + an empty, dry Cooking Pot heated to at least 75 C | Gasoline 2,000 ml in the attached Gasoline Canister | 2 seconds |

## Biological Procedures

Biological procedures use the same Chemistry Notebook as the chemical formulas, but their perk gates come from **Biology** and **Pharmaceuticals**. They require a non-ruined Microscope and do not use the stove or Chemistry Scale.

| Procedure | Required perks | Ingredients consumed | Result | Cycle time |
| --- | --- | --- | --- | ---: |
| Improve Biological Sample | Biology I | Two full Worn, Damaged, or Badly Damaged Biological Samples; 300 quantity is removed from the retained sample and the other sample is consumed | The better-condition sample gains 20 health and retains 200 quantity | 4 seconds |
| Prepare Microbial Culture | Biology II | Organic Sludge x100 + Chemical Reagents x5 + either an Empty Vial or Workshop Supplies x4 | Microbial Culture x5; routine Chemical Residue is left on the bench | 4 seconds |
| Pathogen Vial | Biology II + Pharmaceuticals I | One full Pristine Biological Sample + one non-ruined Empty Vial | One Pristine Pathogen Vial in the empty result slot | 4 seconds |
| Improve Pathogen Vial | Biology III + Pharmaceuticals II | One full Pristine Biological Sample; the Worn, Damaged, or Badly Damaged Pathogen Vial is retained | The Pathogen Vial gains 5 health | 4 seconds |

These procedures replace the former direct hand-crafting recipes for combining samples, storing a sample in a vial, and improving a Pathogen Vial. The later Virus Injector, Antibodies Vial, and Virus Cure Injector recipes remain ordinary crafting recipes.

A fresh Microbial Culture grows automatically by 5 quantity every five minutes until full at 100. Full cultures and partial cultures are ingredients in advanced Workshop medical recipes. Preparing one always leaves Chemical Residue that must be cleaned before another Laboratory procedure can run.

## Exotic Plant Research

Exotic plant work requires **Biology II**, a Chemistry Notebook, and a non-ruined Microscope. The stove and Chemistry Scale are not used. Biology I identifies Exotic Seeds and Unidentified Seedlings by name; without it, they appear as **Unknown Seed** and **Unknown Seedling**.

| Procedure | Inputs | Outcome |
| --- | --- | --- |
| Analyze Plant Material | Plant Material x350; empty result slot | 50% chance to produce one Exotic Seed; the material is consumed either way |
| Germinate Exotic Seed | Exotic Seed x1, Plant Material x350, Garden Lime x500; an empty Planter Pot in the result slot | Produces an Unidentified Seedling with 5 quantity on success; 50% at Biology II or 90% at Biology III |
| Analyze Seedling | Unidentified Seedling with at least 80 quantity in the result slot | Reveals one of nine plant or crop discoveries |

Seedling analysis can reveal a Medicinal Plant, Rubber Fig, or Coffee Plant. It can also return the planter with coca, cannabis, tobacco, tomato, pepper, or potato seeds and, for the food crops, some produce. Each research action takes four seconds. An unsuccessful Plant Material analysis or germination still consumes its inputs.

The three cultivated plants can be processed at the Laboratory with Biology II:

| Procedure | Consumed per cycle | Result per cycle |
| --- | --- | --- |
| Extract Medicinal Compounds | Medicinal Plant x10 | Medicinal Extract x2 |
| Process Rubber Latex | Rubber Fig x20 + Chemical Reagents x5 | Rubber Stock x1 |
| Process Coffee Beans | Coffee Plant x10 | Ground Coffee x50 |

Medicinal Extract and Ground Coffee consume Workshop Supplies x4 only when the Laboratory must provide a new result container. Load a matching non-full result first to avoid that cost. Rubber Stock and the research procedures do not consume Workshop Supplies.

## Botanical Rack

![Botanical Rack](images/crafting/botanical-rack.png)

*Model preview of a Botanical Rack equipped with its grow light, water barrel, feed, battery, and three plants.*

The Botanical Rack Kit and Cultivation Grow Light can be manufactured at the Workshop and also remain extremely rare underground industrial finds. Deploy the rack **under a roof**, then attach up to three cultivated plants, the Grow Light, Plant Material, and a plastic water barrel containing clean water. Power the light from an attached Car or Truck Battery or a valid external electrical source, then use **Turn On**.

Every five minutes, each healthy plant can gain up to 5 quantity. Each point of growth consumes one Plant Material and 200 ml of water. A newly germinated seedling therefore needs at least 75 Plant Material, 15 litres of water, and 75 minutes of uninterrupted cultivation to reach the 80 quantity required for analysis. Cultivated plants outside a working rack lose 1 quantity every five minutes, so do not leave them unattended.

Procedures repeat for as long as you hold the action and the workbench continues to meet every requirement. A draining process sound plays from the workbench while any procedure is running.

## Hazards

Hazards apply to chemical procedures, Microbial Culture preparation, and Biological Sample or Pathogen Vial work. Each completed batch consumes **0.2% of maximum sleep** and very small amounts of hydration and energy. Working while tired increases the chance of a mishap. The workbench's condition also matters: worn, damaged, and badly damaged benches become progressively less reliable. Chemistry II and Chemistry III reduce risk during chemical procedures. Biology and Pharmaceuticals provide the corresponding reduction during biological procedures.

A minor malfunction damages the Laboratory Workbench and switches off its stove. If the bench was already damaged, a failure can instead vent tear gas for roughly 20 seconds and leave **Chemical Residue** blocking one ingredient slot. Any ingredient displaced by residue is dropped intact beside the bench; ingredients and completed results are not randomly destroyed.

Keep the bench repaired with a **Blowtorch**, work while rested, and wear a gas mask with suitable chemical protection. Fit a gas canister to the Blowtorch, ignite it, and target the damaged bench to repair it. To clear Chemical Residue, hold **Disinfectant Alcohol** with at least 10 quantity, target the bench or residue, and use **Clean Chemical Residue**. The cleanup consumes Disinfectant Alcohol x10. No chemistry procedure can run while residue remains attached.

## Result Containers and Workshop Supplies

You can place a matching, non-full result item in the result slot before starting. The workbench adds each completed batch to that item without consuming Workshop Supplies.

If the result slot is empty, the workbench consumes **Workshop Supplies x4** to provide a new container when producing:

- Chemical Reagents
- Disinfectant Alcohol
- Volatile Precursor
- Propellant Powder
- Epoxy Putty
- Oil Slurry
- Mineral Salts
- Medicinal Extract
- Ground Coffee

Blasting Compound does not require Workshop Supplies to create its result.

Pathogen Vial preparation consumes the supplied Empty Vial and creates the filled vial in the result slot without using Workshop Supplies. Biological Sample and Pathogen Vial improvement modify an item already loaded in an ingredient slot.

Microbial Culture preparation consumes a supplied Empty Vial when one is loaded. Without a vial, it consumes Workshop Supplies x4 to provide the culture container.

Gasoline never creates a container from Workshop Supplies. Attach an empty Gasoline Canister or one that already contains gasoline. Each batch adds 2,000 ml until the canister is full; other liquids block the procedure.

## Material Scale and Feedstock

Quantity on the major chemistry containers represents part of their total volume:

- MSP plastic water barrels of every colour now hold 200 litres, matching the capacity of vanilla metal barrels.
- A full Chemical Feedstock barrel holds approximately 200 litres. One unit represents 2 litres.
- A full Oil Slurry jug holds approximately 5 litres. One unit represents 50 ml.
- A full Chemical Reagents jug holds approximately 4 litres. One unit represents 40 ml.

MSP plastic water barrels and Chemical Feedstock barrels can be placed directly as deployable containers.

Producing Chemical Feedstock requires **Chemistry II**. Attach a non-ruined Pipe, a Portable Gas Stove with a gas canister, and either an empty MSP plastic water barrel or a non-full Chemical Feedstock barrel to a Processing Barrel. The Pipe forms the visible transfer line between the two barrels. Add Organic Sludge x100, Mineral Residue x10, at least 5,000 ml water, and a Rag with at least one quantity. Close the Processing Barrel, switch on its mounted stove, crouch beside the barrel, target it, and hold **Chemical Feedstock**. A draining sound plays while processing.

Each two-second cycle consumes one Rag quantity and produces Chemical Feedstock x5, equivalent to approximately 10 litres. The action repeats while held and stops as soon as a requirement fails. An attached empty MSP plastic water barrel of any colour is converted into a pristine Chemical Feedstock barrel on the first successful cycle. Rotten food may remain in the Processing Barrel because the Rag acts as the filter.

One Feedstock cycle is enough for five Reagent batches or 10 litres of Gasoline. A full 20-litre canister consumes Chemical Feedstock x10, Oil Slurry x80, and Disinfectant Alcohol x200.

Laboratory Workbench procedures stop if the result slot contains the wrong item, the result is full or ruined, an ingredient runs out, the required apparatus stops working, or another requirement is no longer satisfied.
