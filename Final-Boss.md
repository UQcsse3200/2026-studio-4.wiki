## Overview

Grandpa is the game's three-stage Final Boss.

**Feature ticket:** [Final Boss (Grandpa) #93](https://github.com/UQcsse3200/2026-studio-4/issues/93)
## Overview

Grandpa is the game's three-stage Final Boss. The encounter combines shielded summon waves, timed opportunities to damage the boss, movement penalties, ice attacks and a statue-based finale. The player must respond to changing attack patterns and visible warnings. The encounter ends with Grandpa returning alive in his peaceful form.

**Feature ticket:** [Final Boss (Grandpa) #93](https://github.com/UQcsse3200/2026-studio-4/issues/93).

**Implementation baseline:** [main `521e21b`](https://github.com/UQcsse3200/2026-studio-4/commit/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8), merged through [PR #161](https://github.com/UQcsse3200/2026-studio-4/pull/161) on 16 September 2026. The behaviour and default values below describe this revision.

## Feature Responsibilities

According to the feature ticket:

* **Eden (@edenyzh):** shared Final Boss framework, Stage 1 and Stage 3.
* **Chananyu (@MaidOfFire67):** Stage 2.

The stages share one Grandpa entity, health pool and phase controller. Gameplay changes between stages without replacing the boss entity.

## Encounter Progression

Health percentages refer to Grandpa's maximum health, which defaults to 100 HP.

| Phase | Boss damage rules | Progression condition |
| --- | --- | --- |
| Stage 1, Wave 1 | Shielded at full health | Remove all eight summons. |
| Stage 1 break | Receives 25% of normal incoming damage; health cannot fall below 90% | The full seven-second break expires. |
| Stage 1, Wave 2 | Shielded | Remove all sixteen summons; health is then set to 80%. |
| Stage 2 | Vulnerable after the protected handover | Reach 60% health to trigger Stage 3. |
| Stage 3, Wave 1 | Vulnerable, including during recovery | Reach 20% health to trigger the charge. |
| Stage 3 charge | Shielded at the 20% health floor | Three seconds elapse. |
| Stage 3, Wave 2 | Grandpa is hidden; each statue has its own hit counter | Defeat all five statues. |
| Peaceful ending | Grandpa remains alive and invulnerable | Complete the return transformation and show the ending dialogue. |

A three-second protected handover separates Stage 1 from Stage 2 and Stage 2 from Stage 3. Health floors prevent a powerful hit from skipping the intended combat phases.

## Gameplay

### Stage 1: Summons and Temporary Vulnerability

Grandpa appears peacefully, transforms into the Wizard and casts before the summon waves.

During **Wave 1**, eight explosive summons approach the player at the slower movement speed. A proximity-triggered explosion has a one-second warning, giving the player time to leave its area. A ranged hit can trigger earlier detonation. Grandpa moves towards the player in steps with pauses while avoiding summons.

Remaining within 1.5 world units of Grandpa causes five damage every second, subject to normal combat protections. Actual player health loss produces a brief red flash. Grandpa stays shielded while the summons remain.

When all eight summons are removed, Grandpa stops for a **seven-second break** and takes only 25% of normal incoming damage. Reaching the 90% health floor restores his shield immediately; the remaining break time still runs.

During **Wave 2**, sixteen faster summons appear and detonate without the first wave's warning delay. Grandpa retreats using the edge-movement mode, stays shielded and no longer applies Wave 1 proximity damage. Petrification adds a separate warning-and-dodge mechanic.

### Stage 1: Petrification Timing

Petrification is a temporary movement slowdown. Its red targeting circle records the player's position once and remains fixed.

1. The red circle flashes for **0.5 seconds**. This warning applies no petrification penalty.
2. When the warning ends, the player's current position is checked against the **1.2-world-unit radius**.
3. Remaining inside or on the boundary applies a **0.5 movement-speed multiplier for two seconds**. Leaving before the check avoids that cast; returning after it has resolved does not cause a hit.
4. The actual penalty displays red blinking and a status indicator. This effect is separate from the brief flash caused by ordinary health loss.
5. A **2.5-second cooldown** starts after resolution. The next warning also waits for any previous petrification penalty to end.

The shared status-effect system applies and expires the slowdown. Repeated requests refresh its duration instead of compounding the reduction. Removing the effect preserves unrelated effects and any changes made to base movement speed.

Clearing Wave 2 removes the Boss-owned petrification effect, sets Grandpa to 80% maximum health and completes Stage 1.

### Stage 2: Charge Attacks and Recovery

Stage 2 uses charge movement and periodic close-range damage. The configured attack and stationary recovery periods are 20 and seven seconds respectively. Contact damage is disabled during recovery.

At 60% maximum health, Stage 2 charge behaviour is cancelled and the protected handover to Stage 3 begins.

### Stage 3, Wave 1: Ice Volleys and Freeze

Grandpa maintains distance while firing ice fans containing three projectiles: one in the centre and two at ±30 degrees. Static walls block the projectiles.

Two volleys are separated by 1.6 seconds. After the second volley, Grandpa stops for a three-second recovery, including one repositioning teleport after 0.25 seconds. Existing projectiles remain active, and the boss remains vulnerable. The next volley cycle begins when recovery ends.

An ice hit triggers the following sequence:

1. Lock new player movement, dash and attack actions and interrupt the current volley cycle.
2. Grandpa moves for one second, then teleports beside the player.
3. After 0.25 seconds, attempt one strike.
4. An in-range strike applies ten damage through the normal combat rules, releases the Boss-owned freeze and is followed by a retreat teleport.
5. A missed strike does not repeat. The freeze ends after its three-second maximum duration.

This freeze uses a control lock rather than modifying movement-speed buffs. Stage transitions, player defeat and disposal release the Boss-owned lock.

### Stage 3, Wave 2: Statues and Jumping

At 20% maximum health, Grandpa becomes shielded and charges for three seconds. Ice projectiles and freeze are cleared. Grandpa and his health display disappear, his collision body is disabled, and five statues appear.

**SPACE temporarily performs a jump instead of a dash.** An on-screen hint explains the change. The player can move and attack while airborne.

Statues alternate movement and pauses and take turns attacking through a shared scheduler. Each slam has a 0.6-second warning and a 0.9-second jump before landing creates an expanding ring-shaped shockwave.

A sufficiently timed player jump avoids the moving ring edge. Each ring resolves player contact once, including a successful jump over it, so landing inside an already-passed ring is safe.

Each statue requires **ten distinct accepted positive weapon hits**, independent of weapon damage. Hits 3, 6 and 9 request an evasive teleport without resetting the hit count. A successful evade cancels that statue's current slam and restarts recovery; blocked destinations are retried.

As statues break, survivors gradually gather into a tighter formation and attack more frequently:

| Living statues | Target interval between warning starts across the encounter |
| --- | --- |
| 5 | 3.0 seconds |
| 4 | 2.7 seconds |
| 3 | 2.4 seconds |
| 2 | 2.1 seconds |
| 1 | 1.8 seconds |

These are encounter-wide intervals. Active warnings and jumps retain their full durations; an individual attack can be delayed by recovery or an evade. Movement routes and teleport destinations use wall and actor-clearance checks.

### Tornadoes and the Peaceful Ending

Each of the first four defeated statues leaves one tornado, with a maximum of four visible or pending tornadoes. An obstructed spawn waits for a clear position.

Tornadoes wander slowly, pursue a nearby visible player and resume wandering when the player moves away. Movement uses camera bounds, wall checks and clearance from other tornadoes, statues and reserved statue routes.

**Sprint 2 tornadoes do not cause contact damage, knockback or additional status effects.**

The final statue spawns no fifth tornado. Existing tornadoes stop and dissolve with grey-white effects, pending spawns are cancelled, and remaining shockwaves and camera shake are cleared. Normal SPACE dash behaviour returns.

A 1.2-second transformation brings peaceful Grandpa back near the player's current position, using camera and obstacle checks. He remains alive and invulnerable. The ending dialogue and encounter-completion event follow the transformation. Continue or Enter advances the dialogue and releases its control lock when finished.

## Current Sprint Scope

The merged implementation includes all three stages, shared status-effect integration, the statue and tornado finale, player feedback and ending dialogue functionality.

Tornado damage and further combat balance tuning are deferred to a later sprint. The ending dialogue currently uses draft story text.

## Gameplay Source References

* [Stage 1 configuration](https://github.com/UQcsse3200/2026-studio-4/blob/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8/source/core/src/main/com/csse3200/game/entities/configs/FinalBossStageOneConfig.java).
* [Stage 2 configuration](https://github.com/UQcsse3200/2026-studio-4/blob/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8/source/core/src/main/com/csse3200/game/entities/configs/FinalBossStageTwoConfig.java).
* [Stage 3 configuration](https://github.com/UQcsse3200/2026-studio-4/blob/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8/source/core/src/main/com/csse3200/game/entities/configs/FinalBossStageThreeConfig.java).
* [Petrification timing and integration](https://github.com/UQcsse3200/2026-studio-4/blob/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8/source/docs/final-boss-petrification-status.md).
* [Current statue escalation, tornado lifecycle and Grandpa return placement](https://github.com/UQcsse3200/2026-studio-4/blob/521e21b69cd6ea1b5d7b6432a7711308fdfa3ad8/source/docs/final-boss-tornado-finale.md).

## Documentation AI Assistance

ChatGPT (Codex) assisted with drafting and organising this gameplay documentation using feature ticket #93 and the reviewed main implementation. Eden is responsible for reviewing and editing the text before publication. The corresponding prompts, incorporated output and verification are to be included in the Sprint 2 SAF AI-use disclosure.