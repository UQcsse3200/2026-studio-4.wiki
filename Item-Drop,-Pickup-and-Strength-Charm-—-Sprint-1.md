# Items, Inventory, Pickup and Strength Charm

> **Verified against:** `origin/items` at `bdefa72` on 1 September 2026.
>
> This page distinguishes code that exists from functionality that is actually wired into the running game.

## Overview

The Sprint 1 item system provides a Strength Charm world entity, collision-and-interaction pickup logic, Charm storage, a non-stacking Strength effect, and HUD feedback.

The component contracts and automated flow are implemented. The complete player-facing loop is **not yet reachable during normal gameplay** because the current `items` branch does not attach item-drop logic to production enemies or rooms, and keyboard input does not emit the required `interact` event.

## Current state

| Area | Status in `items@bdefa72` | Evidence |
|---|---|---|
| Item data and type | Implemented | `Charm`, `ItemType.STRENGTH_CHARM` |
| Factory-created world item | Implemented | `ItemFactory.createDrop(...)` returns a positioned, renderable, unregistered entity |
| Item physics layer | Implemented | `PhysicsLayer.ITEM = 1 << 5`; weapon sensors remain on `1 << 4` |
| Inventory storage | Implemented | `InventoryComponent` stores gold and a list of Charms |
| Collision and interaction pickup | Implemented and tested | `CharmPickupComponent` tracks nearby ITEM-layer entities and picks up one on `interact` |
| Strength Charm effect | Implemented and tested | First Strength Charm adds 10 Strength; duplicates do not stack; removing the last subtracts 10 |
| HUD | Implemented and merged | `PlayerStatsDisplay` shows Health, Strength, and Strength Charm count; [PR #46](https://github.com/UQcsse3200/2026-studio-4/pull/46) |
| Enemy-death drop component | Implemented and tested in isolation | `ItemDropOnDeathComponent` exists, but no production enemy or room attaches it |
| Enemy/Room to world-drop integration | Not wired | `EnemyManagerComponent` does not request or register an item drop; [PR #58](https://github.com/UQcsse3200/2026-studio-4/pull/58) was closed without merge |
| Player `interact` key binding | Not implemented | `KeyboardPlayerInputComponent` handles W/A/S/D, Space, J, and K only |
| Pickup prompt | Not implemented | No prompt is displayed when a Charm is in range |

## Intended runtime flow

```mermaid
flowchart LR
    A[Enemy entityDied] -. not wired in production .-> B[Drop request]
    B --> C[ItemFactory.createDrop]
    C --> D[Room or owner registers item]
    D --> E[ITEM-layer world entity]
    E --> F[Player collisionStart]
    F --> G[CharmPickupComponent tracks item]
    H[Keyboard input] -. no interact binding yet .-> I[interact event]
    I --> G
    G --> J[InventoryComponent.addCharm]
    J --> K[charmAdded event]
    K --> L[CharmEffectComponent: Strength +10]
    K --> M[PlayerStatsDisplay: count refresh]
    L --> N[updateStrength event]
    N --> M
```

The solid path from a registered item through Inventory, effect application, and HUD updates is implemented. The two dotted entry points are the current scene-level gaps.

## Component responsibilities

| Class | Responsibility |
|---|---|
| `Charm` | Immutable Charm data containing its name |
| `ItemType` | Enumerates factory-supported item types; currently only `STRENGTH_CHARM` |
| `ItemComponent` | Associates a world entity with its `Charm` data |
| `ItemFactory` | Builds independent, renderable Strength Charm entities at requested positions |
| `ItemDropOnDeathComponent` | Listens to its owner's `entityDied`, creates one drop, and registers it immediately |
| `CharmPickupComponent` | Tracks nearby ITEM-layer entities and transfers one Charm on `interact` |
| `InventoryComponent` | Stores Charms and emits `charmAdded` / `charmRemoved` |
| `CharmEffectComponent` | Applies and removes the non-stacking Strength bonus |
| `CombatStatsComponent` | Stores Strength and emits `updateStrength` when it changes |
| `PlayerStatsDisplay` | Displays Health, Strength, and Strength Charm count |

`PlayerFactory` currently attaches `InventoryComponent`, `CharmPickupComponent`, `CharmEffectComponent`, `CombatStatsComponent`, and `PlayerStatsDisplay` to the player.

## Item Factory contract

Use the parameterised factory method when a world position is known:

```java
Entity item = ItemFactory.createDrop(ItemType.STRENGTH_CHARM, deathPosition);
ServiceLocator.getEntityService().register(item);
```

`createDrop(...)`:

- rejects a null `ItemType` or position;
- creates a new, independent Charm and Entity on every call;
- assigns the requested world position;
- adds `TextureRenderComponent`, `PhysicsComponent`, ITEM-layer `HitboxComponent`, and `ItemComponent`;
- returns the Entity **without registering it**.

The caller owns registration and later lifecycle management. `createStrengthCharm()` is the lower-level helper and returns an unpositioned, unregistered entity.

## Pickup, Inventory and effect lifecycle

1. `CharmPickupComponent` records ITEM-layer entities during `collisionStart` and removes them during `collisionEnd`.
2. Collision alone does not collect an item.
3. When `interact` fires, the first tracked item is read through `ItemComponent`.
4. Its Charm is added to `InventoryComponent`, and the world entity is disposed.
5. `InventoryComponent` emits `charmAdded`.
6. `CharmEffectComponent` adds 10 Strength when the first Strength Charm is added.
7. `PlayerStatsDisplay` refreshes both the Strength value and Charm count through events.
8. Removing Charms emits `charmRemoved`; the bonus remains while at least one Strength Charm is held and is removed with the last one.

### Event contract

| Event | Producer | Consumers |
|---|---|---|
| `entityDied` | `CombatStatsComponent` | `EnemyDeathComponent`; optionally `ItemDropOnDeathComponent` if attached |
| `collisionStart` / `collisionEnd` | Physics contact handling | `CharmPickupComponent` |
| `interact` | No keyboard producer in the current branch | `CharmPickupComponent` |
| `charmAdded` | `InventoryComponent.addCharm` | `CharmEffectComponent`, `PlayerStatsDisplay` |
| `charmRemoved` | Successful `InventoryComponent.removeCharm` | `CharmEffectComponent`, `PlayerStatsDisplay` |
| `updateStrength` | `CombatStatsComponent.setStrength` | `PlayerStatsDisplay` |

## Player values and HUD behaviour

The current production player configuration contains Health 100 and `baseAttack` 10. Strength is a separate field in `CombatStatsComponent` and is **not initialised from `baseAttack`**, so the normal initial HUD is:

```text
Health: 100
Strength: 0
Strength Charms: 0
```

After one Strength Charm is added:

```text
Health: 100
Strength: 10
Strength Charms: 1
```

The integration test deliberately starts from Strength 10, so that test verifies 10 → 20 → 10. This is a test setup, not the current production player's initial value.

## Testing

Run from the `source` directory with JDK 21:

```bash
./gradlew core:test \
  --tests "com.csse3200.game.entities.factories.ItemFactoryTest" \
  --tests "com.csse3200.game.components.items.ItemComponentTest" \
  --tests "com.csse3200.game.components.items.CharmPickupComponentTest" \
  --tests "com.csse3200.game.components.items.ItemDropOnDeathComponentTest" \
  --tests "com.csse3200.game.components.player.InventoryComponentTest" \
  --tests "com.csse3200.game.components.player.CharmEffectComponentTest" \
  --tests "com.csse3200.game.items.ItemFlowIntegrationTest" \
  --tests "com.csse3200.game.physics.PhysicsLayerTest"
```

These focused tests passed against the verified commit on 1 September 2026. They cover:

- independent, positioned and renderable Factory output;
- invalid request rejection and component/layer contracts;
- ITEM-layer collision filtering and interaction-gated pickup;
- Inventory add, lookup, count and removal;
- non-stacking Strength application and restoration;
- isolated death-event drop creation and duplicate-event protection;
- the Factory → pickup → Inventory → Strength → removal integration path.

Automated tests trigger `interact` directly. They do not prove that a player can perform the complete flow with normal keyboard input in the running game.

## Known limitations and next integration steps

1. Sync the physics-safe deferred entity creation/disposal work from [PR #56](https://github.com/UQcsse3200/2026-studio-4/pull/56) into `items`. PR #56 is merged to `main`, but it is not present in `items@bdefa72`.
2. Implement room-owned, deferred enemy-drop creation. [PR #58](https://github.com/UQcsse3200/2026-studio-4/pull/58) proposed this design but was closed without merge.
3. Add an agreed player input binding that emits `interact`.
4. Add a visible pickup prompt while a valid item is in range.
5. Run and record a fresh manual end-to-end check: kill enemy → spawn Charm → approach → prompt → interact → count 1 → Strength +10 → remove last Charm → restore Strength.
6. Decide whether production Strength should intentionally start at 0 or be initialised/configured independently.

Do not attach the current `ItemDropOnDeathComponent` blindly to collision-driven enemy death. It creates and registers a physics-backed Entity directly inside its event callback; the Box2D world-lock problem documented in [issue #54](https://github.com/UQcsse3200/2026-studio-4/issues/54) is why the proposed Room integration deferred creation until a later update.

## Related work

- [Issue #15](https://github.com/UQcsse3200/2026-studio-4/issues/15) — Item/Charm Factory and drop logic: open
- [Issue #24](https://github.com/UQcsse3200/2026-studio-4/issues/24) — Item pickup: open, although its core pickup PR was merged
- [Issue #26](https://github.com/UQcsse3200/2026-studio-4/issues/26) — Testing, documentation and integration support: open
- [PR #38](https://github.com/UQcsse3200/2026-studio-4/pull/38) — core Charm pickup flow: merged into `items`
- [PR #46](https://github.com/UQcsse3200/2026-studio-4/pull/46) — Strength and Charm-count HUD: merged into `items` as `bdefa72`
- [PR #56](https://github.com/UQcsse3200/2026-studio-4/pull/56) — physics-safe entity creation/disposal: merged into `main`, not yet in this `items` snapshot
- [PR #58](https://github.com/UQcsse3200/2026-studio-4/pull/58) — room-owned Strength Charm drop integration: closed without merge

## Sprint 1 change history

- Added deterministic Strength Charm creation and world rendering.
- Added ITEM-layer physics using bit 5, distinct from WEAPON on bit 4.
- Added collision tracking and interaction-gated pickup.
- Added Inventory storage and Charm add/remove events.
- Added a non-stacking +10 Strength effect with final-removal restoration.
- Added Health, Strength, and Strength Charm count to the HUD.
- Added unit and integration coverage for the component contracts and automated item flow.
- Documented the remaining scene, input, prompt, physics-safety, and manual-verification gaps.
