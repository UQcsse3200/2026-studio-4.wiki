# Types of Enemies

| Enemy Name | Default Sprite | Attack Damage | Attack Style | Health | Main Classes Used |
|---|---|---|---|---|---|
| Bomb Enemy | <img width="111" height="130" alt="Bomb Enemy" src="https://github.com/user-attachments/assets/68318cd8-2ae9-4543-81c0-7d5b46806614" /> | 11 | Deals contact damage through `TouchAttackComponent`. When it collides with its target player, `ExplodeComponent` triggers `entityDied`, followed by its death animation and deferred disposal. | 10 | `ExplodeComponent`, `TouchAttackComponent`, `BombEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask` |
| Chase Enemy | <img width="77" height="72" alt="Chase Enemy" src="https://github.com/user-attachments/assets/e97c7870-12c3-4d20-8500-b70b15c1248b" /> | 6 on original, 3 on split child | Rapidly chases the player and performs a telegraphed lunge attack with a cooldown. On its first hit reaction, the original enemy is replaced by two weaker children. Split children cannot split recursively. | 10 on original, 5 on split child | `SplitComponent`, `LungeAttackTask`, `TouchAttackComponent`, `ChaseEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask` |
| Floating Demon | <img width="111" height="172" alt="Floating Demon" src="https://github.com/user-attachments/assets/a96c9144-8ca6-4d26-a5f7-d86eaa335246" /> | 7 per projectile | Patrols along a triangular route and fires three ranged projectiles in a spread pattern. | 77 | `FloatingDemonProjectileFactory`, `FloatingDemonConfig`, `RangedAttackTask`, `PatrolTask`, `NPCFactory` |

# Enemy Disposal
All enemies can be killed, for this they have all the `.addComponent(new EnemyDeathComponent(true))`, they take a boolean, true if the enemey has a death animation, usually from the `createBaseNPC` function, then when Enemies health is depleted to 0, from the attack in weapons team the `CombatStatsComponent`, calls `setHeath`, if 0 then `entity.getEvents().trigger("entityDied")`. This is listened to by the `EnemyDeathComponent`,  `entity.getEvents().addListener("entityDied", this::disposal)` which calls the enemies death animation, `entity.getEvents().trigger("dieAnimation")`, and that is handled by the `EnemyAnimationController` or `FloatingDemonAnimationController` which calls `ServiceLocator.getEntityService().scheduleDisposal(entity)` once the animation is finished.

# Extending Enemy
To add item drops, this could be done in `EnemyDeathComponent` which can trigger an event `entity.getEvents().addListener("itemSpawn")` where the item spawner can listen.

# How to Test
Have debug mode on, walk through the game being attacked by the enemies and kill the enemies. Enemies should deal attacks and be able to be killed.


# Current Status
1. Implemented
* Bomb Enemy, Chase Enemy, and Floating Demon creation through NPCFactory.
* Room-configured enemy spawning and tracking through EnemyManagerComponent.
* Enemy health, hit reactions, death events, death animations, and deferred disposal.
* Chase Enemy lunge behaviour and split-on-hit behaviour.
* Split children are registered and tracked by the room.
* Only the original Chase Enemy receives a SplitComponent; its children cannot split recursively.
* Floating Demon triangle patrol, ranged attacks, projectile movement, and projectile damage.

2. Automated Verification

The enemy implementation is covered by unit and integration tests, including:
* EnemyDeathComponentTest
* EnemyAnimationDisposalTest
* EnemyManagerComponentTest
* SplitComponentTest
* LungeAttackTaskTest
* PatrolTaskTest
* RangedAttackTaskTest
* BombEnemyTest
* ChaseEnemyTest
* FloatingDemonTest
* FloatingDemonProjectileFactoryTest
* CollisionSpawnTest
* CollisionDisposalTest
* A regression test in SplitComponentTest confirms that Chase Enemy children do not receive another SplitComponent, preventing recursive enemy spawning.