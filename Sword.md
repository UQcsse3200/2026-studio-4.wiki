# Sword

## Description

The Sword is the melee crowd-control weapon: instead of stabbing one spot like the [Knife](Knife), it sweeps a 90° arc around the player over the course of the swing. It covers a much larger area at the cost of a slower attack.

## Implementation

`SwordWeaponComponent` extends [WeaponComponent](Weapons), so cooldown gating and damage come from the shared `WeaponStatsComponent`: damage is `round(baseAttack × multiplier)`, meaning Strength Charm buffs scale sword hits.

Each swing spawns a blade-shaped hitbox (1.0 × 0.4 m) through `HitboxFactory` and drives it along an arc:

- The swing starts **half the arc before the aim direction** (45° for the 90° arc), so the direction the player is facing sits in the middle of the sweep.
- A `SweepComponent` on the hitbox interpolates the angle from start to end over the swing's duration (0.5 s), updating the `FollowComponent` offset each frame. Because the offset is relative to the player, the whole arc moves with them while they walk.
- The hitbox is **transposed to match the attack axis** and rides the arc at a reach just outside the player's edge.

The swing draws a sword sprite that turns with the arc: `SweepComponent` also rotates the sprite each frame so the blade points along the swing, and a visual offset pulls the sprite back so the handle stays at the player's hand rather than the blade's midpoint riding the arc. The sprite is sized independently of the thin collision hitbox — see [Weapon Rendering](Weapon-Rendering) for how that works.

## Unit Tests

`SwordWeaponComponentTest` covers the sweeping hitbox (follow + sweep together), axis transposition, the arc starting half a turn before the aim, sprite alignment and rotation through the swing, and damage scaling. `SweepComponentTest` covers the arc interpolation itself: start angle on the first frame, midpoint at half duration, clamping at the end, and safe handling of odd frame times. See the [Weapons Test Plan](Weapons-Test-Plan) for the full table.

## How to Test

Run the game, open the debug terminal (`F1`), type `weapon sword` and press Enter to equip the sword. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Move with `WASD` and attack with `J`. The hitbox outline should sweep a visible 90° arc around the player centred on the facing direction, with the sword sprite turning through the swing and its handle staying near the player. Enemies anywhere along the arc take damage. Attacking while walking moves the whole arc with the player — clearly distinct from the Knife's fixed stab.
