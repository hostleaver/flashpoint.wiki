# Skills and Perks

Flashpoint has five active skills: **Conditioning, Combat, Outdoorsman, Medicine, and Technical**. Each skill has separate experience, levels, perk points, and perks. This page lists the progression rules and XP values currently used on the Livonia development server.

## How Progression Works

- Every skill begins at level 0 and has 20 levels.
- Every level awards one perk point in that skill.
- Reaching a perk's required skill level makes that rank available; it does not purchase it.
- The listed point cost is paid for each rank.
- Conditioning, Combat, and Outdoorsman provide automatic benefits from skill levels. Medicine uses levels for perk points and requirements. Technical uses its levels as a shared point budget for its specialty perks.
- New characters start with 0 XP in every skill.
- Death removes 10% of the accumulated XP in every skill.
- Resetting a skill clears its perks and rebuilds it with 50% of its previous XP.

Conditioning, Combat, Outdoorsman, and Medicine use the same cumulative XP thresholds:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Total XP | 100 | 200 | 300 | 400 | 500 | 700 | 900 | 1,100 | 1,300 | 1,500 |

| Level | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Total XP | 1,750 | 2,000 | 2,300 | 2,600 | 3,000 | 3,500 | 4,000 | 5,000 | 6,000 | 8,000 |

Technical uses a separate cumulative ladder, reaching level 20 at 4,000 XP:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Total XP | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1,000 |

| Level | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Total XP | 1,200 | 1,400 | 1,600 | 1,800 | 2,000 | 2,300 | 2,600 | 3,000 | 3,500 | 4,000 |

The Livonia development server currently uses a `1.0` general XP multiplier, so the activity values below are the actual awards. Temporary scripted-area modifiers can still change ordinary activity XP in special areas.

## Skills Interface and Books

Open the skills interface from the inventory screen while holding an Old Book.

Reading a skill book:

- takes eight seconds;
- requires more than 32% sleep;
- consumes 200 hydration, 200 energy, 30% sleep, and 1% general stamina on a successful reading;
- requires your current skill level to be inside the book's range;
- damages a reusable book by 20 condition;
- may be repeated on the Livonia development server.

A book that is too difficult, too basic, or unusable at maximum skill gives no XP and does not consume the successful-reading resource costs. Ordinary manuals and textbooks remain after reading until their condition is exhausted. Technical Papers and Tech Magazines are consumed on a successful reading.

Book XP uses its own `1.0` book multiplier and is not additionally modified by the general activity XP multiplier.

### Conditioning, Combat, and Outdoorsman Manuals

All three skills have the same five manual bands:

| Manual | Skill levels | XP |
| --- | ---: | ---: |
| Manual 1 | 0-5 | 100 |
| Manual 2 | 4-10 | 200 |
| Manual 3 | 9-15 | 300 |
| Manual 4 | 14-17 | 500 |
| Manual 5 | 17-19 | 1,000 |

Although Manual 5 is configured through level 20, a character at level 20 is already at the skill maximum and cannot gain more XP.

### Medicine Books

| Book | Skill levels | XP |
| --- | ---: | ---: |
| IDAP First Aid Guide | 0-5 | 100 |
| Netter Atlas of Human Anatomy | 4-10 | 200 |
| Principles of Pathology | 9-15 | 300 |
| Clinical Medicine and Therapeutics | 14-17 | 500 |
| Harrison's Principles of Internal Medicine | 17-19 | 1,000 |

The fifth book is configured through level 20, but level 20 is already the skill maximum and cannot gain more XP. This final volume is exceptionally rare and can appear only in underground storage or contaminated areas.

### Technical Reading

| Item | Configured range | XP | Reading result |
| --- | ---: | ---: | --- |
| Encyclopedia | 0-8 | 100 | Reusable; takes 20 condition |
| Tech Magazine | 0-12 | 80 | Consumed |
| Technical Paper | 8-20 | 200 | Consumed; effective at levels 8-19 |
| Textbook | 10-15 | 100 | Reusable; takes 20 condition |

