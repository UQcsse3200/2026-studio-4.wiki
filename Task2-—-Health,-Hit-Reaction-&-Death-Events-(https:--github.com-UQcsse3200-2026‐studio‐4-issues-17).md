Owner: @Emma-Cao0402
## What has been implemented

* Updated 'CombatStatsComponent' to handle 'takeDamage()' and emit the 'entityDied' event when health reaches zero.
* Refactored 'hitReaction' event in 'CombatStatsComponent' to include the 'attacker' entity reference for directional hit processing.
* Implemented 'KnockbackComponent' to apply physical linear impulses to our game upon receiveing hit events.
* Added and updated unit tests for 'CombatstatsComponent' , 'KnockbackComponent' and 'EnemyDeathComponent'.

## Integration / Interface Notes

* 'CombatStatsComponent' now triggers ' "hitReaction'' (passing 'attacker') and '"entityDied"' events for other components to listen to.
<img width="1270" height="320" alt="image" src="https://github.com/user-attachments/assets/d52dfe84-b71a-429e-94d0-15782c7bbea4" />

* 'KnockbackComponent' listens to '"hitReaction"' and requires 'PhysicsComponent' on the same entity to apply impulse forces.
<img width="1486" height="243" alt="image" src="https://github.com/user-attachments/assets/f410b41a-71fa-4bbb-a7f4-501f08b31445" />

## Testing

'CombatStatsComponentTest': Verified damage calculation and death event triggers.
'KnocjbackComponentTest': Verified 'applyLinearImpulse' call on physics body when hit by an attacker.