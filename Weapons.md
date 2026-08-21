# Weapons

Shared foundation for player weapons ([issue #9](https://github.com/UQcsse3200/2026-studio-4/issues/9)). Knife, sword, and bow are **later tickets** on their own `task/` branches after this merges.

JavaDoc for these types publishes to this studio's GitHub Pages on merge to `main`: [https://uqcsse3200.github.io/2026-studio-4/](https://uqcsse3200.github.io/2026-studio-4/). The [engine JavaDoc](https://uqcsse3200.github.io/game-engine/) is the upstream template and will not include studio-4 weapon classes.

## How this fits the game

Later, the player will have a `WeaponStatsComponent` plus a `WeaponComponent` subclass. The `"attack"` event (Space today only plays a sound) will call `weapon.attack(origin, direction)`. That spawns a short-lived sensor on `PhysicsLayer.WEAPON` that damages `PhysicsLayer.NPC` through the existing `TouchAttackComponent` / `CombatStatsComponent` pipeline.

This ticket does **not** wire `PlayerActions` or change NPC/player movement.

## Cooldown (`WeaponStatsComponent`)

`update(dt)` counts down remaining cooldown. `dt` is seconds since the last frame. `canAttack()` is true when remaining is 0. `triggerCooldown()` is called by `WeaponComponent.attack()` after `createAttack` runs.

## Template method (`WeaponComponent`)

`attack(origin, direction)` is **final**. Subclasses only implement `createAttack`. Missing stats on the same entity throws `IllegalStateException`.

## Follow-owner (melee)

A kinematic sensor spawned at a world point stays on the ground if the player walks. The player already has `HitboxComponent` and `ColliderComponent`, so the attack sensor is a **separate entity**.

If `HitboxSpec.owner(wielder)` is set, `HitboxFactory` attaches `FollowComponent`: each frame `position = owner.position + localOffset`. Sword tickets can call `FollowComponent.setLocalOffset` over the swing. Bow splash **omits** owner so the hitbox stays in world space.

## `HitboxSpec` examples

Melee (knife/sword) — pass owner:

```java
new HitboxSpec()
    .position(origin)
    .size(new Vector2(0.4f, 0.8f))
    .lifetime(0.15f)
    .layer(PhysicsLayer.WEAPON)
    .targetLayer(PhysicsLayer.NPC)
    .damage(stats.getDamage())
    .knockback(stats.getKnockback())
    .owner(wielder)
    .localOffset(offset);
Entity hitbox = HitboxFactory.createHitbox(spec);
ServiceLocator.getEntityService().register(hitbox);
```

Bow splash — omit owner:

```java
new HitboxSpec()
    .position(aimPoint)
    .size(new Vector2(0.8f, 0.8f))
    .lifetime(0.2f)
    .layer(PhysicsLayer.WEAPON)
    .targetLayer(PhysicsLayer.NPC)
    .damage(stats.getDamage());
```

## Do not

- Put weapon sensors on `PhysicsLayer.PLAYER` (NPC touch-attacks targeting the player would treat the slash as the player).
- Skip `attack()` to invent a second cooldown.
- Register the entity inside `HitboxFactory` (callers register, same as `PlayerFactory` / `NPCFactory`).
- Change `EntityService.update()` unless playtests skip entities when a hitbox despawns mid-frame (known follow-up).

## Out of scope (#9)

Knife / sword / bow subclasses, player input wiring, textures, JSON weapon configs.

Later tickets:

- Knife: fixed local offset, **with** owner follow
- Sword: offset that sweeps an arc over lifetime, **with** owner follow (`setLocalOffset`)
- Bow: splash at aim point, **no** follow
- Player: `"attack"` → facing/aim → `weapon.attack(origin, direction)`

## Reflection

Stats are a separate component so cooldown/damage can be tuned or swapped without subclassing behaviour. Damage reuses `TouchAttackComponent` instead of a new combat path. Follow is a component on a child entity because an entity can only have one `HitboxComponent`. `EntityService` was left unchanged so this PR does not alter the core loop for other teams. Player attack is not wired so this stays a blocking foundation rather than fighting input/inventory tickets.