The overlapping ranges are intentional: magazines supplement early progression, while Technical Papers bridge the reusable books and remain useful during advanced progression. Encyclopedias and Tech Magazines can appear in civilian and educational locations; Textbooks extend into industrial and military locations. The Technical Paper is an exceptionally rare Underground find and is also intended for future quest or container rewards.

## Conditioning

Conditioning represents stamina, movement efficiency, load carrying, deprivation resistance, pain tolerance, and the ability to perform hard physical work.

### Automatic Level Benefit

Each Conditioning level increases maximum stamina by 5%, before carried weight reduces the usable stamina cap. This is +50% at level 10 and +100% at level 20.

### Conditioning Perks

| Perk | Rank requirements | Effect |
| --- | --- | --- |
| Cardio | Levels 1/5/10; costs 1/2/3 points | Improves stamina efficiency by 10%/25%/50%, including sprint drain and supported recovery behavior. |
| Agility | Levels 1/5/10; costs 1/2/3 points | Reduces supported jump, climb, vault, ladder, and fall-severity calculations by 15%/30%/50%. |
| Ruck Marching | Levels 1/5/10; costs 1/2/3 points | Divides carried-weight impact by 1.15/1.30/1.50 for stamina calculations. It does not add inventory capacity. |
| Deprivation Training | Levels 1/5/10; costs 1/2/3 points | Slows supported energy, hydration, and sleep drain and reduces starvation/dehydration damage. |
| Pain Tolerance | Levels 1/5/10; costs 1/2/3 points | Eligible trauma temporarily masks 20/30/40 pain for 30/45/60 seconds. It does not heal the injury. |

### Conditioning XP

| Activity | Conditioning XP | Conditions |
| --- | ---: | --- |
| Upright running or sprinting | 1 | After slightly more than 100 continuous metres |
| Supported wood/stone extraction cycle | 1 | 100% award chance |
| Saw planks | 1 | Per completed action |
| Clear a fallen tree | 3 | Per cleared obstacle |
| Clear debris | 3 | Per cleared obstacle |
| Clear rubble | 5 | Per cleared obstacle |
| Clear rock | 5 | Per cleared obstacle |
| Salvage a world wreck | 1 | Per successful salvage |
| Salvage a detached car door | 2 | Per successful salvage |
| Breach a locked CJ chest | 5 | Physical chest-breach action |
| Breach a CJ chest lock | 3 | Lock-breach action |
| Continuous push-ups | 2-20 per 10 seconds | Requires adequate energy, hydration, and sleep |

Walking, changing to a non-upright stance, stopping, or entering a vehicle resets the running-distance counter.

Push-up XP scales down as Conditioning rises:

| Conditioning level | XP per 10 seconds |
| ---: | ---: |
| 0-1 | 20 |
| 2-3 | 10 |
| 4-5 | 8 |
| 6-8 | 6 |
| 9-10 | 4 |
| 11-20 | 2 |

Each push-up tick requires at least 300 energy, 300 hydration, and 10% sleep at its start. It consumes 200 energy, 200 hydration, 40% general stamina, and 2% sleep.

## Combat

Combat covers melee fighting, takedowns, firearms practice, weapon handling, armor familiarity, concealment, noise discipline, suppression resistance, and immediate hit reactions.

### Automatic Level Benefit

Each Combat level reduces shock damage from direct hits by 1%, up to 20% at level 20. It does not reduce health damage.

### Combat Perks

