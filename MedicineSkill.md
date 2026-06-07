# Medicine Skill and Advanced Care

Flashpoint's Medicine skill works alongside the Inedia Medical System. It adds medical training, patient examinations, faster first aid, surgical specialization, and preparation of surgical supplies.

Medicine levels award one perk point each. Reaching a required skill level does not grant a perk automatically: perk points must be spent in the skills interface.

## What Flashpoint Changes

Inedia remains the underlying injury and treatment system. Flashpoint changes how effectively characters can use parts of it:

- Adds the Medicine skill, medical textbooks, perk progression, and Medicine XP.
- Adds clinical examinations and stethoscope-assisted diagnosis.
- Reduces untrained surgery success rates, then restores or improves them through specialist perks.
- Adds surgical-glove hygiene, glove damage, and equipment contamination rules.
- Requires Pharmaceuticals I to assemble or restock Surgical Kits.
- Changes the later-stage retained-projectile pain floor and internal-bleeding blood-loss handler.

Inedia's injuries, medication requirements, procedure blood loss, bandaging, splinting, and infection from an unsterilized surgical item still apply.

## Gaining Medicine Experience

| Action | Medicine XP |
| --- | ---: |
| Bandage a deep wound | 5 |
| Stabilize a fracture | 10 |
| Attempt deep wound closure | 10 |
| Successfully close a deep wound | 20 additional |
| Attempt projectile extraction | 20 |
| Successfully extract a projectile | 50 additional |
| Attempt internal bleeding surgery | 20 |
| Successfully stop internal bleeding | 50 additional |

Death removes 10% of accumulated skill experience.

### Medical Textbooks

Medical textbooks provide large amounts of Medicine XP when read within their intended level range.

| Book | Level range | XP |
| --- | ---: | ---: |
| IDAP First Aid Guide | 0-10 | 300 |
| Netter Atlas of Human Anatomy | 8-42 | 500 |
| Principles of Pathology | 20-30 | 1,200 |
| Clinical Medicine and Therapeutics | 28-38 | 3,000 |
| Harrison's Principles of Internal Medicine | 40-50 | 6,000 |

Reading requires at least 50% sleep and consumes 40 percentage points of sleep, as well as some food and water. The same title may be read repeatedly, but each successful reading damages the book.

Check the book's level range before reading. Attempting a book that is too difficult or too basic still consumes the reading resources.

## Perks

| Perk | Ranks and requirements | Effect |
| --- | --- | --- |
| First Aid | I: level 1, 1 point; II: level 5, 2 points; III: level 15, 3 points | Each rank removes one second from deep-wound bandaging and fracture stabilization, to a minimum of one second. Each rank also adds one point of shock recovery after CPR. |
| Clinical Examination | I: level 1, 1 point; II: level 5, 3 points | Enables examination of other players and improves the basic patient report. |
| Trauma Assessment | I: level 5, 1 point; II: level 10, 3 points | Detects fractures and deep wounds, then adds retained projectiles, internal bleeding, and treatment status. |
| Pain Assessment | I: level 5, 1 point; II: level 10, 3 points | Reports pain severity and location, then adds severity by body area and warns when medication may be masking pain. |
| Infection Screening | I: level 10, 4 points; II: level 15, 8 points | Detects fever and illness signs, then identifies broad categories such as respiratory illness, gastrointestinal illness, wound infection, toxic exposure, or neurological illness. |
| Pharmaceuticals | I: level 5, 3 points; II: level 10, 5 points; III: level 20, 9 points | Pharmaceuticals I unlocks assembling and restocking surgical kits. |
| Wound Closure | Levels 5/10/15/20/25; costs 1/2/2/3/3 points | Adds 10 percentage points per rank to deep wound closure success. |
| Projectile Extraction | Levels 10/15/20/25/30; costs 2/2/3/4/5 points | Adds 10 percentage points per rank to projectile extraction success. |
| Internal Bleeding Control | Levels 10/15/20/25/30; costs 2/2/3/4/5 points | Adds 10 percentage points per rank to internal bleeding surgery success. |

At present, the Surgical Kit recipes use **Pharmaceuticals I**. This module does not assign an additional recipe or treatment requirement to Pharmaceuticals II or III.

## Clinical Examination

Clinical Examination I allows you to examine another living player while crouched. Your hands must be empty unless you are holding a usable stethoscope.

A normal examination takes six seconds. A stethoscope held in your hands or worn in the eyewear slot reduces this to one second, provides additional information, and takes a small amount of damage with each use. Examinations also consume a small amount of food, water, and sleep energy.

The report is shown to the examiner:

