# Types of Enemies

| Enemy Name | Default Sprite | Attack Damage | Attack Style | Health | Main Classes Used |
|---|---|---|---|---|---|
| Bomb Enemy: Beetle {Egyptain}, [Golem](https://elthen.itch.io/2d-pixel-art-mini-golem-sprites) {Greek}, [Knight](https://everlywritesgames.itch.io/nine-realms-alfheim-light-elves-npc-pack) {Norse}, [Zombie](https://peterzhang.itch.io/freechinesepixelcharacterforlunarnewyear) {Chinese} |<img width="50" height="50" alt="Chase Enemy" src="https://github.com/user-attachments/assets/e97c7870-12c3-4d20-8500-b70b15c1248b" /> <img width="50" height="30" alt="image" src="https://github.com/user-attachments/assets/fa9d7639-e177-42f9-b083-1e2c7779a9bd" /> <img width="50" height="70" alt="image" src="https://github.com/user-attachments/assets/a9c8da6f-05eb-481c-a333-86025e91d767" /> <img width="50" height="60" alt="image" src="https://github.com/user-attachments/assets/1dff7aea-e0cf-41f0-b6c5-76148eea4f77" /> | 7 | Roams around the room and chases the player when nearby. It deals contact damage on collision and destroys itself after hitting the player. | 10 | `ExplodeComponent`, `BombEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |
| Split Enemy: [Crab](https://elthen.itch.io/2d-pixel-art-crab-sprites) {Egyptain}, [Medusa](https://free-game-assets.itch.io/free-gorgon-pixel-art-character-sprite-sheets) {Greek}, [Dark Elves](https://craftpix.net/product/pixel-dark-elf-queen-animated-sprite-pack/) {Norse}, [Bug](https://opengameart.org/content/lpc-beetle) {Chinese} | <img width="100" height="50" alt="image" src="https://github.com/user-attachments/assets/f0c95cb2-171e-429a-ada3-5a0437043ae5" /> <img width="70" height="90" alt="image" src="https://github.com/user-attachments/assets/da6afb3f-6146-427e-8ba6-4287cdd64bed" /> <img width="60" height="100" alt="image" src="https://github.com/user-attachments/assets/06e26e4f-a646-4517-882e-aa525a17af25" /> <img width="100" height="90" alt="image" src="https://github.com/user-attachments/assets/b288e620-f3f3-4790-8be5-fe9b4211f6d4" />| 3 on original, 1 on split child | Rapidly chases the player and performs a telegraphed lunge attack with a cooldown. On its first hit reaction, the original enemy is replaced by two weaker children. Split children cannot split recursively. | 10 on original, 5 on split child | `SplitComponent`, `LungeAttackTask`, `TouchAttackComponent`, `ChaseEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |
| Chase Enemy: [Minotaur](https://chierit.itch.io/boss-minotaur) {Greek}, [Sandeye](https://aaronsprites.itch.io/aaron-sprites-freebies-4) {Egyptian}, [Wolf](https://finalbossblues.itch.io/wolf-pack) {Norse}, [Longwei](https://deltasquib.itch.io/pix-realms-dynasty-kingdoms-pack-5) {Chinese} | <img width="100" height="75" alt="image" src="https://github.com/user-attachments/assets/5ad73cee-885c-45dd-a14c-513233ebe86b" /> <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/24e4b508-8d44-4009-aa00-fa2912912e0f" /> <img width="50" height="30" alt="image" src="https://github.com/user-attachments/assets/6eac8d00-d90a-4005-8282-545161bf8b01" /> <img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/e7bc4a44-6fb2-4199-9a8d-a9d48351d511" /> | 2 | Enemies will keep chasing the player around | 40 | `SplitComponent`, `LungeAttackTask`, `TouchAttackComponent`, `ChaseEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |
| Floating Demon: Wasp {Egyptain}, [Harpy](https://www.spriters-resource.com/pc_computer/lostruins/asset/165585/) {Greek}, [Crow](https://meitdev.itch.io/crow) {Norse}, [Jingwei](https://opengameart.org/content/phoenix-reborn) {Chinese} | <img width="65" height="79" alt="image" src="https://github.com/user-attachments/assets/d00ab788-1ffc-44ca-ab22-41065af80bb9" /> <img width="90" height="90" alt="image" src="https://github.com/user-attachments/assets/b2c7067f-c985-4b20-ab19-abcc959b3500" /> <img width="90" height="60" alt="image" src="https://github.com/user-attachments/assets/1f2430a2-5b27-43f5-a0f1-4fb3b16a9948" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/6def8755-d156-47a3-9f26-527cea89b4ed" />| 3 per projectile | Patrols along a triangular route and fires three ranged projectiles in a spread pattern. | 77 | `FloatingDemonProjectileFactory`, `FloatingDemonConfig`, `RangedAttackTask`, `PatrolTask`, `NPCFactory`, `EnemyAnimationController` |
|Giant Enemy: [Mummy](https://opengameart.org/content/mummies) {Egyptain}, [Cyclops](https://elthen.itch.io/2d-pixel-art-cyclops-sprites){Greek}, [Jotunn](https://aethermancer.wiki.gg/wiki/Jotunn/Gallery) {Norse}, [Wukong](https://knobiek.itch.io/wukong) {Chinese} |<img width="70" height="100" alt="image" src="https://github.com/user-attachments/assets/1335c475-bc41-4981-82e3-c2c807ac992d" /> <img width="40" height="100" alt="image" src="https://github.com/user-attachments/assets/dc910823-0bf3-4625-8ecf-488a23bde30d" /> <img width="100" height="80" alt="image" src="https://github.com/user-attachments/assets/031aee01-b447-4550-8373-0201c83599d2" /> <img width="70" height="100" alt="image" src="https://github.com/user-attachments/assets/ee1f2855-fc80-41c7-b21c-1c1116eaa146" /> | 3 | Wanders slowly and then when near player chases at the same pace | 30 |`GiantEnemyConfig`, `NPCFactory`, `WanderTask`, `ChaseTask`, `EnemyAnimationController` |

# Enemy Disposal
All NPC types (minibosses and small enemies) use `EnemyDeathComponent(hasDeathAnimation)`, the small enemies use `EnemyDeathComponent(hasDeathAnimation, isEnemy)` to handle their death animations and disposal with the AITaskComponent and PhysicsMovementComponent. 

When `CombatStatsComponent` changes an enemy's health from above to zero, it triggers the `entityDied` event. `EnemyDeathComponent` listens for this event and triggers `dieAnimation`. The animation is then handled by `EnemyAnimationController`. Once the death animation finishes, the controller calls `ServiceLocator.getEntityService().scheduleDisposal(entity)` to safely remove the enemy.

<img width="1912" height="356" alt="image" src="https://github.com/user-attachments/assets/728542ce-6515-4abe-bda5-9297d73d083f" />



# Extending Enemies

New ground-based enemy types can be created by reusing `NPCFactory.createBaseNPC()`, which provides the common physics, movement, collision, hitbox, and death-handling components. A dedicated factory method can then add the new enemy's combat statistics, AI tasks, animations, and specialised behaviour components.

To make a new enemy type available in rooms, define its configuration and add the corresponding creation logic to `EnemySpawnConfig` and `EnemyManagerComponent`. Existing events such as `entityDied`, `hitReaction`, and `spawnChildren` allow enemy components and the room system to communicate without tightly coupling their implementations.


# How to Test
**1. Automated Testing**

From the source directory, run the complete test suite:
./gradlew test

The enemy-specific unit and integration tests are listed in the Automated Verification section below.

**2. Manual Verification**
Launch the game and enter rooms containing the configured enemy types. Verify the following behaviours:

* The Bomb Enemy wanders, chases the player, deals contact damage, and removes itself after colliding with the player.
* The Chase Enemy follows the player and performs its telegraphed lunge attack and is replaced by its children when killed
* The split children do not split again when attacked.
* The Floating Demon follows its triangular patrol route and fires three projectiles in a spread pattern.
* Enemies play their death animations and are removed after their health reaches zero.
* The room is only cleared after all tracked enemies, including Chase Enemy children, have been defeated.


# Current Status
1. Implemented
* Bomb Enemy, Chase Enemy, Giant Enemy and Floating Demon creation through NPCFactory.
* Room-configured enemy spawning and tracking through EnemyManagerComponent.
* Enemy health, hit reactions, death events, death animations, and deferred disposal.
* Chase Enemy lunge behaviour and split-on-hit behaviour.
* Split children are registered and tracked by the room.
* Only the original Chase Enemy receives a SplitComponent; its children cannot split recursively.
* Floating Demon triangle patrol, ranged attacks, projectile movement, and projectile damage.

2. Automated Verification

The enemy implementation is covered by unit and integration tests, including:
* EnemyDeathComponentTest
* EnemyAnimationDisposalTest
* EnemyManagerComponentTest
* SplitComponentTest
* LungeAttackTaskTest
* PatrolTaskTest
* RangedAttackTaskTest
* BombEnemyTest
* ChaseEnemyTest
* GiantEnemyTest
* FloatingDemonTest
* FloatingDemonProjectileFactoryTest
* CollisionSpawnTest
* CollisionDisposalTest
* A regression test in SplitComponentTest confirms that Chase Enemy children do not receive another SplitComponent, preventing recursive enemy spawning.