| Perk | Rank requirements | Effect |
| --- | --- | --- |
| Combatives | Levels 1/5/10; costs 1/1/2 points | Reduces light-attack stamina cost and improves supported melee health damage. |
| Takedown | Levels 1/5/10; costs 1/1/2 points | Enables increasingly flexible knife takedowns. A takedown consumes 30% of the current stamina cap. |
| Weapons Handling | Levels 1/5/10; costs 1/1/2 points | Reduces firearm recoil by 5%/10%/15%. |
| Concealment | Levels 1/5/10; costs 1/1/2 points | Reduces pre-acquisition threat by 1.5%/3%/5% generally, with stronger 7.5%/15%/25% crouched and 15%/30%/50% prone reductions on fertile terrain; also improves beneficial clothing camouflage. |
| Noise Discipline | Levels 1/5/10; costs 1/1/1 points | Reduces supported movement, equipment, voice, and weapon-handling noise by 10%/25%/50%. |
| Dead Hard | Levels 1/5/10; costs 1/1/2 points | Reduces immediate pain blur, shake, head-hit reactions, and hit-related stamina-regeneration delay by 15%/30%/50%. |
| Composure | Levels 1/5/10; costs 1/1/1 points | Reduces suppression gain by 15%/30%/50%; rank III also makes near-miss flinch rare. |
| Armor Familiarity | Levels 1/5/10; costs 1/1/2 points | Removes 10%/20%/40% of equipped vest and headgear weight from stamina calculations. |

### Stealth and Concealment

Stealth against hostile human Expansion AI is based on **threat**, not only on whether the AI has a clear line of sight. Seeing a player allows threat to build, while stance, terrain, clothing, movement, weapon state, distance, and the Concealment perk alter how readily the AI acquires that player as a combat target. These effects stack multiplicatively.

Every player receives the following baseline modifiers before an AI has fully acquired them:

| Situation | Pre-acquisition threat |
| --- | ---: |
| Standing | 100% |
| Crouched | 90% |
| Prone | 60% |
| Crouched on fertile terrain | A further 90% |
| Prone on fertile terrain | A further 75% |
| Firearm raised | A further 200% |

A firearm carried on the back or held in a lowered position has no special threat multiplier. Weapon class, ammunition damage, and the presence of a weapon elsewhere in inventory do not make a player more visible. Firing is handled separately as sound: hostile AI that hear the shot can investigate it, and an AI already tracking the shooter can cross into combat promptly when it also has current line of sight. Suppressors, hearing range, distance, and sound-travel delay still matter.

Clothing camouflage is calculated from worn-item visibility. Back-slot equipment has four times the normal weight, while torso and leg clothing each have twice the normal weight; other worn slots have normal weight. A value below `1.0` helps concealment and a value above `1.0` makes the wearer easier to acquire. Clothing camouflage affects threat beyond 5 metres. Concealment ranks I and II increase the useful part of clothing camouflage by 50%, while rank III doubles it; the perk does not amplify clothing penalties above `1.0`.

The perk's direct threat reduction depends on how well the player is using the terrain:

| Concealment rank | General | Crouched on fertile terrain | Prone on fertile terrain |
| --- | ---: | ---: | ---: |
| I | 1.5% | 7.5% | 15% |
| II | 3% | 15% | 30% |
| III | 5% | 25% | 50% |

Prone players on fertile terrain can also occasionally break established visual tracking beyond 5 metres. The AI temporarily drops to searching the last known area instead of firing. Better camouflage, greater distance, and Concealment improve the chance; movement and a raised weapon reduce it. This represents foliage such as long grass that may not have physical line-of-sight geometry.

#### Settled Ghillie Camouflage

A human player wearing a `GhillieSuit_ColorBase` in the Back slot and having a raw weighted clothing-visibility value of `0.40` or less can become **settled** after remaining prone and completely still on fertile terrain for five seconds. This threshold is intended to require a strong ghillie loadout and does not depend on owning the Concealment perk.

While settled, pre-acquisition threat for hostile human Expansion AI more than 5 metres away is capped below the level at which the AI begins searching. Infected more than 5 metres away cannot acquire the settled player, and an Inedia infected that merely remembers the player as a long-range visual target loses that target. Settling does not make an AI or infected abandon an established chase or fight, and passive AI, observers, guards, and friendlies remain on their original behavior.

Moving, turning the body or aim by a meaningful amount, performing an action, raising a weapon, firing, taking damage, acting aggressively, leaving prone or fertile terrain, or losing the required camouflage immediately breaks the settled state. The player must then satisfy the uninterrupted five-second settling period again.

