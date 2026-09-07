# Medicine Skill and Advanced Care

Flashpoint's Medicine skill works alongside the Inedia Medical System. It adds medical training, patient examinations, faster first aid, surgical specialization, and preparation of surgical supplies.

Medicine levels award one perk point each. Reaching a required skill level does not grant a perk automatically: perk points must be spent in the skills interface.

For a short explanation of every skill and perk, see [Skills and Perks](Skills).

## What Flashpoint Changes

Inedia remains the underlying injury and treatment system. Flashpoint changes how effectively characters can use parts of it:

- Adds the Medicine skill, medical textbooks, perk progression, and Medicine XP.
- Adds clinical examinations and stethoscope-assisted diagnosis.
- Makes blood collection and IV placement depend on First Aid training, with retryable missed-vein attempts and XP for completed procedures.
- Reduces untrained surgery success rates, then restores or improves them through specialist perks.
- Adds surgical-glove hygiene, glove damage, and equipment contamination rules.
- Allows ordinary and hemostatic bandages to pack an existing open wound as a less damaging follow-up treatment for retained projectiles or internal bleeding.
- Requires Pharmaceuticals I to assemble or restock Surgical Kits and to prepare Pathogen Vials at a Laboratory Workbench.
- Changes the later-stage retained-projectile pain floor and internal-bleeding blood-loss handler.

Inedia's injuries, medication requirements, procedure blood loss, bandaging, splinting, and infection from an unsterilized surgical item still apply.

## Gaining Medicine Experience

The wound and surgery XP rewards below have level caps. "Below level 10" means Medicine levels 0-9.

| Action | Completion XP | Success bonus | XP availability |
| --- | ---: | ---: | --- |
| Complete blood collection, blood transfusion or saline treatment | 5 | - | No additional level cap |
| Bandage a deep wound | 5 | - | Below Medicine level 5 |
| Stabilize a fracture | 10 | - | Below Medicine level 10 |
| Deep-wound closure | 10 | +20 | Completion below 10; success bonus below 15 |
| Projectile extraction | 20 | +50 | Completion below 10; success bonus below 20 |
| Internal-bleeding treatment | 20 | +50 | Completion below 10; success bonus below 20 |

Failed surgery still grants completion XP while the character is below its completion cap. Successful deep-wound closure gives 30 XP below level 10 and 20 XP at levels 10-14. Successful projectile extraction or internal-bleeding treatment gives 70 XP below level 10 and 50 XP at levels 10-19.

Death removes 10% of accumulated skill experience.

### Medical Textbooks

Medicine uses five textbook tiers across the current 20-level progression.

| Book | Skill levels | XP |
| --- | ---: | ---: |
| IDAP First Aid Guide | 0-5 | 100 |
| Netter Atlas of Human Anatomy | 4-10 | 200 |
| Principles of Pathology | 9-15 | 300 |
| Clinical Medicine and Therapeutics | 14-17 | 500 |
| Harrison's Principles of Internal Medicine | 17-19 | 1,000 |

The fifth book is configured through level 20, but level 20 is already the skill maximum and cannot gain more XP. This final volume is exceptionally rare and can appear only in underground storage or contaminated areas.

Reading takes eight seconds and requires more than 32% sleep. A successful reading consumes 200 hydration, 200 energy, 30% sleep, and 1% general stamina. The Livonia development server allows the same title to be read repeatedly; each successful reading damages the book.

A book that is too difficult, too basic, or unusable at maximum skill gives no XP and does not consume the successful-reading resource costs.

## Blood Collection and IV Placement

Drawing blood into a bag, giving blood, and administering saline each require a successful needle-placement attempt. The person performing the action has a 40% success chance without First Aid, rising to 60%, 80% and 100% with First Aid I, II and III. Self-treatment uses the same chances.

