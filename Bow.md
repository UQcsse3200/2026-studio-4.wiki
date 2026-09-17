## Description ##
The Bow is a ranged weapon that fires an arrow in the direction the player is aiming. Unlike the Knife and Sword, the arrow travels through the world instead of staying attached to the player.

## Implementation ##
BowWeaponComponent extends WeaponComponent. Firing spawns a hitbox that travels in a straight line, damages the first enemy it hits and disappears, and stops instead of passing through walls, rocks or barrels. If it doesn't hit anything it expires after 1.5 seconds.

## Upgrade ##
Upgrading the bow does two things. The normal attack (`J`) still fires a single arrow, now for 20% more damage. The heavy attack (`K`) fires three arrows at once — one straight ahead and one angled 15 degrees to each side — each dealing the damage of a normal unupgraded shot. Each arrow checks its own path, so if something's blocking the straight shot the two side arrows can still fire. A heavy attack doubles the shared cooldown, so the volley can't be spammed.

While upgraded, every arrow is drawn with a fancier sprite: a winged blade with a blue gem, cut from the same sprite sheet as the normal arrow. This applies to the single shot and to all three arrows of the volley, so an upgraded bow is recognisable at a glance. Reverting the upgrade brings the original arrow back.

Upgrade state is held by WeaponUpgradeComponent on the player rather than in the bow, so upgrading the bow can never change the Knife or Sword. See [Weapon Upgrades](Weapon-Upgrades).

# How to Test
Open the debug terminal (F1) and type `weapon bow` to equip it. Attack with J to fire an arrow, and note that K does nothing but play the attack sound while the bow is unupgraded. Type `upgrade bow` to apply the upgrade: J still fires one arrow, now stronger and drawn with the upgraded sprite, and K fires all three arrows at once. Stand facing a wall and press K to see the blocked straight shot skipped while the two angled arrows still fire. Type `upgrade bow off` to go back to a single base-damage arrow with the original sprite and an inert K.