#### Regaining Consciousness

Every human player receives a brief recovery window after regaining consciousness; it does not require a Combat level or perk. For up to five seconds, Expansion AI threat is capped at `0.30`, below the `0.40` firing threshold but within the range where the AI can remain aware and search. This works even against an AI that had already acquired and downed the player.

During the same window, infected cannot target or attack the recovering player, and an Inedia infected's remembered long-range visual target is cleared. The protection lasts only while the player remains prone and does not aim or fight. Drawing or switching to a lowered sidearm and crawling while keeping it lowered are allowed. Standing, crouching, raising a weapon, making a melee attack, rolling, swimming, climbing, falling, entering a vehicle, being restrained, firing, or the five-second timer expiring ends the protection immediately. Firing therefore gives the recovering player an opportunity for one protected first shot, not several seconds of protected shooting.

### Combat XP

| Activity | Combat XP | Award chance or limit |
| --- | ---: | --- |
| Successful light melee hit | 2 | 10% per eligible hit |
| Successful heavy melee hit | 5 | 25% per eligible hit |
| Successful takedown | 20 | 100% |
| Kill an infected | 1 | Per kill |
| Single-projectile hit on a living infected | 1 | 10% per hit |
| Shotgun/multi-projectile hit on a living infected | 1 | 2% per pellet |
| Single-projectile hit on a living animal | 1 | 100% per hit |
| Shotgun/multi-projectile hit on a living animal | 1 | 10% per pellet |
| Single-projectile hit on hostile Expansion AI | 2 | 100% per hit |
| Shotgun/multi-projectile hit on hostile Expansion AI | 2 | 20% per pellet |
| Kill hostile Expansion AI | 10 | Per kill |
| Fire a cartridge at Combat levels 0-2 | 1 | 100% per cartridge |
| Fire a cartridge at Combat level 3 | 1 | 50% per cartridge |
| Fire a cartridge at Combat levels 4-5 | 1 | 10% per cartridge |
| Fire a cartridge at Combat level 6+ | 0 | Firearm-practice XP stops |

Firearm-practice, projectile-hit, and kill awards are independent and can stack from the same shot.

## Outdoorsman

Outdoorsman combines hunting, butchering, fishing, trapping, fieldcraft, tracking, fire-making, cooking, and general wilderness survival.

### Automatic Level Benefits

Every Outdoorsman level adds 5% to supported outdoor action speed. Duration is calculated as `base time / (1 + 0.05 x level)`, so level 10 takes about 66.7% of the base time and level 20 takes 50%.

The speed bonus currently affects:

| Category | Supported actions |
| --- | --- |
| Gathering and extraction | Digging worms; mining rocks; cutting down trees; harvesting bark; cutting bushes with a tool; gathering branches from bushes by hand |
| Hunting and fishing | Active fishing cycles; skinning and butchering world animal carcasses; preparing dead chickens, rabbits, and foxes; cleaning fish |
| Fire and traps | Lighting fireplaces or other ignitable items through the standard ignition action; activating placed traps |
| Crafting | Crafting rabbit snares, small fish traps, fish net traps, fishing rods, hand drill kits, rat traps, bird traps, and whetstones; breaking down rat traps and bird traps; trimming pelts with Skinning I; dressing pelts with Skinning III |

This is an explicit supported-action list rather than a blanket bonus to anything performed outdoors. Sawing logs or lumber, unrelated workbench recipes, and lighting with a blowtorch are not affected.

Recovered bones have a minimum condition of the greater of 10% or `Outdoorsman level / 20`, reaching 50% at level 10 and pristine at level 20.

### Outdoorsman Perks

