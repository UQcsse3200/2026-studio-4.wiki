## Description ##
The Knife is the simplest weapon in the game using quick directional stabs with a small rectangular hitbox.

## Implementation ##
KnifeWeaponComponent extends WeaponComponent but introduces its own specific variables corresponding to the duration of the attack, the size of the hitbox, and the reach of the hitbox. These variables are to differentiate weapon subclasses and give unique properties and gameplay feel to each.

## Upgrade ##
Once upgraded, the knife unlocks a heavy attack: a flurry of two quick slashes followed by a finishing stab that knocks the enemy back. The upgrade also swaps in a fancier gold-guard blade for every strike, light or heavy.

# How to Test
Open the debug terminal (F1) and type `weapon knife` to equip it. Attack with J for the stab. Type `upgrade knife` to unlock the heavy attack, then attack with K for the flurry - you should also see the blade switch to the gold sprite. Type `upgrade knife off` to go back to normal.