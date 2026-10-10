# Overview
The Norse miniboss is modelled after Sleipnir (8 legged horse), it implements the BossPhaseComponent, so phase one is the first half of its life & phase two is the second half. The miniboss deals out an attack of 20 in phase one and 10 by (`EarthquakeAttack` & `Stampede`) ranged attacks in phase two.

| Horse Sprite | Health | Phase One | Phase Two Attacks| Classes Used |
-- | -- | -- | -- | --
|<img width="100" height="80" alt="image" src="https://github.com/user-attachments/assets/4e0cc5ed-cce3-44a2-aeb0-d5a2331e6dbe" /> [Sleipnir Default Sprite](https://opengameart.org/content/flare-model-horse) | 250 | `PatrolTask` used to wander four corners of room & `OneAttackTask` used to attack enemy when within 2f and cooldown once outside (have the given width) | `EarthquakeAttackTask` 5f ranged attack to player twice & `StampedeTask` which takes 10 from player every rotation by circling the player from 3 | `NPCFactory` `StampedeTaskTest` `OneAttackTaskTest` `EarthquakeTaskTest` `PatrolTaskTest` `EnemyAnimationController` `BossPhaseComponent`

## Manual Testing
Automatic Testing: `StampedeTaskTest`, `OneAttackTaskTest`, `EarthquakeTaskTest` & `PatrolTaskTest`

To test `EnemyAnimationController` used by Norse Miniboss, Sleipnir's sprite should run in the direction it is moving in both phases. Sleipnir should also have an attack animation in phase two from `EarthquakeAtack`.

## UML Diagrams & Sequence Diagrams - Miniboss Lifespan
<img width="1047" height="892" alt="image" src="https://github.com/user-attachments/assets/7e381031-98f5-40e7-baf5-de13eabcb86a" />

<img width="1027" height="847" alt="image" src="https://github.com/user-attachments/assets/48415f5e-5d00-4517-b609-53c036206b6b" />

<img width="2668" height="2624" alt="NPCFactory" src="https://github.com/user-attachments/assets/2ef2e679-2d85-46cc-bd5a-ef780b8975b7" />