| Perk | Rank requirements | Effect |
| --- | --- | --- |
| Butcher | Levels 1/5/10; costs 1/1/2 points | Improves fresh meat, fat, and fish recovery and retains 30%/40%/50% when trimming supported rotten food. |
| Knife Maintenance | Levels 1/5/10; costs 1/1/2 points | Reduces additional knife wear from supported outdoor processing by 20%/40%/70%. |
| Durable Equipment | Levels 1/5/10; costs 1/1/2 points | Reduces clothing damage by 20%/40%/70% and can save each worn item from ruin 1/2/3 times. |
| Fieldcraft | Levels 1/5/10; costs 1/1/2 points | Unlocks progressively advanced field recipes and lengthens successfully lit fuel by 1.2x/1.4x/2x. Rank I also unlocks tanning two generic Pelts with 50 Lard into one Tanned Leather. |
| Trapper | Levels 1/5/10; costs 1/1/2 points | Multiplies supported trap catch chance by 1.25/1.50/1.75, capped at 100%. |
| Angler | Levels 1/5/10; costs 1/1/2 points | Makes bites likely earlier, lengthens the bite-input window, and improves the catch-quality roll. |
| Skinning | Levels 1/5/10; costs 1/1/2 points | Rank I unlocks trimming supported pelts; Rank III unlocks dressing Worn supported pelts back to Pristine. The ranks also set minimum recovered-pelt condition to Badly Damaged/Damaged/Worn. |
| Hunter | Levels 1/5/10; costs 1/1/2 points | Adds 15%/30%/50% firearm damage and 30%/60%/100% melee damage against animals. |
| Tracking | Levels 1/5/10; costs 1/1/2 points | Highlights mushrooms, then supported moving animal trails. Rank III currently has no additional confirmed effect. |

The Livonia server permits supported basic recipes without their perk. Where implemented, a no-rank result is capped at Damaged condition. This does not bypass explicit recipe gates: pelt trimming requires Skinning I and pelt dressing requires Skinning III.

### General Outdoorsman XP

| Activity | Outdoorsman XP |
| --- | ---: |
| Successfully light a fire | 5 |
| Fail to light a fire | 1 |
| Remain alive for one full hour | 10 |
| Cook food successfully on a stick without burning it | 1 |
| Successful fishing catch | 10 |
| Failed fishing attempt | 1 |
| Clean a fish | 5 |
| Complete an eligible skill-aware fieldcraft, trapping, or leatherworking recipe | 1 |
| Can prepared stew | 5 |

Traps do not award XP merely for catching an animal. The Homemade Knife is Technical-gated but does not currently award Technical crafting XP.

### Animal Hunting and Butchering XP

| Animal | Kill XP | Butchering XP |
| --- | ---: | ---: |
| Bear | 100 | 50 |
| Wild boar | 50 | 50 |
| Male reindeer | 50 | 50 |
| Female reindeer | 25 | 25 |
| Male red deer | 50 | 50 |
| Female red deer | 25 | 25 |
| Male or female roe deer | 25 | 25 |
| Fox | 10 | 10 |
| Male or female goat | 10 | 10 |
| Wolf | 10 | 10 |
| Domestic pig | 5 | 5 |
| Male or female sheep | 5 | 5 |
| Rabbit | 5 | 5 |
| Cow or bull | 5 | 5 |
| Chicken or rooster | 2 | 2 |
| Other unconfigured animal types | 2 | 2 |

Headshots do not provide a separate Outdoorsman XP bonus in the current implementation, and the butchering tool does not multiply the XP award. Tool type and perks can still affect processing time, tool wear, and recovered resources.

Dead chicken-type items award 2 XP when processed, Dead Rabbits award 5, and Dead Foxes award 10. Supported fish award 5 XP when cleaned.

For detailed wilderness mechanics, see [Field Crafting and Wilderness Survival](FieldCrafting), [Hunting and Butchering](HuntingSkill), [Fishing](FishingSkill), and the [Trapping Guide](Trapping).

## Medicine

Medicine covers examination, diagnosis, first aid, surgery, food information, and medical-supply preparation. Skill levels provide perk points and meet perk requirements; there is no automatic passive level benefit.

### Medicine Perks

