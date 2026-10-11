# Medicine Skill and Advanced Care

Flashpoint's Medicine skill works alongside the Inedia Medical System. It adds medical training, patient examinations, faster first aid, surgical specialization, and preparation of surgical supplies.

Medicine levels award one perk point each. Reaching a required skill level does not grant a perk automatically: perk points must be spent in the skills interface.

[Examine a patient](#clinical-examination) | [Blood and IVs](#blood-collection-and-iv-placement) | [Surgery](#surgery-success) | [Perks](#perks)

## First Steps

**Start by identifying the injury.** Stop bleeding and stabilize fractures, then check for deep wounds, retained projectiles, or internal bleeding. A trained teammate can examine you; a Diagnostic Test Kit helps identify illness.

Painkillers mask symptoms but do not heal the cause. Reduced pain does not mean a retained projectile or internal injury is safe to ignore.

## Clinical Examination

With **Clinical Examination I**, crouch beside another living player. Keep your hands empty or hold a usable **Stethoscope**.

Examination takes **six seconds**, or **one second** with a Stethoscope held or worn in the eyewear slot. It costs a little food, water, and sleep and gives no XP. The report is shown to the examiner.

| Training | What the report adds |
| --- | --- |
| Clinical Examination I / II | Basic condition, bleeding, and trauma / blood level and flow, food, and hydration. |
| Trauma Assessment I / II | Fractures and deep wounds by area / treatment status, projectiles, and internal bleeding. |
| Pain Assessment I / II | Pain and affected areas / severity by area and a warning about painkiller masking. |
| Infection Screening I / II | Fever and illness signs / broad illness categories. |

A Stethoscope improves blood readings and can reveal internal bleeding or respiratory signs at the first relevant assessment rank. Examination does **not** name the exact disease; use a Diagnostic Test Kit for that.

## Blood Collection and IV Placement

Blood collection, blood transfusions, and saline IVs have a **40% needle-placement success chance** without First Aid, rising to **60% / 80% / 100%** at ranks I / II / III. Self-treatment uses the same chances.

A miss costs the patient **2 health and 10 points of arm pain**, but keeps the supplies so you can retry. Successful placement does not bypass blood compatibility or contamination rules.

Complete the procedure to earn **5 Medicine XP**. Failed placement, partial procedures, and cancellations give none.

## Surgery Success

The relevant surgery perk adds **15 / 30 / 50 percentage points** at ranks I / II / III. You can attempt these procedures untrained, but your chances are lower.

The values below are shown as **self treatment / treating another player**:

<details>
<summary>Success chances by procedure and tool</summary>

| Procedure and tool | No perk | Relevant rank III |
| --- | ---: | ---: |
| Close deep wound with Sewing Kit | 10% / 20% | 60% / 70% |
| Close deep wound with Surgical Kit | 40% / 50% | 90% / 100% |
| Extract projectile with a supported knife or bayonet | 10% / 20% | 60% / 70% |
| Extract projectile with Surgical Kit | 30% / 40% | 80% / 90% |
| Stop internal bleeding with Surgical Kit | 10% / 20% | 60% / 70% |
| Pack wound with Bandage Dressing | 10% / 10% | 55% / 60% |
| Pack wound with Hemostatic Bandage | 10% / 20% | 60% / 70% |

</details>

The displayed action text shows the final success chance when medication tips are enabled.

### Emergency Wound Packing

**Bandage Dressing** and **Hemostatic Bandage** can be used to pack an open deep wound as a follow-up attempt to extract a retained projectile or stop internal bleeding. Tourniquets cannot be used for wound packing.

- Projectile packing requires an open, unbandaged deep wound on the body area containing the selected projectile.
- Internal-bleeding packing requires an open, unbandaged torso deep wound.
- A normal operation or knife attempt opens or aggravates the relevant deep wound when it begins, even if that attempt fails. This can make wound packing available afterward.
- If the initial operation succeeds, no packing is necessary and the packing action will not appear.
- Packing requires no painkiller effect and causes no additional procedure blood loss or deep-wound aggravation.
- Each attempt consumes one bandage. A failed attempt otherwise leaves the patient's injuries unchanged.
- A successful attempt removes the selected projectile or stops the internal bleeding. It does not close or cover the deep wound; bandage the wound normally afterward.
- Projectile Extraction and Internal Bleeding Control perks improve the corresponding packing success chance normally. Packing attempts and successes also award the usual Medicine XP for those procedures.

Ordinary or ruined gloves reduce packing success by 20 percentage points, down to a minimum of 10%.

### Pain Control and Preparation

Prepare the patient before normal surgery:

- Deep wound closure requires at least a light painkiller effect.
- Projectile extraction requires at least a medium painkiller effect.
- Internal bleeding surgery requires a strong painkiller effect.
- A bandage over the affected area must be removed before surgery.

These painkiller requirements apply to normal procedures, not emergency wound packing. Failed normal procedures still consume supplies and cause the procedure's blood loss. Treating another player generally starts with a better chance than treating yourself.

### Surgical Hygiene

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

## Perks

Medicine perk ranks **II need Biology I**, and ranks **III need Biology II**. Pharmaceuticals II / III also needs Chemistry I / II. These are Technical perks.

**First Aid** improves everyday treatment. **Clinical Examination I** unlocks patient reports; Trauma Assessment, Pain Assessment, and Infection Screening add information to them. **Nutrition** works independently. Surgery perks improve success chances.

**Pharmaceuticals I** unlocks Surgical Kit assembly and restocking. Higher ranks unlock more medical production. See [Medicine perk effects and costs](Skills#medicine) and [Workshop medical recipes](WorkshopRecipes#medical).

## Gaining Medicine Experience

Treat injuries and read medical books. Blood collection and IV treatment award XP only when completed; some wound-treatment rewards stop at higher levels.

<details>
<summary>Treatment XP and level limits</summary>

The wound and surgery XP rewards below have level caps. "Below level 10" means Medicine levels 0-9.

| Action | Completion XP | Success bonus | XP availability |
| --- | ---: | ---: | --- |
| Complete blood collection, blood transfusion or saline treatment | 5 | - | No additional level cap |
| Bandage a deep wound | 5 | - | Below Medicine level 5 |
| Stabilize a fracture | 10 | - | Below Medicine level 10 |
| Deep-wound closure | 10 | +20 | Completion below 10; success bonus below 15 |
| Projectile extraction | 20 | +50 | Completion below 10; success bonus below 20 |
| Internal-bleeding treatment | 20 | +50 | Completion below 10; success bonus below 20 |

Failed surgery still grants completion XP while the character is below its completion cap. Successful deep-wound closure normally gives 30 XP below level 10 and 20 XP at levels 10-14. Successful projectile extraction or internal-bleeding treatment normally gives 70 XP below level 10 and 50 XP at levels 10-19. Completion XP is applied first; if it reaches the success-bonus level cap, that bonus is no longer awarded.

</details>

### Medical Textbooks

<details>
<summary>Book levels and XP</summary>

Medicine uses five textbook tiers across the current 20-level progression.

| Book | Skill levels | XP |
| --- | ---: | ---: |
| IDAP First Aid Guide | 0-5 | 100 |
| Netter Atlas of Human Anatomy | 4-10 | 200 |
| Principles of Pathology | 9-15 | 300 |
| Clinical Medicine and Therapeutics | 14-17 | 500 |
| Harrison's Principles of Internal Medicine | 17-19 | 1,000 |

Books can be reread on this server. Check [reading costs](Skills#reading) before starting.

</details>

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
- Cocaine normally adds heavy-metal contamination.

The health and hydration costs are immediate and can be dangerous. The stimulant effect does not prevent the character from collapsing due to health, shock, dehydration, poisoning, or other injuries.

See [Custom Crafting & Interactions](CustomCrafting#cannabis--cocaine-processing) for packaging and unpacking instructions.

## Injury Behavior

Fractures, deep wounds, and retained projectiles cause persistent pain. Bandaging or stabilizing an injury can reduce its pain without curing it. Painkillers provide temporary relief.

Retained projectiles eventually add heavy-metal poisoning. **Internal bleeding does not heal on its own**: blood-clotting medication slows the loss, but successful treatment is still needed.

Use the [medical icon guide](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Pain-System-Visual-Guide-EN) for symptoms and the [Inedia medicine guide](https://github.com/ysaroka/InediaInfectedAI/wiki/Inedia-Medicine-guide) for general medication information. This page covers Flashpoint's treatment differences.
