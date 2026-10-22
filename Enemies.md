# Enemies

> **Current implementation:** checked against `main` at [77e0b9b2](https://github.com/UQcsse3200/2026-studio-4/tree/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8) on 21 October 2026. Values below are defaults before room difficulty scaling unless stated otherwise.

Team 1 implements five regular-enemy archetypes with four dungeon themes, plus the minibosses and Final Boss linked below. Sprite thumbnails and original art credits are retained in the table.

Related: [Enemy AI and Navigation](Enemy-AI-and-Navigation) · [EnemyStatDisplay](Enemy-Stat-Display) · [Team 1 Test Plan](Team-1-Enemies-and-Bosses-Test-Plan).

## Types and default statistics

| Enemy Name | Default Sprite | Attack Damage | Attack Style | Health | Main Classes Used |
|---|---|---|---|---|---|
| Bomb Enemy: Beetle {Egyptian}, [Golem](https://elthen.itch.io/2d-pixel-art-mini-golem-sprites) {Greek}, [Knight](https://everlywritesgames.itch.io/nine-realms-alfheim-light-elves-npc-pack) {Norse}, [Zombie](https://peterzhang.itch.io/freechinesepixelcharacterforlunarnewyear) {Chinese} |<img width="50" height="50" alt="Chase Enemy" src="https://github.com/user-attachments/assets/e97c7870-12c3-4d20-8500-b70b15c1248b" /> <img width="50" height="30" alt="image" src="https://github.com/user-attachments/assets/fa9d7639-e177-42f9-b083-1e2c7779a9bd" /> <img width="50" height="70" alt="image" src="https://github.com/user-attachments/assets/a9c8da6f-05eb-481c-a333-86025e91d767" /> <img width="50" height="60" alt="image" src="https://github.com/user-attachments/assets/1dff7aea-e0cf-41f0-b6c5-76148eea4f77" /> | 11 nominal (config 7 + factory 4) | Visible player contact starts a 2-second fuse. Damage is attempted only if the player still overlaps when it expires; the enemy then dies. | 10 | `ExplodeComponent`, `BombEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |
| Split Enemy: [Crab](https://elthen.itch.io/2d-pixel-art-crab-sprites) {Egyptian}, [Medusa](https://free-game-assets.itch.io/free-gorgon-pixel-art-character-sprite-sheets) {Greek}, [Dark Elves](https://craftpix.net/product/pixel-dark-elf-queen-animated-sprite-pack/) {Norse}, [Bug](https://opengameart.org/content/lpc-beetle) {Chinese} | <img width="100" height="50" alt="image" src="https://github.com/user-attachments/assets/f0c95cb2-171e-429a-ada3-5a0437043ae5" /> <img width="70" height="90" alt="image" src="https://github.com/user-attachments/assets/da6afb3f-6146-427e-8ba6-4287cdd64bed" /> <img width="60" height="100" alt="image" src="https://github.com/user-attachments/assets/06e26e4f-a646-4517-882e-aa525a17af25" /> <img width="100" height="90" alt="image" src="https://github.com/user-attachments/assets/b288e620-f3f3-4790-8be5-fe9b4211f6d4" />| 2 parent / 1 child | Pursues and lunges. On death, the parent is replaced by two weaker children; children cannot split again. Medusa also has hit recovery. | 40 parent / 30 child | `SplitComponent`, `GroundChaseTask`, `LungeAttackTask`, `TouchAttackComponent`, `MedusaHitRecoveryComponent`, `NPCFactory` |
| Chase Enemy: [Minotaur](https://chierit.itch.io/boss-minotaur) {Greek}, [Sandeye](https://aaronsprites.itch.io/aaron-sprites-freebies-4) {Egyptian}, [Wolf](https://finalbossblues.itch.io/wolf-pack) {Norse}, [Longwei](https://deltasquib.itch.io/pix-realms-dynasty-kingdoms-pack-5) {Chinese} | <img width="100" height="75" alt="image" src="https://github.com/user-attachments/assets/5ad73cee-885c-45dd-a14c-513233ebe86b" /> <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/24e4b508-8d44-4009-aa00-fa2912912e0f" /> <img width="50" height="30" alt="image" src="https://github.com/user-attachments/assets/6eac8d00-d90a-4005-8282-545161bf8b01" /> <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/e7bc4a44-6fb2-4199-9a8d-a9d48351d511" /> | 2 base; attack behaviour varies by skin | Pursues using ground navigation and performs a telegraphed lunge. These variants do not split. Minotaur uses timed axe attacks and dedicated animations. | 40 | `GroundChaseTask`, `LungeAttackTask`, `TouchAttackComponent`, `MinotaurAnimationController`, `MinotaurAttackRenderComponent`, `MinotaurDashTrailComponent`, `NPCFactory` |
| Flying Enemy: Wasp {Egyptian}, [Harpy](https://www.spriters-resource.com/pc_computer/lostruins/asset/165585/) {Greek}, [Crow](https://meitdev.itch.io/crow) {Norse}, [Jingwei](https://opengameart.org/content/phoenix-reborn) {Chinese} | <img width="65" height="79" alt="image" src="https://github.com/user-attachments/assets/d00ab788-1ffc-44ca-ab22-41065af80bb9" /> <img width="90" height="90" alt="image" src="https://github.com/user-attachments/assets/b2c7067f-c985-4b20-ab19-abcc959b3500" /> <img width="90" height="60" alt="image" src="https://github.com/user-attachments/assets/1f2430a2-5b27-43f5-a0f1-4fb3b16a9948" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/6def8755-d156-47a3-9f26-527cea89b4ed" />| 7 per projectile | Patrols a triangle relative to its spawn position and fires three spread projectiles. Projectiles stop at solid obstacles. | 77 | `FlyingEnemyPatrolComponent`, `FloatingDemonProjectileFactory`, `RangedAttackTask`, `PatrolTask`, `ProjectileMovementComponent`, `NPCFactory` |
|Giant Enemy: [Mummy](https://opengameart.org/content/mummies) {Egyptian}, [Cyclops](https://elthen.itch.io/2d-pixel-art-cyclops-sprites){Greek}, [Jotunn](https://aethermancer.wiki.gg/wiki/Jotunn/Gallery) {Norse}, [Wukong](https://knobiek.itch.io/wukong) {Chinese} |<img width="70" height="100" alt="image" src="https://github.com/user-attachments/assets/1335c475-bc41-4981-82e3-c2c807ac992d" /> <img width="40" height="100" alt="image" src="https://github.com/user-attachments/assets/dc910823-0bf3-4625-8ecf-488a23bde30d" /> <img width="100" height="80" alt="image" src="https://github.com/user-attachments/assets/031aee01-b447-4550-8373-0201c83599d2" /> <img width="70" height="100" alt="image" src="https://github.com/user-attachments/assets/ee1f2855-fc80-41c7-b21c-1c1116eaa146" /> | 3 | Wanders and chases the player when nearby. | 30 | `GiantEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |

## Enemy Spawning
Enemy Spawning happens in `EnemyManagerComponent`. `spawnEnemies` does a check, `outOfBounds` which takes in the `roomConfig` and the `EntitySpawnPos` and checks that the entity spawn point is not where a wall is placed, if it is then a subsequent check in `findClosestAvaliableTile` finds a tile nearby which the enemy can be spawned on. `findClosestAvaliableTile` is only used for split enemies when spawning their children. This check assumes that developers would not make an enemy spawn config be outside the walls but within the map size and because of this `outOfBounds` is mainly used for split enemy. 

## Damage, splitting and scaling

Bombs do not explode immediately on first contact. `ExplodeComponent` starts the configured fuse on eligible contact, checks overlap again at expiry, and removes the bomb even if the player has escaped. Concealment suppresses detection/damage, and disposal cancels pending fuse work.

Only the split variants receive `SplitComponent`. It listens to hit reactions but creates children only once the parent is dead. Each child receives 75% of the parent's maximum health and half its base attack (at least 1), so the unscaled defaults are 30 HP and 1 attack. Children do not receive another `SplitComponent`. The room registers them through `spawnChildren` before considering the encounter complete.

Room difficulty calls `CombatStatsComponent.scale(completedDungeons)` on tracked enemies. It adds `int(originalMaxHealth × 0.5 × completedDungeons)` to maximum health and an equivalent increment to base attack, then starts the enemy at full health. Health and maximum health are updated together before `updateMaxHealth` and `updateHealth` are emitted. Thus health bars and half-health boss transitions see consistent values. Skill-specific fixed damage is not automatically derived from base attack.

Medusa uses a 1.5-second contact-damage interval and a 3-second lunge cooldown. A surviving, effective player hit starts or refreshes a 350 ms recovery period: movement, contact damage and knockback are suppressed and the pending/current lunge is cancelled. This also applies to Medusa children. Minotaur instead uses its axe attack window and one-hit-per-attack tracking, with a red dash trail and speed-line feedback. See [Enemy AI and Navigation](Enemy-AI-and-Navigation).

## Flying enemies and projectiles

`FlyingEnemyPatrolComponent` establishes a spawn-relative triangular patrol after placement. `RangedAttackTask` requests a three-shot spread. The room receives `enemyProjectileSpawned` and owns projectile spawning/disposal; projectiles are not additional enemies to defeat.

Themed atlases can supply `projectile` and `projectileHit` regions. Wasp, Harpy, Crow and Jingwei all contain both region sets at the documented revision. If the selected atlas lacks the projectile region, `FloatingDemonProjectileFactory` uses `images/flying-enemy/floating-demon-projectile.atlas`. Flight defaults are speed 5, maximum distance 7 and lifetime 1.8 seconds. Swept obstacle checks prevent shots passing through walls between frames.

## Factories and assets

`NPCFactory.createBaseNPC()` provides `PhysicsComponent`, `PhysicsMovementComponent`, `ColliderComponent`, an NPC `HitboxComponent` and `StatusEffectsControllerComponent`. Concrete factories add combat stats, AI, rendering, health bars and the appropriate death lifecycle; the base helper does not add death handling itself.

| Resource directory | Regular-enemy skins |
| --- | --- |
| `images/bomb-enemy/` | Beetle, Golem, Knight, Zombie |
| `images/split-enemy/` | Crab, Medusa, Dark Elves, Bug |
| `images/chase-enemy/` | Sandeye, Minotaur, Wolf, Longwei |
| `images/flying-enemy/` | Wasp, Harpy, Crow, Jingwei and fallback projectile atlas |
| `images/giant-enemy/` | Mummy, Cyclops, Jotunn, Wukong |

Load required textures/atlases through the room resource lifecycle before creating enemies. New room-spawnable types also need the matching `EnemySpawnConfig` type and `EnemyManagerComponent` factory mapping. Theme-specific methods in `NPCFactory` reuse the common archetype builders. The room supplies spawn positions for flying patrols and Sleipnir, and bounds/camera context for the Snake. Flying enemies and Dragon publish `NPCFactory.PROJECTILE_SPAWNED` (`enemyProjectileSpawned`); the room connects that event before registration and owns the resulting projectiles. Before creating or tracking an enemy, the room rejects configured positions on wall or empty tiles. Chasing and burrowing additionally require their movement-specific obstacle checks.

## Room placement and final balance

Enemy type, count and placement are configured in the `enemySpawns` arrays in [rooms.json](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/assets/configs/rooms.json). PR #341 reduced Medusa crowding in the Greek entrance; its current starting group is five Medusas and three Minotaurs. The Medusa recovery and cooldown changes are described above.

[PR #388](https://github.com/UQcsse3200/2026-studio-4/pull/388) increased enemy density across the four regular Egyptian rooms and adjusted Norse and Chinese entrance groups. Current configured groups are:

| Room | Initial enemy group |
| --- | --- |
| `dungeonTwoEntrance` | 8 Crab + 6 Sandeye |
| `dungeonTwoSide` | 8 Sandeye + 8 Mummy |
| `dungeonTwoMiddle` | 8 Beetle + 8 Wasp |
| `dungeonTwoAntechamber` | 9 Crab + 9 Mummy |
| `dungeonThreeEntrance` | 6 Dark Elves + 8 Wolf |
| `dungeonFourEntrance` | 6 Bug + 5 Longwei |

These counts describe the initially configured entities; split children are created later during combat. The same update sets the Snake's base maximum health to 250 and enlarges its sprite and burrow dust. See [Snake Miniboss Remake](Snake-Miniboss-Remake) for its collider and effect behaviour.

## Death and room integration

Regular enemies use `EnemyDeathComponent` with `EnemyAnimationController`. The `entityDied` event stops combat/movement and starts the appropriate death animation. Removal is deferred through `EntityService.scheduleDisposal(...)`, avoiding disposal while the physics world is locked.

Bosses have additional lifecycle rules. Cerberus retains its body while side heads survive and emits `cerberusDefeated` only after all three heads die. The Final Boss completes through `finalBossEncounterCompleted` after Grandpa's return transformation; completion does not require killing the peaceful Grandpa. Refer to each boss page before reusing generic death handling.

The Team 1 magnetic-pickup contribution works with ordinary room drops: holding **E for one second** attracts the current eligible drops; releasing E does not cancel drops already travelling. Later drops need a new hold. Short E interaction is resolved on release, while a completed hold suppresses that interaction. Final Boss ice pickups and Snake shield gems retain their own encounter-specific collection rules. See the shared [Item Pickup](Item-Pickup) page and the Team 1 regression plan.

## Boss encounters

| Dungeon | Boss | Documentation |
| --- | --- | --- |
| Dungeon 1 — Greek | Cerberus | [Three-head combat, chain and mist](https://github.com/UQcsse3200/2026-studio-4/wiki/Mini-Boss-1:-Cerberus) |
| Dungeon 2 — Egyptian | Snake | [Current burrow/poison/shield encounter](Snake-Miniboss-Remake) |
| Dungeon 3 — Norse | Sleipnir | [Patrol, earthquake and stampede](https://github.com/UQcsse3200/2026-studio-4/wiki/Miniboss-4:-Sleipnir-%28Norse-Miniboss%29) |
| Dungeon 4 — Chinese | Dragon | [Thunder Orb, Cloud Dash and Storm Zone](https://github.com/UQcsse3200/2026-studio-4/wiki/Mini-Boss-3:-Chinese-Dragon) |
| Final Boss room | Grandpa | [All three stages and achievements](Final-Boss-Grandpa) |

## Verification and merged work

The [Team 1 Test Plan](Team-1-Enemies-and-Bosses-Test-Plan) maps current test classes to manual gameplay checks and distinguishes historical coverage reports from current source inspection.

Core implementation: [NPCFactory.java](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/src/main/com/csse3200/game/entities/factories/NPCFactory.java), [SplitComponent.java](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/src/main/com/csse3200/game/components/SplitComponent.java), [ExplodeComponent.java](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/src/main/com/csse3200/game/components/ExplodeComponent.java), [CombatStatsComponent.java](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/src/main/com/csse3200/game/components/CombatStatsComponent.java), [FloatingDemonProjectileFactory.java](https://github.com/UQcsse3200/2026-studio-4/blob/77e0b9b2c8c543e9058d07eb18d9fbc9779eb5d8/source/core/src/main/com/csse3200/game/entities/factories/FloatingDemonProjectileFactory.java).

Merged development: enemy foundations [#35](https://github.com/UQcsse3200/2026-studio-4/pull/35), [#63](https://github.com/UQcsse3200/2026-studio-4/pull/63), [#77](https://github.com/UQcsse3200/2026-studio-4/pull/77), [#113](https://github.com/UQcsse3200/2026-studio-4/pull/113), themed/chase variants [#229](https://github.com/UQcsse3200/2026-studio-4/pull/229), [#249](https://github.com/UQcsse3200/2026-studio-4/pull/249), contact and wall fixes [#225](https://github.com/UQcsse3200/2026-studio-4/pull/225), [#226](https://github.com/UQcsse3200/2026-studio-4/pull/226), spawn bounds [#286](https://github.com/UQcsse3200/2026-studio-4/pull/286), Minotaur integration [#312](https://github.com/UQcsse3200/2026-studio-4/pull/312), ground navigation [#325](https://github.com/UQcsse3200/2026-studio-4/pull/325), shared factory/patrol/projectile fixes [#332](https://github.com/UQcsse3200/2026-studio-4/pull/332), magnetic pickup [#339](https://github.com/UQcsse3200/2026-studio-4/pull/339), Medusa recovery [#341](https://github.com/UQcsse3200/2026-studio-4/pull/341), and asset/projectile integration [#371](https://github.com/UQcsse3200/2026-studio-4/pull/371), [#380](https://github.com/UQcsse3200/2026-studio-4/pull/380). Minotaur attack visuals in #312 were contributed by Team 5 and integrated into Team 1 enemy behaviour.