| Perk | Rank requirements | Effect |
| --- | --- | --- |
| First Aid | Levels 1/5/10; costs 1/1/1 points | Reduces deep-wound bandaging and fracture-stabilization time by 1/2/3 seconds and adds 1/2/3 shock to CPR recovery. |
| Clinical Examination | Levels 1/5; costs 1/1 points | Unlocks and improves supported patient information. |
| Trauma Assessment | Levels 1/5; costs 1/1 points | Adds fractures/deep wounds, then retained projectiles/internal bleeding to examinations. |
| Pain Assessment | Levels 1/5; costs 1/1 points | Adds pain severity/location, then detailed location and medication-masking warnings. |
| Infection Screening | Levels 1/5; costs 1/1 points | Adds illness signs, then broad illness categories. |
| Nutrition | Level 1; costs 1 point | Displays detailed supported food information and contamination warnings. |
| Pharmaceuticals | Levels 1/5/10; costs 1/2/3 points | Rank I unlocks supported Surgical Kit work and, with Biology II, Pathogen Vial preparation; rank II and Biology III unlock Pathogen Vial improvement. |
| Wound Closure | Levels 1/5/10; costs 1/1/2 points | Adds 15/30/50 percentage points to deep-wound closure chance. |
| Projectile Extraction | Levels 1/5/10; costs 1/1/2 points | Adds 15/30/50 percentage points to projectile-extraction chance. |
| Internal Bleeding Control | Levels 1/5/10; costs 1/1/1 points | Adds 15/30/50 percentage points to internal-bleeding treatment chance. |

### Medicine XP

Medicine treatment XP has level caps. "Below level 10" means levels 0-9.

| Activity | Completion XP | Success bonus | XP availability |
| --- | ---: | ---: | --- |
| Bandage an Inedia deep wound | 5 | - | Below Medicine level 5 |
| Stabilize a fracture | 10 | - | Below Medicine level 10 |
| Deep-wound closure | 10 | +20 | Completion below 10; success bonus below 15 |
| Retained-projectile extraction | 20 | +50 | Completion below 10; success bonus below 20 |
| Internal-bleeding treatment | 20 | +50 | Completion below 10; success bonus below 20 |

A failed surgical attempt still receives completion XP while below the completion cap. A successful deep-wound closure therefore gives 30 XP below level 10 and 20 XP at levels 10-14. Successful projectile extraction or internal-bleeding treatment gives 70 XP below level 10 and 50 XP at levels 10-19.

Clinical examinations, CPR, Nutrition information, and assembling or restocking a Surgical Kit do not currently award Medicine XP.

See [Medicine Skill and Advanced Care](MedicineSkill) for examination, treatment, surgery, and equipment details.

## Technical

Technical is a shared perk-point container for fabrication, mechanics, chemistry, gunsmithing, security systems, explosives, electronics, computers, communications, and piloting. Its specialty branches function as three-rank subskills, while the main Technical level automatically improves generic item dismantling.

Each Technical level awards one point. The nine three-rank specialties cost four points each to complete, and Piloting costs another four points. Buying everything would require 40 points, while level 20 supplies only 20, so characters must specialize.

### Generic Dismantling Passive

The generic **Scrap** action starts at four seconds and deals 10 damage to its tool. Technical level reduces both costs and adds 2 percentage points per level to material recovery. Recovery begins with item condition plus a 10-percentage-point baseline and is capped at 100%.

| Technical level | Scrap time | Tool damage | Recovery bonus | Ruined x1 recovery chance |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 4.00 s | 10.00 | +0% | 10% |
| 1 | 3.61 s | 9.70 | +2% | 12% |
| 5 | 2.25 s | 8.50 | +10% | 20% |
| 10 | 1.00 s | 7.00 | +20% | 30% |
| 15 | 1.00 s | 5.50 | +30% | 40% |
| 20 | 1.00 s | 4.00 | +40% | 50% |