A missed vein ends the attempt, costs the patient 2 health and adds 10 percentage points of arm pain. A conscious patient gives a hurt sound and briefly flinches, subject to the normal stance restrictions on hit animations. The supplies remain intact and can be used to try again. Once placement succeeds, the procedure proceeds normally, including existing blood compatibility and contamination rules.

Completing the procedure awards the operator 5 Medicine XP, including during self-treatment. A full blood collection, an emptied transfusion bag or completed saline administration qualifies. Failed placement, partial procedures and cancellations award no XP. Normal XP modifiers apply.

## Perks

| Perk | Ranks and requirements | Effect |
| --- | --- | --- |
| First Aid | Levels 1/5/10; costs 1/1/1 points | Removes 1/2/3 seconds from deep-wound bandaging and fracture stabilization, to a minimum of one second, and adds 1/2/3 shock recovery after CPR. Blood collection and blood/saline IV placement succeed at 60%/80%/100%, versus 40% without First Aid. |
| Clinical Examination | Levels 1/5; costs 1/1 points | Enables examination of other players and improves the basic patient report. |
| Trauma Assessment | Levels 1/5; costs 1/1 points | Detects fractures and deep wounds, then adds retained projectiles, internal bleeding, and treatment status. |
| Pain Assessment | Levels 1/5; costs 1/1 points | Reports pain severity and location, then adds severity by body area and warns when medication may be masking pain. |
| Infection Screening | Levels 1/5; costs 1/1 points | Detects fever and illness signs, then identifies broad categories such as respiratory illness, gastrointestinal illness, wound infection, toxic exposure, or neurological illness. |
| Nutrition | Level 1; costs 1 point | Displays detailed supported food information and contamination warnings. |
| Pharmaceuticals | Levels 1/5/10; costs 1/2/3 points | Unlocks Workshop medical production, including Diagnostic Test Kits at II and Antibiotics at III. Rank I also unlocks assembling/restocking Surgical Kits and, with Biology II, preparing Pathogen Vials. Rank II and Biology III unlock improving Pathogen Vials. |
| Wound Closure | Levels 1/5/10; costs 1/1/2 points | Adds 15/30/50 percentage points to deep-wound closure success. |
| Projectile Extraction | Levels 1/5/10; costs 1/1/2 points | Adds 15/30/50 percentage points to projectile-extraction success. |
| Internal Bleeding Control | Levels 1/5/10; costs 1/1/1 points | Adds 15/30/50 percentage points to internal-bleeding treatment success. |