- **Clinical Examination I:** physical condition, bleeding severity, and overall trauma.
- **Clinical Examination II:** also shows blood level, whether blood is regenerating or being lost, energy, and hydration.
- **Stethoscope with Clinical I:** adds a general blood-level reading.
- **Stethoscope with Clinical II:** gives exact current and maximum blood values and an exact net blood-flow rate.
- **Trauma Assessment I:** identifies fractures and deep wounds and lists affected body areas.
- **Trauma Assessment II:** adds fracture stability, deep-wound bandage effectiveness, retained projectiles by body area, and internal bleeding.
- **Stethoscope with Trauma Assessment I:** can reveal internal bleeding before Trauma Assessment II.
- **Pain Assessment I:** reports overall pain and affected body areas.
- **Pain Assessment II:** reports pain severity in each affected area and warns when painkillers may be masking symptoms.
- **Infection Screening I:** reports fever and general illness signs.
- **Infection Screening II:** identifies broad illness categories. It does not name the exact disease.
- **Stethoscope with Infection Screening I:** can identify respiratory signs before Infection Screening II.

## Surgery Success

Surgical perks do not hard-lock Inedia procedures. Flashpoint instead lowers the starting chances and lets trained surgeons improve them by 10 percentage points per relevant perk rank.

The values below are shown as **self treatment / treating another player**:

| Procedure and tool | Standard Inedia | Flashpoint, no perk | Flashpoint, rank V |
| --- | ---: | ---: | ---: |
| Close deep wound with Sewing Kit | 30% / 40% | 10% / 20% | 60% / 70% |
| Close deep wound with Surgical Kit | 90% / 100% | 40% / 50% | 90% / 100% |
| Extract projectile with a supported knife or bayonet | 20% / 30% | 10% / 20% | 60% / 70% |
| Extract projectile with Surgical Kit | 70% / 80% | 30% / 40% | 80% / 90% |
| Stop internal bleeding with Surgical Kit | 30% / 40% | 10% / 20% | 60% / 70% |

The displayed action text shows the final success chance when medication tips are enabled.

### Pain Control and Preparation

These are standard Inedia requirements and are not replaced by the Medicine skill:

- Deep wound closure requires at least a light painkiller effect.
- Projectile extraction requires at least a medium painkiller effect.
- Internal bleeding surgery requires a strong painkiller effect.
- A bandage over the affected area must be removed before surgery.

Failed procedures still consume supplies and cause the procedure's blood loss. Treating another player generally starts with a better chance than treating yourself.

### Surgical Hygiene

Inedia already infects a patient when an unsterilized item is used. Flashpoint adds glove-dependent contamination and success penalties on top of that rule.

For the safest operation, begin with a disinfected tool or Surgical Kit and disinfected, unruined surgical gloves.

- Ordinary gloves or ruined gloves subtract 20 percentage points from the success chance. The final chance cannot fall below 10%.
- No gloves do not reduce the success chance, but your hands become bloody and the surgical item is contaminated.
- Only disinfected, unruined surgical gloves prevent the surgical item from being contaminated before the procedure.
- The surgical item and surgical gloves become dirty after every completed procedure.
- Gloves take damage after surgery. If they tear, the surgeon takes minor damage and their hands become bloody.
- Operating with a dirty item causes Inedia blood infection with a 100% chance.

Disinfect both the equipment and a fresh pair of surgical gloves before each operation.

## Preparing Surgical Kits

Both recipes require Pharmaceuticals I.

### Assemble Surgical Kit

Combine a full pristine or worn Sewing Kit with Medical Tools. The Medical Tools may be up to badly damaged. Both ingredients are consumed and the resulting Surgical Kit starts at 50% quantity.

### Restock Surgical Kit

Combine Medical Tools with a non-full Surgical Kit. The Medical Tools are consumed and restore quantity based on their condition:

| Medical Tools condition | Quantity restored |
| --- | ---: |
| Pristine | 25 |
| Worn | 20 |
| Damaged | 15 |
| Badly damaged | 10 |

Using dirty Medical Tools or a dirty Sewing Kit contaminates the resulting Surgical Kit.

## Injury Behavior

### Standard Inedia Behavior

These important effects come from Inedia and remain active on Flashpoint:

- An unstabilized fracture prevents limb pain from falling below 80%. Stabilizing it lowers the floor to 50%.
- An unbandaged deep wound prevents limb pain from falling below 80%. Bandaging it lowers the floor to 50%.
- A retained projectile causes persistent pain and eventually begins adding heavy-metal poisoning.
- Painkillers suppress pain and its symptoms temporarily; they do not remove the underlying injury.
- Failed procedures still cause their configured blood loss and consume the used supplies.

### Flashpoint Overrides

Flashpoint changes two underlying injury handlers:

- A first-stage retained projectile contributes a 30% minimum pain floor. In standard Inedia, the second stage contributes a 50% minimum; on Flashpoint, it instead contributes 10%. Other active injuries can still impose a higher floor. Heavy-metal poisoning continues to accumulate, so reduced pain does not mean the projectile is safe to leave in place.
- Internal bleeding keeps torso pain at a minimum of 30% and drains 0.4 blood units per second. Blood-clotting medication reduces the blood-loss rate, but the injury does not expire or close by itself. Surgery is required to remove it.

Pain Assessment II warns the examiner when medication may be masking a patient's symptoms.

See the [Inedia visual reference](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN) for status icons and the [full Inedia medicine guide](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Medicine-guide) for the underlying medications and treatment system.
