## Overview

Cerberus is a three-headed mini boss with independent head health, tethered movement and phase-based attacks.

The middle head also acts as the main body. The left and right heads are separate entities attached to it. Each head owns a different attack, which becomes unavailable when that head dies.

When the combined health of all three heads reaches 50% or below, Cerberus enters Phase 2. Living heads display a pulsing red aura, and attacks can run concurrently while retaining their individual cooldowns.

## Head Types and Default Statistics

Head | Health | Ability | Behaviour
-- | -- | -- | --
Left | 125 | Dark Mist | Creates a temporary mist area at the player’s position when cast.
Middle / Body | 250 | Lunge and Bite | Winds up, lunges towards a locked destination and can damage the player once per attack.
Right | 125 | Homing Projectile | Fires projectiles that continuously adjust their direction towards the player.

The default combined health is 500.

The middle head’s health and base attack are read from the cerberus configuration in NPCs.json. Each side head receives half the configured middle-head health.

The default middle-head attack damage is 20. The right head supplies 10 as projectile damage. 

The left head’s mist applies a movement-speed multiplier of 0.5 and doubles incoming damage while the player remains inside the area. CerberusMistComponent handles mist placement, duration, visuals, and entry/exit events. PlayerCerberusMistDebuffComponent connects those events to the player’s status effects.

The effects are removed when the player leaves the mist or when the mist is cleared. Re-entering the same mist does not stack its effects.

## Main Classes

Class | Responsibility
-- | --
CerberusFactory | Creates the three heads and connects their components to a shared attack coordinator.
CerberusDeathComponent | Preserves the main body until all heads have died.
CerberusMovementComponent | Controls normal pursuit within the tethered area and gives bite movement priority.
ChainRestrictionComponent | Restricts the main body to a fixed radius around its anchor.
HeadAttachmentComponent | Positions each side head relative to the main body.
CerberusBiteComponent | Controls windup, lunge, damage and cooldown.
CerberusMistComponent | Controls mist duration, area detection, rendering and entry/exit events.
CerberusProjectileComponent | Controls projectile cooldown, deferred creation and cancellation.
HomingProjectileMovementComponent | Moves projectiles towards the target with a travel-distance limit.
CerberusPhaseComponent | Detects the combined-health threshold and starts Phase 2.
CerberusAttackCoordinator | Controls sequential attacks in Phase 1 and concurrent attacks in Phase 2.
CerberusAnimationController | Controls the middle head’s default and attack animations.
CerberusEnrageVisualComponent | Renders a red aura around each living, enraged head.
CerberusMistSlowEffect | Applies a 0.5 multiplier to effective movement speed while the mist remains active.
PlayerCerberusMistDebuffComponent | Listens for mist entry/exit events and adds or removes the player's mist effects.


Cerberus-specific components are grouped in the com.csse3200.game.components.miniboss.cerberus package.

## Independent Head Death

Each head has its own CombatStatsComponent.

* Left-head death: clears the active mist and prevents further mist casts.
* Middle-head death: disables bite attacks and stops body movement. The main body remains available as the attachment parent for surviving side heads.
* Right-head death: prevents further firing and cancels queued projectile creation.
* All three heads dead: CerberusDeathComponent schedules disposal of the main body.

Side heads use EnemyDeathComponent(false) for their own disposal. A dying head also releases its attack opportunity so it does not block the remaining heads.

## Movement and Attachment

The main body follows the player within a circular area centred on a fixed anchor. The current tether radius is 3 world units.

CerberusMovementComponent limits the pursuit destination, while ChainRestrictionComponent corrects positions outside the boundary and removes outward velocity.

The room spawning code currently derives the anchor from Cerberus’s configured spawn position. It does not follow the player. If a room requires Cerberus to guard a gate, its spawn position should be placed accordingly.

Current side-head offsets relative to the body are:

Head | Offset
-- | --
Left | (-0.3f, 0.15f)
Right | (0.3f, 0.15f)

With debug rendering enabled, a cyan circle shows the movement boundary and a yellow line connects the anchor to the body.

## Attacks

### Left Head: Dark Mist

The mist is created at the player’s centre position when cast. Its position remains fixed for that cast.

Parameter | Value
-- | --
Cooldown | 5 seconds
Duration | 3 seconds
Cast range | 7 world units
Area radius | 2 world units

The component checks whether the player’s centre is inside the mist. Entering and leaving trigger events on the player, with the left-head entity supplied as the source.

The cooldown restarts when the mist expires. Head death, player death or component disposal clears an active mist and releases any current occupancy.

