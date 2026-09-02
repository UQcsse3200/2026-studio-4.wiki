## Description ##
The Sword is a melee weapon intended to sweep a wider arc around the wielder during the swing, giving it a larger effective hit area than the Knife at the cost of a slower attack.

## Implementation ##
SwordWeaponComponent extends WeaponComponent, following the same shared pipeline as other melee weapons (WeaponStatsComponent for cooldown/damage, HitboxFactory for hitbox spawning, FollowComponent for tracking the wielder). A SweepComponent exists in the codebase to support changing the hitbox's local offset over the course of the swing (i.e. the sweeping arc).

# How to Test
Run the game, open the debug terminal (`F1`), type `weapon sword` and press Enter to equip the sword. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Move with `WASD` and attack with `J`. A hitbox should appear on attack and damage/kill overlapping enemies, following the player while moving. The hitbox is expected to sweep through an arc during the attack, visually distinct from the Knife's fixed stab.

Verified manually (2 Sept 2026): attack, damage, and follow-while-moving all confirmed working with no crashes.

# TO DO
With debug hitbox visualisation on, the sword's hitbox looked the same size and shape as the knife's — no visible sweeping arc was observed during manual testing. SweepComponent exists with passing unit tests, so the sweep logic may not yet be wired into SwordWeaponComponent, or the difference may just be subtle at normal gameplay speed. Needs the team to confirm whether this is expected at this stage or a gap to close before the sprint deadline.