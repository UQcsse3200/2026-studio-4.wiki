## Description ##
The Bow is a ranged weapon that fires an arrow in the direction the player is aiming. Unlike the Knife and Sword, the arrow travels through the world instead of staying attached to the player.

## Implementation ##
BowWeaponComponent extends WeaponComponent. Firing spawns a hitbox that travels in a straight line, damages the first enemy it hits and disappears, and stops instead of passing through walls, rocks or barrels. If it doesn't hit anything it expires after 1.5 seconds.

## Upgrade ##
Once upgraded, an attack fires three arrows instead of one - one straight ahead and one angled 15 degrees to each side. Each arrow checks its own path, so if something's blocking the straight shot the two side arrows can still fire.

# How to Test
Open the debug terminal (F1) and type `weapon bow` to equip it. Attack with J to fire an arrow. Type `upgrade bow` to turn on the splitting shot, then attack again to see all three arrows. Type `upgrade bow off` to go back to a single arrow.
