## Description ##
The Bow is a ranged weapon that fires an arrow in the direction the player is facing. Unlike the Knife and Sword, its hitbox travels through the world rather than staying attached to the wielder.

## Implementation ##
BowWeaponComponent extends WeaponComponent, using the same shared WeaponStatsComponent for damage and cooldown as the other weapons. Firing spawns a travelling hitbox that moves in a straight line via ProjectileComponent. The arrow damages the first enemy it touches and then despawns — it does not pierce through to hit multiple enemies. If it doesn't hit anything, it expires after 1.5 seconds, which caps its effective range. The arrow also checks a short ray ahead of itself each frame so it stops at walls, rocks, and barrels instead of passing through them.

# How to Test
Run the game, open the debug terminal (`F1`), type `weapon bow` and press Enter to equip the bow. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Face a direction with `WASD` and fire with `J`. The arrow should travel in that direction, damage and disappear on the first enemy it hits (not pass through to hit others), and stop instead of passing through walls, rocks, or barrels.

Verified manually (2 Sept 2026) on the `task/12-bow-weapon` branch: firing in all four directions, hitting and damaging enemies, non-piercing behaviour, and stopping at obstacles were all confirmed working. Arrow expiry after ~1.5 seconds with no target was not tested in this pass.