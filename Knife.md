## Description ##
The Knife is the simplest weapon in the game using quick directional stabs with a small rectangular hitbox.

## Implementation ##
KnifeWeaponComponent extends WeaponComponent but introduces its own specific variables corresponding to the duration of the attack, the size of the hitbox, and the reach of the hitbox. These variables are to differentiate weapon subclasses and give unique properties and gameplay feel to each.

# How to Test
Run the game, open the debug terminal (`F1`), type `weapon knife` and press Enter to equip the knife. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Move with `WASD` and attack with `J`. A small hitbox should appear in front of the player on attack, following the player if you move while attacking, and any enemy overlapping it should take damage and die once health reaches zero.

Verified manually (2 Sept 2026): attack, damage, and follow-while-moving all confirmed working with no crashes.