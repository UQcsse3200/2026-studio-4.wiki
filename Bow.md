# Bow

## Description

The Bow is the ranged weapon: it fires an arrow in the direction the player is facing. Unlike the [Knife](Knife) and [Sword](Sword), its hitbox travels through the world rather than staying attached to the wielder.

## Implementation

`BowWeaponComponent` extends [WeaponComponent](Weapons), so cooldown gating and damage come from the shared `WeaponStatsComponent`: damage is `round(baseAttack × multiplier)`, meaning Strength Charm buffs scale arrow hits.

Firing spawns a small world-space hitbox (no owner, so it does not follow the player) that travels in a straight line via `ProjectileComponent`:

- The arrow **damages the first enemy it touches and then despawns** — it does not pierce through to hit multiple enemies.
- If it hits nothing, it **expires after 1.5 seconds**, which caps its effective range.
- Arrow hitboxes don't collide with static objects on their own, so the arrow **checks a short ray ahead of itself each frame** and despawns when a wall, rock, or barrel is in the way — it never tunnels through, even on a slow frame.
- The spawn point sits just outside the player's edge, and the bow **refuses to fire if that spawn point is already past an obstacle** the player is standing against, so you can never shoot through a wall you're touching.

The arrow draws a throwing-knife sprite rotated once to point along its flight direction, drawn larger than the small collision hitbox so it reads at speed without widening what it hits — see [Weapon Rendering](Weapon-Rendering) for how that works.

## Unit Tests

`BowWeaponComponentTest` covers spawning the travelling hitbox with scaled damage and refusing to fire through an adjacent wall. `ProjectileComponentTest` covers straight-line flight, despawning on the first enemy hit, and stopping at walls across many ranges, frame rates, and frame hitches. See the [Weapons Test Plan](Weapons-Test-Plan) for the full table.

## How to Test

Run the game, open the debug terminal (`F1`), type `weapon bow` and press Enter to equip the bow. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Face a direction with `WASD` and fire with `J`. The arrow should spawn at the player's edge with its sprite pointing along the flight, travel in a straight line, damage and disappear on the first enemy it hits (not pass through to hit others), and stop instead of passing through walls, rocks, or barrels. Firing into a wall you are standing against should produce no arrow at all.

Verified manually (2 Sept 2026) on the `task/12-bow-weapon` branch: firing in all four directions, hitting and damaging enemies, non-piercing behaviour, and stopping at obstacles were all confirmed working. Arrow expiry after ~1.5 seconds with no target was not tested in this pass.