Workshop production requires **Pharmaceuticals I** for Bandage Dressing, **II** for Diagnostic Test Kits, and **III** for Antibiotics and Morphine. Empty Auto-Injectors require **Fabrication I**. See [Workshop medical recipes](WorkshopRecipes#medical) for the full ingredient, perk, module and power requirements.

The Surgical Kit recipes use **Pharmaceuticals I**. At the Laboratory Workbench, preparing a Pathogen Vial requires **Pharmaceuticals I + Biology II**, while improving an existing Pathogen Vial requires **Pharmaceuticals II + Biology III**. See [Laboratory Workbench biological procedures](ChemistryWorkbench#biological-procedures).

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

Surgical perks do not hard-lock Inedia procedures. Flashpoint lowers the starting chances and lets trained surgeons add 15/30/50 percentage points with the three ranks of the relevant perk.

The values below are shown as **self treatment / treating another player**:

| Procedure and tool | Standard Inedia | Flashpoint, no perk | Flashpoint, rank III |
| --- | ---: | ---: | ---: |
| Close deep wound with Sewing Kit | 30% / 40% | 10% / 20% | 60% / 70% |
| Close deep wound with Surgical Kit | 90% / 100% | 40% / 50% | 90% / 100% |
| Extract projectile with a supported knife or bayonet | 20% / 30% | 10% / 20% | 60% / 70% |
| Extract projectile with Surgical Kit | 70% / 80% | 30% / 40% | 80% / 90% |
| Stop internal bleeding with Surgical Kit | 30% / 40% | 10% / 20% | 60% / 70% |
| Pack wound with Bandage Dressing | Not available | 10% / 10% | 55% / 60% |
| Pack wound with Hemostatic Bandage | Not available | 10% / 20% | 60% / 70% |

The displayed action text shows the final success chance when medication tips are enabled.

### Emergency Wound Packing

`BandageDressing` and `TerjeBandageHemostatic` can be used to pack an open deep wound as a follow-up attempt to extract a retained projectile or stop internal bleeding. Tourniquets cannot be used for wound packing.

- Projectile packing requires an open, unbandaged deep wound on the body area containing the selected projectile.
- Internal-bleeding packing requires an open, unbandaged torso deep wound.
- A normal operation or knife attempt opens or aggravates the relevant deep wound when it begins, even if that attempt fails. This can make wound packing available afterward.
- If the initial operation succeeds, no packing is necessary and the packing action will not appear.
- Packing requires no painkiller effect and causes no additional procedure blood loss or deep-wound aggravation.
- Each attempt consumes one bandage. A failed attempt otherwise leaves the patient's injuries unchanged.
- A successful attempt removes the selected projectile or stops the internal bleeding. It does not close or cover the deep wound; bandage the wound normally afterward.
- Projectile Extraction and Internal Bleeding Control perks improve the corresponding packing success chance normally. Packing attempts and successes also award the usual Medicine XP for those procedures.

The regular Bandage Dressing is configured at 5% self / 10% assisted before modifiers, but Flashpoint's global minimum raises a final chance below 10% to 10%. The Hemostatic Bandage starts at 10% self / 20% assisted. Ordinary or ruined gloves can still reduce the calculated chance by 20 percentage points, subject to the same 10% minimum.

### Pain Control and Preparation

These are standard Inedia requirements and are not replaced by the Medicine skill:

- Deep wound closure requires at least a light painkiller effect.
- Projectile extraction requires at least a medium painkiller effect.
- Internal bleeding surgery requires a strong painkiller effect.
- A bandage over the affected area must be removed before surgery.

These painkiller requirements apply to normal procedures, not emergency wound packing. Failed normal procedures still consume supplies and cause the procedure's blood loss. Treating another player generally starts with a better chance than treating yourself.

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

Wound packing is exempt from the surgical-tool contamination cycle: using one bandage does not make the remaining stack dirty and does not damage or contaminate surgical gloves. An already contaminated bandage can still transmit infection through Inedia's normal item-to-wound rules.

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

## Smoking

Smoking can provide short-term pain relief, but it is not safe medical treatment:

- Finishing a cigarette always costs 10 health and 100 hydration. It has a 50% chance to provide the light painkiller effect for four minutes.
- Finishing a cannabis joint has a 95% chance to provide the light painkiller effect for six minutes. The other 5% of the time, it causes immediate vomiting instead.
- Joints retain their cannabis effects while being smoked, including visual distortion and possible coughing or laughter.

Pain relief only masks pain and its symptoms. It does not treat the underlying injury or remove the need for proper care.

## Cocaine

Cocaine can be consumed either from a Cocaine Baggie or directly as loose Cocaine Powder:

- Sniffing loose Cocaine Powder consumes three powder quantity.
- Consuming a Cocaine Baggie consumes one baggie.
- Either method immediately costs 30 health, 50 shock, and 800 hydration, then keeps stamina filled for five minutes. Repeated use resets the five-minute stimulant duration.
- Cocaine normally adds heavy-metal contamination. If the character is already above the current high-contamination threshold, the implementation instead removes a small amount.

The health and hydration costs are immediate and can be dangerous. The stimulant effect does not prevent the character from collapsing due to health, shock, dehydration, poisoning, or other injuries.

See [Custom Crafting & Interactions](CustomCrafting#cannabis--cocaine-processing) for packaging and unpacking instructions.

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
