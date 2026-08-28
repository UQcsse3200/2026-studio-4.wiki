# Item Drop, Pickup and Strength Charm — Sprint 1

## Overview

Team 5's Sprint 1 item work covers Strength Charm creation, world pickup, inventory transfer, the Strength effect, testing, documentation, and integration support.

The intended flow is:

1. An enemy dies.
2. The Room requests a Strength Charm at the enemy death position.
3. `ItemFactory` returns a positioned item entity and the Room registers it.
4. The player overlaps the item's `PhysicsLayer.ITEM` hitbox and triggers `interact`.
5. `CharmPickupComponent` transfers the charm to `InventoryComponent` and removes the world entity.
6. `CharmEffectComponent` increases Strength by 10 while a Strength Charm is owned.
7. Removing the final Strength Charm restores the base Strength value.

## Implemented Components

### Item Factory

`ItemFactory.createDrop(ItemType, Vector2)` creates the requested item at a supplied world position. Sprint 1 currently supports `ItemType.STRENGTH_CHARM`. The returned entity contains:

- `ItemComponent`
- `PhysicsComponent`
- `HitboxComponent` configured for `PhysicsLayer.ITEM`
- `TextureRenderComponent` using the Strength Charm world texture

The returned entity is positioned and renderable but remains unregistered. The requesting Room owns entity registration.

### Player Integration

The player currently contains:

- `InventoryComponent`
- `CharmPickupComponent`
- `CharmEffectComponent`
- `CombatStatsComponent`
- `PlayerStatsDisplay`

## Enemy/Room Integration Contract

The current integration contract is:

```java
Entity item = ItemFactory.createDrop(ItemType.STRENGTH_CHARM, deathPosition);
ServiceLocator.getEntityService().register(item);
```

`createDrop()` requires an `ItemType` and a non-null `Vector2` position. It assigns the supplied position before returning the entity. The Enemy/Room side owns the death position and final entity registration.

## Automated Testing

Environment:

- JDK 21
- Gradle 8.5

Full verification:

```bash
./gradlew clean core:test spotlessCheck
```

On Windows, use:

```powershell
.\gradlew.bat clean core:test spotlessCheck
```

Item-specific verification:

```bash
./gradlew core:test \
  --tests "com.csse3200.game.entities.factories.ItemFactoryTest" \
  --tests "com.csse3200.game.items.ItemFlowIntegrationTest"
```

Verified behaviour:

- Each drop request returns a Strength Charm.
- Separate drop requests return independent entities.
- Factory-created items contain the required item, physics, and ITEM-layer hitbox components.
- Collision and interaction transfer the charm to the inventory.
- A Strength Charm increases Strength by 10.
- Removing the final Strength Charm restores the base Strength value.

Result: the full core test suite, item-specific tests, and `spotlessCheck` passed on JDK 21.

## Manual Testing

The desktop game was launched with:

```bash
./gradlew desktop:run
```

Observed working:

- Game and map load successfully.
- Player and enemies render.
- WASD movement works.
- The HUD visibly displays Health, Strength, and Strength Charm count.

## Current UI and Integration Status

The automated contract passes and the minimum Sprint 1 stat UI has been implemented on `task/26-strength-charm-ui` for Player Team review.

Current status:

- `PlayerStatsDisplay` now shows Health, current Strength, and current Strength Charm count.
- Strength updates through the existing `updateStrength` event.
- Charm count updates through the existing `charmAdded` and `charmRemoved` events.
- The UI change is additive and isolated to `PlayerStatsDisplay`.
- The `PhysicsLayer.ITEM` / `PhysicsLayer.WEAPON` collision is resolved: weapon hitboxes retain bit 4 and `PhysicsLayer.ITEM` now uses bit 5.

Remaining gaps:

- No keyboard binding currently triggers the `interact` event used for pickup.
- Enemy death → Room item spawning is not yet wired into the running scene.
- No pickup prompt is currently displayed.
- The final visible end-to-end demonstration still depends on a spawned charm and playable `interact` input.

Visible UI evidence:

```text
Health: 50
Strength: 0
Strength Charms: 0
```

Expected after pickup once the remaining scene/input integration is complete:

```text
Health: 50
Strength: 10
Strength Charms: 1
```

## Cross-Team Dependencies

### Player Team

- Confirm or add an input mapping that triggers `interact`.
- Review the additive `PlayerStatsDisplay` change before it is merged into `items`.

### Enemy/Room Team

- Trigger `ItemFactory.createDrop(ItemType.STRENGTH_CHARM, deathPosition)` after enemy death.
- Register the returned entity.

## Evidence and Related Work

- Issue #15 — Item Factory
- Issue #24 — Item Pickup
- Issue #26 — Testing, Documentation and Integration Support
- Commit `5096605` — Item Factory integration
- Commit `8366f7c` — Pickup-ready Factory entity, integration tests, and documentation
- Commit `e8458ba` — Parameterised `createDrop(ItemType, Vector2)` API
- Commit `e8e928e` — Strength Charm world texture loading
- Commit `3d97afc` — Renderable Factory drops and ITEM/WEAPON layer resolution
- Commit `4037bc5` — Strength and Strength Charm count HUD (task branch, pending review)

## Change History

### Sprint 1

- Added deterministic Strength Charm drop creation.
- Added physics and ITEM-layer collision components to Factory drops.
- Added Factory component-contract tests.
- Added pickup, inventory, Strength buff, removal, and restoration integration testing.
- Parameterised item creation by item type and world position.
- Added the Strength Charm world texture and renderable Factory output.
- Resolved the ITEM/WEAPON physics-layer conflict by moving ITEM to bit 5.
- Added visible Strength and Strength Charm count lines to the existing player HUD.
- Verified the running desktop game and documented the remaining cross-team integration gaps.
