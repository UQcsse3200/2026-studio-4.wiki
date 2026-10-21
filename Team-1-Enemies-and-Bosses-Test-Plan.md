Testing is divided into automated unit tests and manual gameplay tests.

This plan covers Team 1 enemies, minibosses, the Final Boss and ordinary-drop magnetic pickup. Shared systems are checked where they interact with these features.

**Tested revision:** [88c3393](https://github.com/UQcsse3200/2026-studio-4/tree/88c3393741c72d66a030e25bff6c05f63a2e7014), merged into `main` through [PR #388](https://github.com/UQcsse3200/2026-studio-4/pull/388). Reports generated on 21 October 2026.

# Automated Unit Testing

Run from the repository root with JDK 21:

```bash
cd source
./gradlew :core:clean spotlessCheck :core:test :core:jacocoTestReport --console=plain
```

On Windows, use `.\gradlew.bat` in place of `./gradlew`.

## Files

The main test files are listed below. They are under [source/core/src/test/com/csse3200/game](https://github.com/UQcsse3200/2026-studio-4/tree/88c3393741c72d66a030e25bff6c05f63a2e7014/source/core/src/test/com/csse3200/game).

- **EnemyDeathComponentTest.java / EnemyAnimationDisposalTest.java / SplitComponentTest.java / EnemyManagerComponentTest.java**: Death animation/disposal, one split into two children, no recursive split and room tracking.
- **GroundChaseTaskTest.java / ObstacleNavigationTest.java / LungeAttackTaskTest.java / MedusaHitRecoveryComponentTest.java**: Collider clearance, pursuit recovery, attack cancellation and Medusa recovery.
- **MinotaurCombatIntegrationTest.java / MinotaurAnimationControllerTest.java / MinotaurAttackRenderComponentTest.java / MinotaurDashTrailComponentTest.java**: Attack timing, one-hit windows, directional rendering and dash feedback.
- **FlyingEnemyPatrolComponentTest.java / PatrolTaskTest.java / RangedAttackTaskTest.java / ProjectileMovementComponentTest.java / FloatingDemonProjectileFactoryTest.java**: Spawn-relative patrol, spread attacks, projectile resources, movement and wall checks.
- **EnemyStatDisplayTest.java / NPCFactoryTest.java / DragonPhaseComponentTest.java / CerberusStatusEffectsTest.java**: Component assembly, health/max-health updates, scaling/phase boundaries and shared status support.
- **SnakeBurrowNavigatorTest.java / SnakeBurrowWallCollisionTest.java / SnakeBurrowRoomTraversalTest.java / SnakeBurrowComponentTest.java / SnakePoisonVolleyComponentTest.java**: Underground routes, footprint collision, traversal with the enlarged Snake collider, phase timing, immunity and volleys.
- **SnakeBurrowDustAnchorTest.java / SnakeBurrowVisualComponentTest.java**: Dust alignment with the enlarged ground collider, particle clearance from walls and room boundaries, slow-frame collision checks and effect cleanup. PR #388 adds three anchor tests and three dust-boundary tests; the current report records 3/3 and 10/10 passing tests respectively.
- **SnakeShieldComponentTest.java / SnakeShieldPickupComponentTest.java / SnakeGemSpawnAreaTest.java**: Shield durability, refill/healing, visibility/bounds and safe gem placement.
- **CerberusTest.java / CerberusDeathComponentTest.java / CerberusPhaseComponentTest.java / CerberusProjectileComponentTest.java**: Three-head assembly, independent death, combined-health phases and projectile lifecycle.
- **DragonTest.java / DragonAttackCoordinatorComponentTest.java / DragonCloudDashMovementComponentTest.java / DragonStormZoneComponentTest.java / ThunderOrbHitComponentTest.java**: Phase plans, obstacle-safe dash, delayed zones and single-hit projectile behaviour.
- **SleipnirEnemyTest.java / OneAttackTest.java / EarthquakeAttackTest.java / StampedeTest.java**: Factory/task behaviour and the two combat phases.
- **FinalBossStageOneEntranceTest.java / FinalBossHealthProgressionTest.java / FinalBossPhaseControllerComponentTest.java / FinalBossPetrificationComponentTest.java / FinalBossGrandpaReturnTest.java**: Entrance, scripted health boundaries, phase protection, petrification and peaceful ending.
- **FinalBossStageTwoFireIntegrationTest.java / FinalBossStageTwoIceIntegrationTest.java / FinalBossStageTwoPlayerIceIntegrationTest.java / FinalBossStageTwoPickupIntegrationTest.java / FinalBossStageTwoIceInputTest.java**: Fire/walls, cover, fractional player ice damage, pickups and input cleanup.
- **FinalBossStageThreeVolleyTest.java / FinalBossStageThreeSlamTest.java / FinalBossStatueCollisionTest.java / FinalBossTornadoSpacingIntegrationTest.java / FinalBossTornadoDamageIntegrationTest.java**: Volley/strike timing, slams, statue walls, tornado spacing and shared damage.
- **FinalBossAchievementComponentTest.java**: Stage 1 break achievement, including hit tracking, cancelled attempts and repeated encounters.
- **RoomMagneticPickupComponentTest.java / MagneticPickupHintDisplayTest.java**: Hold-E activation, drop ownership/lifecycle and hint behaviour.

## Test results

The full local `:core:test` run at `88c3393` completed with **2,709 tests, 0 failures and 0 ignored tests** in **43.766 seconds**. This is the complete core test suite, including all teams' tests. The report's `test-commit.txt` records `88c3393741c72d66a030e25bff6c05f63a2e7014`.

The [Game Unit Tests run](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39582919577) and [Java Format run](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39582919695) also passed for the same commit.

**Screenshot 1 — Successful CI run after PR #388 was merged.**

![Successful CI run for main merge 88c3393](https://github.com/user-attachments/assets/2e1e00bf-9b8c-46d0-9497-d45224a2f8ad)

**Screenshot 2 — Local full-suite test summary: 2,709 tests passed.**

![Local test summary: 2709 tests, zero failures and zero ignored](https://github.com/user-attachments/assets/207a206d-f00a-4905-a6c0-91ea169e19cd)

**Screenshot 3 — Final Boss Stage 1 break achievement regression tests.** The local report records 16/16 passing tests in `FinalBossAchievementComponentTest`; the screenshot shows the matching [CI job](https://github.com/UQcsse3200/2026-studio-4/actions/runs/39582919577/job/119164658847).

![Final Boss Stage 1 break achievement tests in CI](https://github.com/user-attachments/assets/7000071c-c840-43a9-bd5b-916a4eef70d5)

**Screenshot 4 — Snake underground navigation regression tests.** All 13 tests in `SnakeBurrowNavigatorTest` passed, covering wall corners, the Snake's collision footprint, unreachable targets and route updates.

![Snake underground navigation tests in CI](https://github.com/user-attachments/assets/840a1772-1d61-46ed-8f02-86fab372229b)

## Test coverage

The following results come from the Gradle and JaCoCo reports generated by the same local full-suite run. Package names are relative to `com.csse3200.game`; coverage percentages match the JaCoCo HTML display.

| Package | Tests passed in the matching test package | Instruction coverage | Branch coverage |
| --- | ---: | ---: | ---: |
| `components.boss` | 454 | 79% | 62% |
| `components.miniboss.snake` | 185 | 97% | 82% |
| `components.miniboss.cerberus` | 81 | 76% | 67% |
| `components.miniboss.dragon` | 111 | 80% | 71% |
| `components.npc` | 34 | 88% | 70% |
| `components.tasks` | 100 | 95% | 83% |
| `ai.movement` | 9 | 93% | 81% |

These are selected enemy and boss packages. Factory, room, item and other integration tests are also included in the full suite above.

**Screenshot 5 — Final Boss coverage by class.**

![Final Boss JaCoCo coverage by class](https://github.com/user-attachments/assets/5e55095a-adc9-4b5c-a62a-b8ed009b59b2)

**Screenshot 6 — Final Boss package totals: 79% instruction coverage and 62% branch coverage.**

![Final Boss JaCoCo package coverage totals](https://github.com/user-attachments/assets/531a8891-d112-4695-a5ab-997ad6c1a101)

**Screenshot 7 — Snake package coverage: 97% instruction coverage and 82% branch coverage.** `SnakeBurrowVisualComponent` reaches 100% instruction coverage and 92% branch coverage, including the dust-boundary tests added in PR #388.

![Snake JaCoCo package coverage and class totals](https://github.com/user-attachments/assets/06b9e42c-e6a2-4e5c-b8f1-d74e20953927)

Achievement coverage remains partial: `FinalBossAchievementComponent` has 47% instruction and 15% branch coverage, while `SnakeAchievementComponent` has 59% and 28%. The dedicated Final Boss achievement tests cover the Stage 1 break challenge. The other six Final Boss achievement paths and the three Snake challenge conditions remain in the manual checks below.

Local report locations:

- Test report: `source/core/build/reports/tests/test/index.html`
- Coverage report: `source/core/build/reports/jacoco/test/html/index.html`
- Coverage counters: `source/core/build/reports/jacoco/test/jacocoTestReport.xml`

Historical coverage remains on the [Snake remake](Snake-Miniboss-Remake#testing-and-coverage) and [Final Boss remake](Final-Boss-Stage-2-Remake-and-Stage-3-Improvements#historical-measured-coverage-and-scope) pages under their original revisions.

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

1. **Regular enemy variants** → Visit all four dungeon themes, including the enemy placements updated in PR #388. Check that spawn points match `rooms.json` and remain on walkable ground. Check skin/animation/health bar, bomb fuse and dodge, parent death producing exactly two nonrecursive children, and non-splitting chase variants. **Expected:** Bomb damages only eligible overlap at fuse expiry; children are tracked; room clears after all tracked enemies die.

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

16. **Snake size, health and dust (PR #388)** → Start an unscaled Snake encounter, check its 250 maximum HP and enlarged sprite, then observe burrowing, movement and emergence beside walls and room edges in both phases. **Expected:** The enlarged collider can traverse the room; dust follows the ground contact point and stays outside walls and within the room; the warning centre and attack radius keep their combat behaviour.

Related feature documentation: [Enemies](Enemies) · [Enemy AI and Navigation](Enemy-AI-and-Navigation) · [Enemy Stat Display](Enemy-Stat-Display) · [Final Boss: Grandpa](Final-Boss-Grandpa).