While the player remains inside the mist, `PlayerCerberusMistDebuffComponent` applies two shared status effects:

- Movement speed is multiplied by `0.5`.
- Incoming damage is doubled.

The effects are removed immediately when the player leaves the mist, the mist expires, the left head dies, the player dies, or the player debuff component is disposed. Re-entering the same mist does not stack the effects.

### Middle Head: Lunge and Bite

The attack follows these states:

READY → WINDUP → LUNGE → COOLDOWN → READY

Parameter | Value
-- | --
Trigger range | 2 world units
Hit range | 1.2 world units
Windup | 0.5 seconds
Lunge duration | 0.35 seconds
Cooldown | 2 seconds
Lunge movement speed setting | 6
Default damage | 20

The destination is locked when windup begins and is constrained to the tethered area. During the lunge, damage can be applied once if the player is within hit range.

The attack is cancelled if the middle head or target dies.

### Right Head: Homing Projectile

Parameter | Value
-- | --
Cooldown | 2.5 seconds
Attack range | 7 world units
Projectile speed | 5 world units per second
Maximum travel distance | 7 world units
Projectile lifetime | 1.8 seconds
Default projectile damage | 10

Projectile creation is deferred through EntityService.schedule(). Only one shot may be pending at a time. Before creation, the component rechecks whether the head and target are alive and whether the component has been disposed.

The implementation reuses FloatingDemonProjectileFactory.createHomingProjectile().

Projectiles retain the existing hitbox contact-damage behaviour. They are not implemented as projectiles that immediately disappear on their first successful hit.

## Phase Behaviour

### Phase 1: Sequential Attacks

The coordinator prioritises heads in this order:

Left → Middle → Right → Left

Heads that are dead, cooling down or outside their attack range are skipped. Consequently, the visible attack order can vary, and the opening attack is not guaranteed to come from the left head.

An attack occupies its turn until:

* The mist expires or is cancelled.
* The bite finishes its lunge or is cancelled.
* The projectile creation task finishes or is cancelled.

An already-fired projectile can remain in flight during the next attack. Normal pursuit movement is not blocked solely because another head owns the attack turn.

### Phase 2: Concurrent Attacks

The threshold uses all three heads:

Combined current health / Combined maximum health ≤ 0.5

Dead heads still contribute their maximum health to the denominator. With the default values, Phase 2 begins at 250 combined HP or below, provided some health remains.

The transition occurs only once. Healing does not return Cerberus to Phase 1.

During Phase 2:

* Different heads may attack concurrently.
* Individual cooldowns and range checks still apply.
* An attack already in progress is not restarted by the coordinator.
* Living heads display a pulsing red aura.

## Animation and Visuals

The factory uses cerberus.atlas and cerberus.png.

* idle is the default looping animation.
* lunge is used for the middle head’s bite animation.
* Side heads currently loop the default animation.
* The mist is rendered as a purple area.
* The enrage aura follows each head and disappears when that head dies.

The aura and mist generate their textures procedurally. They do not require additional image assets or changes to the shared AnimationRenderComponent.

## Usage and Main Methods

### Factory

CerberusFactory.createCerberus(
    target,
    anchorPoint,
    sideHeadSpawner,
    "images/cerberus.atlas");

This returns the middle-head/body entity and passes the side heads to sideHeadSpawner.

The callback must spawn and track the side heads. The caller must also spawn and track the returned main entity. Normal room integration handles this through EnemyManagerComponent.

The overload without a target creates the three-head structure without attaching the target-dependent movement and attack components.

### Attack Coordinator

CerberusAttackCoordinator is a plain Java class shared by all three skills.

Method | Purpose
-- | --
register(Entity, BooleanSupplier) | Registers a head’s attack-readiness check.
tryStart(Entity) | Requests permission to begin an attack.
finish(Entity) | Releases an attack when it completes or is cancelled.

Each skill connects to the coordinator through setAttackCoordinator(...), after it has been attached to its entity.

### State Queries

Method | Purpose
-- | --
CerberusPhaseComponent.getCurrentPhase() | Returns the current phase.
CerberusMistComponent.isMistActive() | Reports whether mist is active.
CerberusMistComponent.getMistCentre() | Returns a copy of the mist centre.
CerberusEnrageVisualComponent.isAuraActive() | Reports whether the head’s aura is active.

### Events