For an output with a pristine quantity of one, the final recovery multiplier is its chance to spawn. Larger outputs provide the guaranteed whole amount and roll any fractional remainder for one additional unit. Failed recovery can therefore produce nothing; the target is still consumed and the tool is still damaged. See [Technical Skill](TechnicalSkill#generic-dismantling) for the complete player-facing explanation.

### Technical Perks

| Perk | Rank requirements | Current player-facing use |
| --- | --- | --- |
| Fabrication | Levels 1/5/10; costs 1/1/2 points | Gates supported advanced crafting and repair recipes. |
| Mechanics | Levels 1/5/10; costs 1/1/2 points | Improves vehicle inspection; rank III gates vehicle-component salvage. |
| Chemistry | Levels 1/5/10; costs 1/1/2 points | Gates supported chemical and ammunition recipes. |
| Biology | Levels 1/5/10; costs 1/1/2 points | Improves fertilizer efficiency, pesticide outcomes, viable-seed recovery, and exotic plant research; also gates Biological Sample and Pathogen Vial procedures at the Laboratory Workbench. |
| Gunsmithing | Levels 1/5/10; costs 1/1/2 points | Gates supported ammunition and firearm workbench recipes. |
| Locksmithing | Levels 1/5/10; costs 1/1/2 points | Gates supported lock bypass and provides 3/4/5 minigame attempts. |
| Electronics | Levels 1/5/10; costs 1/1/2 points | Reserved for supported electrical interactions; no additional broad passive effect. |
| Demolitions | Levels 1/5/10; costs 1/1/2 points | Gates supported explosive disarming and provides 3/4/5 minigame attempts. |
| Computers | Levels 1/5/10; costs 1/1/2 points | Reserved for supported computer interactions; no additional broad passive effect. |
| Communications | Levels 1/5/10; costs 1/1/2 points | Reserved for supported radio/beacon interactions; no additional broad passive effect. |
| Piloting | Level 5; costs 4 points | Allows helicopter engine operation from the pilot seat. |

### Biology

Biology does not restrict planting or ordinary harvesting. It changes fertilizer efficiency, the reliability of a completed Anti-Pests Spray treatment, and the number of viable seeds recovered.

| Biology rank | Fertilizer effect | Guaranteed pesticide cure | Food seeds per eligible recovery | Cash-crop seed harvest |
| --- | ---: | --- | ---: | --- |
| None | x0.5 | None | 50% chance of 1; otherwise 0 | Unavailable |
| I | x1.0 | Food crops | 1 | Tobacco 0-1; Cannabis 0-1; Coca 0-1 |
| II | x1.2 | Food crops, Tobacco, and Cannabis | 2 | Tobacco 1-2; Cannabis 1; Coca 0-1 |
| III | x1.5 | Food crops, Tobacco, Cannabis, and Coca | 3 | Tobacco 1-2; Cannabis 1; Coca 1-2 |

Cash crops planted without Biology begin infested. Below a crop's guaranteed-cure rank, one completed pesticide treatment has a 50% chance to cure it; a failed treatment cannot be repeated on that plant.

Cash-crop seed harvesting is a separate choice at maturity and forfeits the normal crop harvest. Every `0-1` and `1-2` seed result is an even 50/50 roll.

Biology also governs [Laboratory Workbench procedures](ChemistryWorkbench): rank I identifies exotic seeds and seedlings, improves Biological Samples, and permits writing the shared Chemistry Notebook. Rank II unlocks exotic plant research and combines with Pharmaceuticals I to prepare Pathogen Vials. Rank III improves Exotic Seed germination and combines with Pharmaceuticals II to improve Pathogen Vials.

See [Technical Biology](TechnicalSkill#biology) for the perk summary and [Agriculture](Agriculture) for fertilizer quantities, crop yields and times, infestation rules, food eligibility, and seed recovery.

### Technical XP

| Activity | Technical XP |
| --- | ---: |
| Salvage a Mechanics-gated vehicle component | 4 |
| Successfully bypass a supported lock | 2 |
| Successfully disarm a supported explosive or UXO | 4 |

Vehicle inspection, piloting, failed lock/disarm attempts, and current Technical-gated crafting do not award Technical XP.

See [Technical Skill](TechnicalSkill) for vehicle inspection, lockpicking, disarming, crafting gates, and piloting details.
