Testing is divided into automated unit tests and manual gameplay tests.

This plan covers Team 1 enemies, minibosses, the Final Boss and ordinary-drop magnetic pickup. Shared systems are checked where they interact with these features.

**Version:** `main` at [78c7cd4](https://github.com/UQcsse3200/2026-studio-4/tree/78c7cd45309ed5839565af43eb3f34874f66313d), 21 October 2026.

# Automated Unit Testing

Run from the repository root with JDK 21:

```bash
cd source
./gradlew spotlessCheck :core:test
```

On Windows, use `.\gradlew.bat` in place of `./gradlew`.

## Files

The main test files are listed below. They are under [source/core/src/test/com/csse3200/game](https://github.com/UQcsse3200/2026-studio-4/tree/78c7cd45309ed5839565af43eb3f34874f66313d/source/core/src/test/com/csse3200/game).

- **EnemyDeathComponentTest.java / EnemyAnimationDisposalTest.java / SplitComponentTest.java / EnemyManagerComponentTest.java**: Death animation/disposal, one split into two children, no recursive split and room tracking.
- **GroundChaseTaskTest.java / ObstacleNavigationTest.java / LungeAttackTaskTest.java / MedusaHitRecoveryComponentTest.java**: Collider clearance, pursuit recovery, attack cancellation and Medusa recovery.
- **MinotaurCombatIntegrationTest.java / MinotaurAnimationControllerTest.java / MinotaurAttackRenderComponentTest.java / MinotaurDashTrailComponentTest.java**: Attack timing, one-hit windows, directional rendering and dash feedback.
- **FlyingEnemyPatrolComponentTest.java / PatrolTaskTest.java / RangedAttackTaskTest.java / ProjectileMovementComponentTest.java / FloatingDemonProjectileFactoryTest.java**: Spawn-relative patrol, spread attacks, projectile resources, movement and wall checks.
- **EnemyStatDisplayTest.java / NPCFactoryTest.java / DragonPhaseComponentTest.java / CerberusStatusEffectsTest.java**: Component assembly, health/max-health updates, scaling/phase boundaries and shared status support.
- **SnakeBurrowNavigatorTest.java / SnakeBurrowWallCollisionTest.java / SnakeBurrowRoomTraversalTest.java / SnakeBurrowComponentTest.java / SnakePoisonVolleyComponentTest.java**: Underground routes, footprint collision, traversal, phase timing, immunity and volleys.
- **SnakeShieldComponentTest.java / SnakeShieldPickupComponentTest.java / SnakeGemSpawnAreaTest.java**: Shield durability, refill/healing, visibility/bounds and safe gem placement.
- **CerberusTest.java / CerberusDeathComponentTest.java / CerberusPhaseComponentTest.java / CerberusProjectileComponentTest.java**: Three-head assembly, independent death, combined-health phases and projectile lifecycle.
- **DragonTest.java / DragonAttackCoordinatorComponentTest.java / DragonCloudDashMovementComponentTest.java / DragonStormZoneComponentTest.java / ThunderOrbHitComponentTest.java**: Phase plans, obstacle-safe dash, delayed zones and single-hit projectile behaviour.
- **SleipnirEnemyTest.java / OneAttackTest.java / EarthquakeAttackTest.java / StampedeTest.java**: Factory/task behaviour and the two combat phases.
- **FinalBossStageOneEntranceTest.java / FinalBossHealthProgressionTest.java / FinalBossPhaseControllerComponentTest.java / FinalBossPetrificationComponentTest.java / FinalBossGrandpaReturnTest.java**: Entrance, scripted health boundaries, phase protection, petrification and peaceful ending.
- **FinalBossStageTwoFireIntegrationTest.java / FinalBossStageTwoIceIntegrationTest.java / FinalBossStageTwoPlayerIceIntegrationTest.java / FinalBossStageTwoPickupIntegrationTest.java / FinalBossStageTwoIceInputTest.java**: Fire/walls, cover, fractional player ice damage, pickups and input cleanup.
- **FinalBossStageThreeVolleyTest.java / FinalBossStageThreeSlamTest.java / FinalBossStatueCollisionTest.java / FinalBossTornadoSpacingIntegrationTest.java / FinalBossTornadoDamageIntegrationTest.java**: Volley/strike timing, slams, statue walls, tornado spacing and shared damage.
- **FinalBossAchievementComponentTest.java**: Stage 1 break achievement only; do not infer all seven Final Boss challenge paths are covered.
- **RoomMagneticPickupComponentTest.java / MagneticPickupHintDisplayTest.java**: Hold-E activation, drop ownership/lifecycle and hint behaviour.

## Test results

The [Game Unit Tests run](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39570040244) for `78c7cd4` completed successfully on 21 October 2026. It ran `./gradlew test` with OpenJDK 21. The complete job log contains **2,703 PASSED entries** across the repository. This total includes all teams' tests. The [Java Format run](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39570040293) for the same commit also passed.

**Screenshot 1 — Successful test run on the documented main commit.**

![Successful Game Unit Tests run for main 78c7cd4](https://github.com/user-attachments/assets/35cda94b-eed8-4d9a-8207-5a63c5472f73)

**Screenshot 2 — Final Boss Stage 1 break achievement tests.** All 16 tests in `FinalBossAchievementComponentTest` passed, including shielded hits, damage over time and interrupted attempts.

![All 16 Final Boss Stage 1 break achievement tests passed](https://github.com/user-attachments/assets/eb74cea5-14f9-417a-938f-e02b35e5d2e4)

**Screenshot 3 — Snake underground navigation tests.** All 13 tests in `SnakeBurrowNavigatorTest` passed, covering wall corners, wide collision footprints, unreachable targets and route updates.

![All 13 Snake underground navigation tests passed](https://github.com/user-attachments/assets/05eddb55-19b8-43b0-8e64-1fb97442fef2)

These are screenshots of the [same CI job](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39570040244/job/119121627677). The run generated a JaCoCo report but did not upload the HTML report as an artifact, so no current coverage percentage is reported here. After a local full test run, open:

- Test report: `source/core/build/reports/tests/test/index.html`
- Coverage report: `source/core/build/reports/jacoco/test/html/index.html`

The other six Final Boss achievement paths and the three Snake challenge conditions still need the manual checks below; the current dedicated achievement test above covers only the Stage 1 break challenge. Historical coverage results remain on the [Snake remake](Snake-Miniboss-Remake#testing-and-coverage) and [Final Boss remake](Final-Boss-Stage-2-Remake-and-Stage-3-Improvements#historical-measured-coverage-and-scope) pages under their original revisions.

# Manual Testing

Use a fresh run or encounter for each achievement attempt. Record the commit, save state, actual result and a screenshot or short video when completing a check. The steps below describe the expected behaviour; manual results for this revision have not yet been recorded.

## Keybindings

| Key | Action |
| --- | --- |
| W / A / S / D | Move |
| Space | Dash; jump when enabled during the Final Boss statue phase |
| J | Normal attack; hold to fire collected ice in Final Boss Stage 2 |
| K | Heavy weapon attack |
| E | Short interaction; hold for 1 second to collect ordinary drops magnetically |
| F1 | Open or close the debug terminal |

## Test setup

Use `room goto <roomId>` in the terminal to reach a boss room:

| Boss | Room ID |
| --- | --- |
| Cerberus | `dungeonOneEnd` |
| Snake | `dungeonTwoEnd` |
| Sleipnir | `dungeonThreeEnd` |
| Dragon | `dungeonFourEnd` |
| Final Boss | `finalBossRoom` |

From outside the Final Boss room, `room fb_stage 1`, `room fb_stage 2` or `room fb_stage 3` starts a fresh encounter at that stage. Test kill and challenge conditions through normal combat; `room clear` bypasses those conditions. For unlock checks, use a save where the relevant achievement is still locked.

## Gameplay checks

1. **Regular enemy variants** → Visit all four dungeon themes. Check skin/animation/health bar, bomb fuse and dodge, parent death producing exactly two nonrecursive children, and non-splitting chase variants. **Expected:** Bomb damages only eligible overlap at fuse expiry; children are tracked; room clears after all tracked enemies die.

2. **Walls, crowds and interrupted pursuit** → Chase around corners/doorways with several enemies; interrupt with lunge/recovery; conceal the player; test near room boundaries. **Expected:** No footprint clipping or waypoint overshoot; blocked enemies stop/replan/yield; chase resumes appropriately and concealment suppresses acquisition.

3. **Medusa and Minotaur** → Hit Medusa during lunge preparation and movement, including a child; repeat during recovery. Observe Minotaur axe and post-charge attacks. **Expected:** Medusa recovery refreshes without contact damage/knockback; Minotaur damage matches its attack window and each attack hits at most once.

4. **Flying enemies and resources** → Observe Wasp, Harpy, Crow and Jingwei in their rooms; move behind walls and watch volleys/impact animation. **Expected:** Patrol stays spawn-relative; three-shot spread uses the themed regions; shots cannot pass through walls. Fallback resources remain valid.

5. **Scaling and health display** → Enter boss rooms after different completed-dungeon counts; inspect starting/current/max health and damage to the half-health boundary. **Expected:** Full health at spawn, correctly filled bars and no premature phase transition. Dragon base maximum is 200; phase threshold is half actual maximum.

6. **Cerberus** → Kill the middle head first, then side heads; enter/leave mist, let it expire, kill its source, and observe movement/status restoration. **Expected:** Surviving heads keep functioning; chain/body persist while required; one complete-boss achievement after all heads die. Record mist-effect restoration, not only visual removal.

7. **Snake routes and shield** → Fight near solid corners; observe underground detours/warnings; enter Phase 2; collect/refill gems at health below and at 40%; consume all six blocks. **Expected:** No wall crossing or unsafe emergence; visible reachable pickups; refill does not stack, qualifying heal is 15% of max, and the sixth block prevents damage.

8. **Snake achievements** → Use separate fresh attempts for no-gem victory and first Phase 2 pickup. Hit during EXPOSED (including lethal hit), then compare poison windup/firing and blocked hits. **Expected:** Only the correct three challenge conditions unlock; no-gem attempt requires living player at defeat; later attempts do not inherit prior pickup/hit state.

9. **Dragon and Sleipnir** → Check both phases, moving/attack animations, wall interactions, skill cleanup, Sleipnir dust and each defeat achievement. **Expected:** Skills match phase plans, cancelled/owned effects clear on death, and one matching boss kill is reported.

10. **Final Boss Stage 1** → Run both summon waves and the full break. Dodge/stay in petrification warnings. Use separate attempts for no hit, blocked hit, pre-fired projectile and damage over time during the break. **Expected:** Eight then sixteen summons; full 7-second break; 0.5-second petrification warning; only an uninterrupted qualifying break unlocks the achievement.

11. **Final Boss Stage 2** → Collect reserves, hold/release J, fire at walls/cover/boss, exhaust reserves and complete the stage. Compare fireball avoidance with shielded contact. **Expected:** Four accepted 0.25 impacts remove 1 HP; normal attacks are blocked; an actual ice hit unlocks its challenge; any boss-fireball hit invalidates fireproof; phase exit clears input/hints/resources.

12. **Final Boss Stage 3 achievements** → Take ice hits in three separate consecutive volleys; repeat with a missed volley and multiple hits in one volley. Compare sword/dagger with ranged hits; trigger a statue evade teleport. **Expected:** One streak count per volley, miss resets, qualifying melee and first successful statue teleport unlock only their matching achievements.

13. **Statues, tornadoes and ending** → Observe five statues, wall/spacing behaviour, ground shockwaves and tornado contact including overlap/jumping; defeat the last statue. **Expected:** At most four tornadoes, one shared damage clock; jumping avoids ground shockwaves but does not avoid tornado contact; hazards/locks clear and peaceful Grandpa completes the room.

14. **Ordinary-drop magnetic pickup** → Use short E, a full 1-second hold, release during flight, then create new drops and hold again; test room exit/death and nearby boss-specific pickups. **Expected:** Short interaction and completed hold do not both trigger; travelling drops keep moving, new drops need a new hold, rewards are not duplicated, and boss ice/gems retain separate collection.

15. **Cleanup and repeated attempts** → Leave/re-enter rooms, die during warnings, and dispose encounters while projectiles/effects/spawns are pending. **Expected:** No lingering UI, damage, timers, frozen controls or duplicate rewards; a fresh encounter starts with fresh attempt state.

Related feature documentation: [Enemies](Enemies) · [Enemy AI and Navigation](Enemy-AI-and-Navigation) · [Enemy Stat Display](Enemy-Stat-Display) · [Final Boss: Grandpa](Final-Boss-Grandpa).
