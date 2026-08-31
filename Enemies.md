# Types of enemies
| Enemy Name| Default Sprite | Attack damage & style| Main Classes Used |
|---|---|---|---|
| Bomb enemy | <img width="111" height="130" alt="image" src="https://github.com/user-attachments/assets/68318cd8-2ae9-4543-81c0-7d5b46806614" /> | Attacks with enemy hitbox, 90% player heath & dies immediately (bomb effect) | `ExplodeComponent`, `TouchAttackComponent`, `BombEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask ` |
| Chase enemy| <img width="77" height="72" alt="image" src="https://github.com/user-attachments/assets/e97c7870-12c3-4d20-8500-b70b15c1248b" /> | Attacks with enemy hitbox, 6 and then first hit dies and spawns two mini chase enemies (with half chase enemy life and attack damage | `SplitComponent`, `TouchAttackComponent`, `ChaseEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask` |
| Flying enemy | <img width="111" height="172" alt="image" src="https://github.com/user-attachments/assets/a96c9144-8ca6-4d26-a5f7-d86eaa335246" /> | 7 and has ranged projectile weapons | `FloatingDemonProjectileFactory`, `FloatingDemonConfig`, `RangedAttackTask`, `PatrolTask` |

# Enemy Disposal
All enemies can be killed, for this they have all the `.addComponent(new EnemyDeathComponent(true))`, they take a boolean, true if the enemey has a death animation, usually from the `createBaseNPC` function, then when Enemies health is depleted to 0, from the attack in weapons team the `CombatStatsComponent`, calls `setHeath`, if 0 then `entity.getEvents().trigger("entityDied")`. This is listened to by the `EnemyDeathComponent`,  `entity.getEvents().addListener("entityDied", this::disposal)` which calls the enemies death animation, `entity.getEvents().trigger("dieAnimation")`, and that is handled by the `EnemyAnimationController` or `FloatingDemonAnimationController` which calls `entity.dispose` once the animation is finished.

# Extending Enemy
To add item drops, this could be done in `EnemyDeathComponent` which can trigger an event `entity.getEvents().addListener("itemSpawn")` where the item spawner can listen.

# TO DO
The chase enemy needs to trigger an event when first hit to die and call a spawn, to communicate with the room.
Enemy death needs to be tested with weapons, to know that all enemies can die