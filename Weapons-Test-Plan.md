# Weapons Test Plan

## Overview

This test plan covers the Weapons feature team's work across the sprint:

- The shared weapon pipeline — stats, cooldown, damage scaling, and hitbox spawning ([Weapons](Weapons)).
- The three weapons: [Knife](Knife), [Sword](Sword), and [Bow](Bow).
- Weapon sprite rendering ([Weapon Rendering](Weapon-Rendering)).
- The fix for the game crashing when a weapon hitbox killed an enemy ([#56](https://github.com/UQcsse3200/2026-studio-4/pull/56)).

Testing is divided into **automated unit tests** (what the code must do) and **manual gameplay tests** (what the player must see and feel). Every behaviour listed in the automated plan is enforced by a test in the repository — the test class is named above each table.

## Test Environment

- **Unit testing:** JUnit 5 and Mockito, run headlessly with the engine's `GameExtension`
- **Game testing:** Desktop application
- **Attack key:** `J` — **Movement:** `WASD`
- **Debug terminal (`F1`) commands:** `weapon knife`, `weapon sword`, `weapon bow` to switch weapons; `debug on` to show hitbox outlines

Run all automated tests with:

```bash
cd source
./gradlew :core:test
```

Last verified run: 3 Sept 2026 on `task/13-weapon-rendering-v2` — **373 tests, 0 failures**.

# Automated Unit Test Plan

## Shared Pipeline

Every weapon shares the same stats, cooldown gate, and hitbox factory, so these tests protect all three weapons at once.

### `WeaponStatsComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldScaleBaseAttackByMultiplier` / `shouldRoundResolvedDamageToNearest` | Resolve damage from the wielder's base attack. | Damage is `round(baseAttack × multiplier)`, so Strength Charm buffs scale weapon hits. |
| `shouldResolveZeroDamageForZeroMultiplier` | Resolve damage with a 0 multiplier. | Damage resolves to 0. |
| `shouldShortenCooldownForFasterAttackSpeed` / `shouldLengthenCooldownForSlowerAttackSpeed` | Resolve cooldown against the wielder's attack speed. | Effective cooldown is `cooldown / attackSpeed` in both directions. |
| `shouldIgnoreNonPositiveAttackSpeedWhenResolvingCooldown` | Resolve cooldown with attack speed ≤ 0. | Falls back to the base cooldown instead of dividing by zero. |
| `shouldGateAttackByResolvedCooldownDuration` / `shouldAllowAttackAfterCooldownElapses` / `shouldRemainGatedOnPartialTick` | Trigger the cooldown and tick time forward. | Attacks are blocked until the full cooldown has elapsed, then allowed again. |
| `shouldAlwaysAllowAttackWhenCooldownIsZero` | Use a zero-cooldown weapon. | Attacks are never blocked. |
| `shouldClampRemainingWhenUpdateOvershoots` / `shouldTreatNegativeDeltaAsZero` | Feed oversized or negative frame times. | The countdown clamps at zero and never runs backwards. |
| `shouldRejectNegativeConstructorValues` / `shouldRejectNegativeSetters` | Construct stats with invalid values. | `IllegalArgumentException` is thrown. |

### `WeaponComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldCallCreateAttackWhenReady` / `shouldNotCreateAttackWhileCoolingDown` / `shouldCreateAttackAgainAfterCooldown` | Attack repeatedly through a cooldown cycle. | `createAttack` fires only when the shared cooldown allows it. |
| `shouldFailCreateWithoutStats` | Attach a weapon to an entity with no `WeaponStatsComponent`. | Creation fails fast rather than crashing mid-game. |
| `shouldRejectNullOriginOrDirection` | Attack with null arguments. | `IllegalArgumentException` is thrown. |
| `shouldScaleHitboxDamageByWielderBaseAttack` / `shouldFollowBaseAttackBuffs` | Buff the wielder's base attack, then attack. | The spawned hitbox carries the newly scaled damage. |
| `shouldScaleCooldownByWielderAttackSpeed` / `shouldUseBaseCooldownWithoutCombatStats` | Attack with and without combat stats. | Cooldown scales with attack speed, and falls back cleanly when the wielder has no stats. |

### `HitboxFactoryTest` and `HitboxSpecTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldSpawnSensorOnWeaponLayer` | Build a hitbox from a spec. | The entity is a kinematic sensor on `PhysicsLayer.WEAPON`. |
| `shouldDamageTargetOnCollision` | Collide the sensor with an NPC-layer target. | The target takes the spec's damage through the existing combat components. |
| `shouldFollowWhenOwnerProvided` / `shouldNotFollowWhenOwnerOmitted` | Build with and without an owner. | Melee hitboxes get a `FollowComponent`; world-space hitboxes (arrows) do not. |
| `shouldReject…` (null spec, missing position/size, non-positive size, negative lifetime/damage/knockback) | Build from invalid specs. | Each throws `IllegalArgumentException`. |
| `shouldDefaultLayerAndOffset` / `shouldCopyVectorsOnSetAndGet` | Inspect spec defaults and vector handling. | Sensible defaults; vectors are defensively copied so callers cannot mutate the spec. |

### `FollowComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldTrackOwnerPlusOffset` / `shouldHoldOffsetWhenOwnerDoesNotMove` | Move the owner around. | The hitbox stays at `owner position + offset` every frame. |
| `shouldAllowOffsetMutationForSweeps` | Change the offset mid-lifetime. | The hitbox moves to the new offset — this is what drives the sword's arc. |
| `shouldCopyOffsetSoCallerMutationDoesNotMoveFollower` / `shouldExposeOwnerAndOffsetCopies` | Mutate vectors after passing them in. | The follower is unaffected; state is defensively copied. |
| `shouldRejectNullOwner` / `shouldRejectNullOffset` / `shouldRejectNullSetLocalOffset` | Construct or update with nulls. | `IllegalArgumentException` is thrown. |

### `LifetimeComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldNotDisposeBeforeLifetimeElapses` / `shouldDisposeOnceWhenLifetimeElapses` | Tick a hitbox through its lifetime. | It survives until expiry, then is disposed exactly once. |
| `shouldDisposeImmediatelyWhenLifetimeIsZero` | Use a zero lifetime. | Disposed on the first update. |
| `shouldNotDisposePhysicsAgainWhenOwningRoomIsDisposed` | Expire a projectile, then dispose its room. | The physics body is disposed only once — no double-free crash. |
| `shouldRejectNegativeLifetime` / `shouldTreatNegativeDeltaAsZero` | Feed invalid values. | Rejected or clamped safely. |

## Knife

### `KnifeWeaponComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldSpawnFollowingHitboxWithoutASweep` | Attack with the knife. | One short-lived hitbox spawns, follows the wielder, and has no sweep behaviour. |
| `shouldSizeAndPlaceHitboxForAHorizontalAttack` / `shouldTransposeHitboxForAVerticalAttack` | Attack left/right, then up/down. | The blade-shaped hitbox is transposed to match the attack axis and placed just outside the wielder. |
| `shouldSnapOffsetToACardinalDirection` | Attack on a diagonal facing. | The stab snaps to the nearest cardinal direction (matches WASD facing). |
| `shouldAttachSpriteFacingTheAttackDirection` | Attack in each direction. | The knife sprite is attached and rotated to point along the stab. |
| `shouldScaleDamageByWielderBaseAttack` | Buff the wielder, then stab. | Hitbox damage reflects the buffed base attack. |
| `shouldExpireBeforeTheWielderCanAttackAgain` | Compare stab lifetime against the cooldown. | The old stab is always gone before a new one can spawn, so an enemy can never take double hits from stacked hitboxes. |

## Sword

### `SwordWeaponComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldSpawnASweepingHitboxThatFollowsTheWielder` | Attack with the sword. | The hitbox has both a `FollowComponent` and a `SweepComponent`, so it arcs while tracking the wielder. |
| `shouldSizeAndTransposeHitboxWithTheAttackAxis` | Attack horizontally and vertically. | The blade hitbox is transposed to match the attack axis. |
| `shouldStartTheArcHalfATurnBeforeTheAimDirection` | Inspect the spawn offset. | The swing starts half the arc before the aim direction, so the aim sits in the middle of the sweep. |
| `shouldAimTheSpriteAlongTheStartOfTheArc` / `shouldTurnTheBladeAsTheSweepProgresses` | Step the sweep forward. | The sword sprite starts aligned with the arc's start and rotates through the swing. |
| `shouldScaleDamageByWielderBaseAttack` | Buff the wielder, then swing. | Hitbox damage reflects the buffed base attack. |

### `SweepComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `updateSetsOffsetAtStartAngleOnFirstFrame` / `updateInterpolatesAngleAtHalfDuration` / `updateClampsAtEndAngleOncePastDuration` | Step a sweep from start to past its end. | The offset moves along the arc from start angle to end angle and clamps there. |
| `updateAccumulatesElapsedTimeAcrossCalls` | Step in many small frames. | Progress accumulates correctly regardless of frame size. |
| `updateIsNoOpWithoutFollowComponent` | Attach a sweep to a non-following entity. | Nothing happens rather than crashing. |
| `constructorRejects…` (zero/negative duration, negative radius) / `negativeDeltaTimeTreatedAsZero` | Feed invalid values. | Rejected or clamped safely. |

## Bow

### `BowWeaponComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldSpawnTravellingHitboxOnAttack` | Fire the bow. | A world-space hitbox (no owner) spawns carrying `round(baseAttack × multiplier)` damage and a `ProjectileComponent`. |
| `shouldNotFireThroughAdjacentWall` | Fire while standing against a wall. | No arrow spawns — the bow refuses to fire through an obstacle the player is touching. |

### `ProjectileComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldTravelInGivenDirection` | Step the arrow over several frames. | It moves in a straight line at its configured speed. |
| `shouldDespawnOnEnemyHit` | Fly the arrow into an enemy. | It damages the first enemy it touches, then despawns — it does not pierce. |
| `shouldDespawnWhenWallBlocksNextStep` / `arrowStopsAtWallAcrossRangesAndFrameRates` / `arrowStopsAtWallAfterFrameHitch` | Fly the arrow at walls across many distances, frame rates, and a simulated frame hitch. | The arrow always stops at the wall — it never tunnels through, even on a slow frame. |
| `arrowKeepsFlyingWhenNothingBlocksIt` | Fly through open space. | The arrow keeps going until its lifetime expires (~1.5 s, which caps its range). |
| `constructorRejects…` (null/zero direction, non-positive speed) | Construct with invalid values. | `IllegalArgumentException` is thrown. |

## Rendering

### `RotatingTextureRenderComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldDrawCentredOnEntityCentreUsingEntityScale` | Draw with no visual overrides. | The sprite is centred on the entity's centre so it pivots about its middle, not a corner. |
| `shouldPreferVisualScaleOverEntityScale` / `shouldFallBackToEntityScaleWhenVisualScaleCleared` | Set and clear a visual scale. | The sprite can be sized independently of the hitbox, and reverts cleanly. |
| `shouldAddRotationOffsetToRotation` / `shouldReportRotationWithoutOffset` | Rotate with a fixed art-correction offset. | The offset is applied at draw time only; logical rotation stays clean. |
| `shouldShiftSpriteAlongFacingWithoutMovingTheEntity` / `shouldRotateOffsetByFacingOnlyNotBySpriteOffset` | Apply a facing-relative visual offset. | The sprite shifts (e.g. handle pulled to the wielder) without moving the hitbox. |
| `shouldCopyVisualScaleOnSetAndGet` | Mutate vectors after passing them in. | State is defensively copied. |

## Regression: Crash When a Weapon Kills an Enemy

Box2D forbids creating or destroying physics bodies during a collision callback. These tests step a **real Box2D world** and confirm the fix from [#56](https://github.com/UQcsse3200/2026-studio-4/pull/56) holds: they reproduce the original crash when the fix is reverted.

### `CollisionDisposalTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldNotDisposeEnemyDuringPhysicsStepThatKillsIt` | A weapon sensor deals lethal damage mid-step. | The enemy is not disposed during the physics step (which would crash in `DestroyFixture`). |
| `shouldDisposeEnemyAfterPhysicsStepThatKillsIt` | Update the entity service after the step. | The enemy is disposed on the next update. |
| `shouldKeepSteppingAfterDisposingEnemyKilledByCollision` | Keep stepping the world afterwards. | No crash. |

### `CollisionSpawnTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldNotSpawnChildrenDuringPhysicsStepThatSplitsEnemy` | A weapon hit makes a split enemy split mid-step. | Children are not spawned during the physics step (which would crash in `CreateBody`). |
| `shouldSpawnChildrenAfterPhysicsStepThatSplitsEnemy` | Update the entity service after the step. | Both children appear on the next update. |
| `shouldKeepSteppingAfterSplittingEnemy` | Keep stepping the world afterwards. | No crash. |

# Manual Gameplay Test Plan

Setup for every test below: run the game, open the debug terminal (`F1`), enter `weapon knife` / `weapon sword` / `weapon bow` to equip, enter `debug on` to see hitbox outlines, then close the terminal (`F1`).

## Knife

| Test | Steps | Expected Result |
|---|---|---|
| Directional stab | Face each direction with `WASD` and press `J`. | A small hitbox and knife sprite appear just in front of the player, pointing the way they face. |
| Follows the wielder | Attack while walking. | The hitbox and sprite move with the player for the stab's duration. |
| Damage | Stab an enemy. | The enemy takes damage and dies at zero health. |
| No stacked hits | Hold or spam `J` next to an enemy. | Only one stab exists at a time; the enemy is never double-hit by overlapping hitboxes. |

## Sword

| Test | Steps | Expected Result |
|---|---|---|
| Sweeping arc | Attack and watch the debug outline. | The hitbox sweeps a 90° arc around the player, centred on the facing direction. |
| Blade turns with the swing | Attack and watch the sprite. | The sword sprite rotates through the arc, handle staying near the player. |
| Follows the wielder | Attack while walking. | The whole arc moves with the player. |
| Damage | Sweep through an enemy. | The enemy takes damage anywhere along the arc. |

## Bow

| Test | Steps | Expected Result |
|---|---|---|
| Arrow flight | Face each direction and press `J`. | An arrow spawns at the player's edge and flies straight, sprite pointing along its flight. |
| Non-piercing | Fire into a group of enemies. | The arrow damages the first enemy it touches, then disappears. |
| Blocked by obstacles | Fire at walls, rocks, and barrels. | The arrow stops instead of passing through. |
| No firing through walls | Stand against a wall and fire into it. | No arrow spawns beyond the wall. |
| Range cap | Fire into open space. | The arrow expires after roughly 1.5 seconds of flight. |

## Rendering

| Test | Steps | Expected Result |
|---|---|---|
| Sprite vs hitbox | Attack with `debug on`. | The sprite and the hitbox outline are independent: the outline is sized for collision, the sprite keeps its own square aspect ratio. |
| Crisp pixel art | Attack in every direction and mid-sweep. | Sprites stay sharp at every angle (rotation happens at draw time, not by resampling the image). |
| One sprite at a time | Spam attacks. | Old sprites disappear with their hitboxes; sprites never pile up. |

## Stability

| Test | Steps | Expected Result |
|---|---|---|
| Kill on contact | Kill many enemies with each weapon, with and without `debug on`. | No Box2D crash when the killing blow lands. |
| Split enemies | Hit a splitting enemy with a weapon. | It splits into two children without crashing, and the children die normally. |

# Areas Not Covered by Automated Tests

- Rendering tests verify the arguments passed to the sprite batch, not actual pixels. Visual correctness (anchoring, crispness, whether the sword swing "reads" as a swing) is tested manually.
- Game feel and tuning values (lifetimes, arc width, arrow speed, sprite pull-in distances) are judged manually, not asserted.
- The debug terminal `weapon` command is exercised manually during every session but has no dedicated unit test.

# AI Declaration

This page was written with LLM assistance (Cursor on Fable 5), generated from the weapons test suite and the team's pull requests, and reviewed before publishing.