Event | Source | Purpose
-- | -- | --
updateHealth / updateMaxHealth | Each head’s combat stats | Re-evaluates the combined-health phase threshold.
entityDied | Each head | Cancels abilities and handles head lifecycle.
enragePhaseStarted | Phase component, on living heads | Announces entry into Phase 2.
biteWindup | Middle head | Announces bite windup.
attackStart | Middle head | Starts the bite attack animation.
default | Middle head | Returns to the default animation after lunge.
cerberusMistEntered / cerberusMistExited | Player event handler | Reports mist occupancy, with the left head as the source argument.
cerberusProjectileSpawned | Main body | Requests projectile spawning through the room manager.
projectileRangeReached | Projectile | Signals that its travel-distance limit has been reached.

### Room Integration

EnemyManagerComponent tracks all three heads as enemies. Each head is removed from enemy tracking when it dies.

Projectiles are spawned through a separate event callback and are not added to the active-enemy count. They therefore do not need to be defeated to clear the room.

The room clears only when all tracked enemies have died, including any surviving Cerberus heads.

## Testing

### Automated Tests

Test class | Main coverage
-- | --
CerberusPhaseComponentTest | Combined-health threshold and one-way phase transition.
CerberusAttackCoordinatorTest | Turn order, readiness, death and concurrent attacks.
CerberusAttackCoordinationTest | Interaction between the three real skills and phase changes.
CerberusBiteComponentTest | Windup, damage, cooldown, cancellation and turn release.
CerberusMistComponentTest | Duration, occupancy, cleanup and attack coordination.
CerberusProjectileComponentTest | Deferred firing, cooldown, cancellation and coordination.
HomingProjectileMovementComponentTest | Homing movement and travel limits.
CerberusEnrageVisualComponentTest | Aura activation, independent death and disposal.
CerberusAnimationControllerTest | Default and attack animation selection.
ChainRestrictionComponentTest | Tether boundary behaviour.
HeadAttachmentComponentTest | Relative head positioning.
CerberusMistSlowEffectTest | Verifies that mist slows only movement speed.
PlayerCerberusMistDebuffComponentTest | Verifies slow, doubled incoming damage, immediate cleanup, no stacking and independent mist sources.
CerberusTest | Factory and entity component setup.

From the source directory on Windows PowerShell:

.\gradlew.bat :core:test --tests "com.csse3200.game.components.miniboss.cerberus.*" --tests "com.csse3200.game.entities.enemy.CerberusTest" --tests "com.csse3200.game.components.ChainRestrictionComponentTest" --tests "com.csse3200.game.components.HeadAttachmentComponentTest"

Run the complete core test suite with:

.\gradlew.bat :core:test

The aura tests verify lifecycle behaviour. They do not verify rendered pixels, GPU texture cleanup or batch-colour restoration.

## Manual Verification

Launch Desktop and enter a room configured to spawn Cerberus.

1. Confirm that three heads appear close together and use the default idle animation.
2. Move away and verify that the body remains within its anchor radius.
3. During Phase 1, verify that active mist prevents new bite and projectile attacks.
4. Verify that other attacks resume after the mist expires.
5. Reduce combined health to 50% or below and verify that living heads display red auras.
6. Confirm that attacks can overlap in Phase 2 while still respecting cooldowns and range.
7. Kill individual heads and verify that their abilities stop while surviving heads continue.
8. Confirm that the room does not clear while tracked enemies remain alive.

## UML Overview

### overview

<img width="3073" alt="mermaid-diagram-2026-09-15-150433" src="https://github.com/user-attachments/assets/d5e4fc27-a556-49ee-9af0-298c6bbfbd43" />

### Attack And Phases

<img width="4352" alt="mermaid-diagram-2026-09-15-153008" src="https://github.com/user-attachments/assets/50028261-4b79-47f7-b82e-c861516cf9fc" />

### ECS, Death And Movement

<img width="4906" alt="mermaid-diagram-2026-09-15-161202" src="https://github.com/user-attachments/assets/574084f2-ae97-4f01-8dfa-94c764d63a89" />

## Design Decisions and Changes

The original approach treated the middle head as the Cerberus body and allowed its normal death handling to dispose the entity immediately. This conflicted with independent side-head survival because both side heads use the body as their attachment parent. The design was changed so the body remains until all three heads have died.

The phase threshold was also changed from the middle head’s health to combined health across all three heads. This better represents a three-head mini boss and prevents Phase 2 from starting solely because the middle head has taken damage.

For the enrage visual, the team avoided changing the shared `AnimationRenderComponent`. A Cerberus-specific render component was used instead, preventing the miniboss feature from changing rendering behaviour for unrelated entities.


