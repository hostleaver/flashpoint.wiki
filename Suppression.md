# Suppression

Suppression is a short-lived combat pressure effect caused by bullets passing close to a player. It is meant to make incoming fire feel dangerous even when it misses, without directly damaging the player, draining stamina, changing weapon stats, or taking control away.

The system reacts to near misses, not simply to gunshot sound. A shot must pass close to the player's upper body and must not be blocked by solid cover. This means hard cover should protect the player, while exposed movement through incoming fire should quickly become uncomfortable.

## What Causes Suppression

Suppression can be caused by:

- Other players firing near the local player.
- DayZ Expansion AI firing near a player.
- Automated turret fire passing near a player.

The effect is checked out to roughly 220 meters. A bullet path needs to pass within about 2.25 meters of the player to count. Shots that pass closer add more suppression, and nearby shots add more than distant shots.

Automatic fire does not apply every single bullet as a full independent effect. Each firing source is rate-limited to one suppression application every 175 ms, so sustained fire builds pressure without immediately maxing the effect.

## Player Experience

Suppression has three main layers:

- Camera impact: a quick shake or shock response when a near miss is registered.
- Visual narrowing: tunnel vision builds as suppression accumulates.
- Audio pressure: heavy suppression muffles the sound mix and can trigger tinnitus.

The intended feeling is panic and reduced awareness, not physical injury. A suppressed player can still run, shoot, reload, bandage, and make decisions normally, but the screen and audio should make staying exposed feel risky.

## Severity Bands

| Suppression level | Player-facing effect | Design meaning |
| ---: | --- | --- |
| 0-7 | No lasting effect, possible very small jolt from a weak near miss | Background combat noise or a marginal pass |
| 8-44 | Tunnel vision begins and grows with repeated near misses | The player is under active fire but can still operate clearly |
| 45-75 | Audio muffling starts, visual pressure is stronger | The player should want cover or movement immediately |
| 76-100 | Tinnitus can trigger, with maximum visual/audio pressure | Sustained or very close incoming fire |

The level caps at 100. Once incoming fire stops, suppression drains away quickly enough that it feels like a combat moment rather than a long-term debuff.

## Amount And Decay

Each valid near miss adds a suppression amount based on closeness and distance:

- A very close pass nearby can add up to about 18 suppression.
- A weak edge-of-radius pass nearby adds around 5 suppression.
- Long-range near misses are much lighter, around 1 to 4 suppression depending on closeness.

Suppression decays at about 14 points per second. While the player is heavily muffled, decay is about 18 points per second. In practice, light suppression clears quickly, while heavy stacked suppression usually lasts around five to six seconds after the firing stops.

## What It Does Not Do

Suppression currently does not:

- Drain stamina.
- Cause health, shock, blood, or sleep damage.
- Change weapon sway, recoil, accuracy, or reload speed.
- Persist after the immediate combat moment.
- Use ear protection or headset item lists for mitigation.

If ear protection is added later, it should probably reduce audio pressure and tinnitus first rather than removing the entire suppression system.

## Design Intent

The mechanic is tuned to encourage fire and movement. A single distant miss should not disable anyone, but several rounds cracking near a player should make exposed positions feel bad and make cover meaningful.

The best counterplay is positional: break line of fire, use hard cover, move unpredictably, or suppress the shooter back. Gear does not currently solve suppression by itself.

## Tuning Notes

The main balance knobs are:

- Effective range: currently about 220 meters.
- Near-miss radius: currently about 2.25 meters from the player.
- Per-source application rate: currently once every 175 ms.
- Per-shot gain: currently about 5 to 18 before distance scaling.
- Decay speed: currently 14 to 18 points per second.
- Effect thresholds: tunnel vision at 8, muffling at 45, tinnitus at 76.

Raising range or radius makes suppression more common. Raising gain makes burst and automatic fire spike harder. Lowering decay makes suppression linger longer after contact breaks.
