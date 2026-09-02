# Types of enemies
| Enemy Name| Default Sprite | Attack damage | Attack style| Health | Main Classes Used |
|---|---|---|---|---|---|
| Bomb enemy | <img width="111" height="130" alt="image" src="https://github.com/user-attachments/assets/68318cd8-2ae9-4543-81c0-7d5b46806614" /> | 7 | Attacks with enemy hitbox, & dies immediately (bomb effect) | 10 | `ExplodeComponent`, `TouchAttackComponent`, `BombEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask ` |
| Chase enemy| <img width="77" height="72" alt="image" src="https://github.com/user-attachments/assets/e97c7870-12c3-4d20-8500-b70b15c1248b" /> |6 on regular, 3 on mini | Fast chase with a telegraphed lunge/dash attack (brief wind-up, then a quick dash) and a cooldown between attacks. Splits into two weaker mini chase enemies (half health, half attack), the first time it is hit and survives. | 10 | `SplitComponent`, `LungeAttackTask`, `TouchAttackComponent`, `ChaseEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask` |
| Flying enemy | <img width="111" height="172" alt="image" src="https://github.com/user-attachments/assets/a96c9144-8ca6-4d26-a5f7-d86eaa335246" /> | 7 | attacks with ranged projectile weapons | 77 | `FloatingDemonProjectileFactory`, `FloatingDemonConfig`, `RangedAttackTask`, `PatrolTask` |

# Enemy Disposal
All enemies can be killed, for this they have all the `.addComponent(new EnemyDeathComponent(true))`, they take a boolean, true if the enemey has a death animation, usually from the `createBaseNPC` function, then when Enemies health is depleted to 0, from the attack in weapons team the `CombatStatsComponent`, calls `setHeath`, if 0 then `entity.getEvents().trigger("entityDied")`. This is listened to by the `EnemyDeathComponent`,  `entity.getEvents().addListener("entityDied", this::disposal)` which calls the enemies death animation, `entity.getEvents().trigger("dieAnimation")`, and that is handled by the `EnemyAnimationController` or `FloatingDemonAnimationController` which calls `ServiceLocator.getEntityService().scheduleDisposal(entity)` once the animation is finished.

# Extending Enemy
To add item drops, this could be done in `EnemyDeathComponent` which can trigger an event `entity.getEvents().addListener("itemSpawn")` where the item spawner can listen.

# How to Test
Have debug mode on, walk through the game being attacked by the enemies and kill the enemies. Enemies should deal attacks and be able to be killed.

# TO DO
Update: split-and-spawn logic is implemented and unit tested (SpiltComponentTest, LungeAttackTaskTest — both passing). Still outstanding: connecting this to the Room system (Chase Enemy doesn't currently spawn in the new Test Room), and full in-game verification once player weapons are reachable from wherever Chase Enemy spawns. Enemy death still needs to be tested with weapons, to know that all enemies can die.
