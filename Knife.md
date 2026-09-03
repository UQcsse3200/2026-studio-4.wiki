# Knife

## Description

The Knife is the fastest weapon: a quick, short-range stab with a small hitbox just in front of the player. It trades reach and hit area for speed — the go-to weapon for aggressive, close-up play.

## Implementation

`KnifeWeaponComponent` extends [WeaponComponent](Weapons), so cooldown gating and damage come from the shared `WeaponStatsComponent`: damage is `round(baseAttack × multiplier)`, meaning Strength Charm buffs scale knife hits.

Each stab spawns a blade-shaped hitbox (1.0 × 0.5 m) through `HitboxFactory`:

- The hitbox is **transposed to match the attack axis** — long side pointing along the stab, whether horizontal or vertical — and placed just outside the player's edge.
- Diagonal input **snaps to the nearest cardinal direction**, matching how `WASD` facing works.
- The player is passed as **owner**, so a `FollowComponent` keeps the stab glued to them while they move.
- The lifetime (0.2 s) is deliberately **shorter than the attack cooldown** (0.5 s at attack speed 1.0). A longer-lived stab would still be alive when the next one spawns, and an enemy entering the zone would take a hit from every live hitbox at once — an overlap that grows with attack-speed buffs.

The stab draws a knife sprite rotated to point along the attack direction, pulled slightly back toward the player so it reads as a thrust rather than a floating blade. The sprite is sized independently of the hitbox — see [Weapon Rendering](Weapon-Rendering) for how that works.

## Unit Tests

`KnifeWeaponComponentTest` covers hitbox spawning and following, axis transposition, cardinal snapping, sprite facing, damage scaling, and the lifetime-vs-cooldown guarantee that stabs never stack. See the [Weapons Test Plan](Weapons-Test-Plan) for the full table.

## How to Test

Run the game, open the debug terminal (`F1`), type `weapon knife` and press Enter to equip the knife. Type `debug on` to see hitbox outlines, then close the terminal (`F1`) to return to the game. Move with `WASD` and attack with `J`. A small hitbox and knife sprite should appear in front of the player pointing the way they face, following the player if you move while attacking. Any enemy overlapping the hitbox takes damage and dies once its health reaches zero. Spamming `J` should never produce two live stabs at once.

Verified manually (2 Sept 2026): attack, damage, and follow-while-moving all confirmed working with no crashes.
