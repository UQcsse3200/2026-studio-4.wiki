# Team 4 Rooms and Dungeons Test Plan

## Overview

This test plan covers the Team 4 branches. Testing is divided into automated unit tests and manual gameplay tests.

# Automated Unit Test Plan

## Final-Boss Textures and Attic Hub — `finalBossRoomTextureRedesign`

### `RoomFactoryTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `getTileSet_dungeonOne_returnsDungeon1Tileset` | Resolve Dungeon One's texture sheet. | Returns `DUNGEON1_TILESET`. |
| `getTileSet_dungeonTwo_returnsDungeon2Tileset` | Resolve Dungeon Two's texture sheet. | Returns `DUNGEON2_TILESET`. |
| `getTileSet_dungeonThree_returnsDungeon3Tileset` | Resolve Dungeon Three's texture sheet. | Returns `DUNGEON3_TILESET`. |
| `getTileSet_dungeonFour_returnsDungeon4Tileset` | Resolve Dungeon Four's texture sheet. | Returns `DUNGEON4_TILESET`. |
| `getTileSet_finalDungeon_returnsDungeon5Tileset` | Resolve the final dungeon's texture sheet. | Returns `DUNGEON5_TILESET`. |
| `getTileSet_nullDungeonId_returnsDefaultTileset` | Supply a null dungeon ID. | Returns `DEFAULT_TILESET`. |
| `getTileSet_unknownDungeonId_returnsDefaultTileset` | Supply an unknown dungeon ID. | Returns `DEFAULT_TILESET`. |

These tests check sheet selection, not the appearance of the redesigned `tileSet5.png`.

The branch also incorporates the attic starting-room redesign. Run the following suites present in that branch snapshot.

### `AtticPropTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `everySheetExistsAndIsTileAligned` | Read every attic sprite sheet. | Each sheet exists, decodes and has dimensions divisible by the tile size. |
| `everyPropRectangleIsInsideItsSheetAndNotBlank` | Inspect every prop's source rectangle. | Rectangles stay within their sheets and contain at least one opaque pixel. |
| `tomesGlowAndRugsLieFlat` | Inspect glow and collision metadata. | Only tomes have catalogue glow colours; floor coverings are not solid. |
| `stretchableTableUsesRequestedLength` | Request default, extended and very short table lengths. | The reading table stretches with intact end caps; fixed-size props ignore length. |
| `unknownNamesAreReportedClearly` | Resolve valid, unknown and null prop names. | Valid names resolve; invalid names throw, with the unknown name included in its error. |

### `AtticRoomConfigTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `selectionRoomIsADarkAttic` | Load the configured starting room. | It uses the attic tileset, contains props and has grid dimensions matching its declared size. |
| `floorIsEnclosedByWalls` | Inspect neighbours of each floor tile. | Every cardinal neighbour is floor or wall, rather than void. |
| `everyPropResolvesAndStandsOnFloor` | Resolve each configured prop and inspect its anchor tile. | Every prop name is valid and its anchor stands on floor. |
| `everyDungeonEntranceIsAGlowingTomeOnTheFloorPlan` | Inspect the five selection-room exits. | All expected exit IDs exist, use glowing tome sprites and have floor anchors. |
| `roomIsDarkButHasLights` | Inspect darkness and generated light sources. | Darkness lies between zero and one; light sources outnumber the five exits. |
| `playerArrivesOnOpenFloor` | Apply the existing `(x + 2, y - 2)` entry offset. | Every selection-room entry lands on a floor tile. |

Floor-anchor checks do not prove that complete furniture footprints or player collider bounds fit without overlap.

### `AtticTerrainTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `classifiesCharacters` | Classify wall, window, floor and void characters. | Each supplied character has the expected floor/wall classification. |
| `wallFacesTheFloorItBorders` | Inspect four wall faces beside floor. | Bottom, top, left and right wall pieces face the adjacent floor. |
| `cornersOnlyTouchFloorDiagonally` | Inspect the four outer corners. | Each receives the matching corner piece. |
| `wallAwayFromFloorHasNoPiece` | Inspect a wall surrounded by other walls. | No visible wall piece is selected. |
| `floorBlocksStayInsideTheFloorSheet` | Resolve each supported floor block. | Its rectangle remains inside the floor sheet. |

### `PropRenderComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `bookOnATableDrawsAfterTheTableAndItsGlow` | Compare table, glow and elevated book draw order. | The table draws first, then the glow, then the book. |
| `elevatedPropStillDrawsBehindSomethingInFrontOfTheTable` | Compare an elevated book with a player in front. | The book remains behind the player. |
| `rugsAlwaysDrawFirst` | Compare a rug with an ordinary distant prop. | The rug uses `FLOOR_Z` and draws first. |
| `glowPulsesWithinItsRange` | Sample glow alpha over time. | Alpha remains within the asserted bounds and varies visibly. |

### `RoomLightingComponentTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `unlitRoomIsUniformlyDark` | Sample an unlit room at different positions. | Shade is uniform and matches the configured darkness within band tolerance. |
| `lightIsBrightestAtItsCentreAndFadesOut` | Sample the centre, edge and outside of a light. | The centre has no shade; shade increases with distance and returns to ambient outside. |
| `shadeIsSteppedIntoBands` | Sample shade along a light's radius. | Values align with the configured shade bands. |
| `overlappingLightsBrightenMoreThanEitherAlone` | Compare overlapping lights with a single light. | Their overlap is brighter than the tested single-light case. |
| `flamesFlickerButSteadyLightsDoNot` | Sample steady and candle intensities over time. | Steady intensity stays at one; candle intensity varies within the asserted limits. |

## Room Unit-Test Coverage — `room-unit-tests`

### `RoomSelectorTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldRegisterPlayerAndRoomOnStart` | Start using a mocked loader. | The starting room/spawn are requested and both player and room are registered. |
| `shouldAttachRoomClearListenersWhenSwitching` | Set a new room. | The room-clear service attaches listeners to it. |
| `shouldDisposeOldRoomWhenSwitching` | Replace an existing room. | The old room is disposed. |
| `shouldRegisterNewRoomWhenSwitching` | Replace an existing room. | The new room is registered with the entity service. |
| `shouldNotifyRoomOfItsCreation` | Set a room with a real event handler. | `RoomCreated` receives the player entity. |
| `shouldThrowOnSwitchingToSameRoom` | Set the current room entity again. | Throws `IllegalArgumentException`. |
| `shouldNotifyRoomSwitchEvent` | Switch between configured rooms. | `ROOM_SWITCHED_EVENT` receives the correct old and new configurations. |
| `switchRoomShouldSchedule` | Request a transition through an exit. | Work is submitted to the entity service and invokes the exit-based setter when run. |
| `shouldResetCameraOnSettingANewRoom` | Set a new room. | Its following-camera component receives the camera and player target. |
| `shouldMovePlayerToSpawn` | Supply a mocked tile-to-world conversion. | The player moves to the returned world position. |
| `shouldMovePlayerToExit` | Set a room through an exit. | The loader supplies the destination room/spawn and the player moves to the converted position. |

The scheduling test executes the queued callback through a mock. It does not simulate a locked Box2D world or establish the absence of transition-time physics errors.

### `RoomLoaderTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldValidateWorldOnContructor` | Construct a loader with a mocked configuration. | `validate()` is called. The test name retains the existing spelling. |
| `shouldLandATeleportAtTheNamedEntryPoint` | Request the yard's named gate entry. | Returns the configured tile position `(7, 9)`. |
| `shouldRefuseATeleportToAnUnknownEntryPoint` | Request a missing entry ID. | Throws `IllegalArgumentException`. |
| `shouldRefuseATeleportToAnUnknownRoom` | Request an entry in a missing room. | Throws `IllegalArgumentException`. |
| `shouldBuildTrainingGroundsWithTheTrainingFactory` | Load a room marked as training grounds. | Uses `createTrainingRoom`, not the ordinary factory. |
| `shouldBuildEveryOtherRoomWithTheUsualFactory` | Load an ordinary room as cleared. | Uses the ordinary factory with the supplied cleared flag. |
| `shouldChooseTheFactoryForTheStartingRoomToo` | Load the configured ordinary starting room. | Returns the room produced by the ordinary factory. |

### `RoomClearServiceTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `isRoomCleared` | Emit a room-clear event and query matching, different and differently cased IDs. | Only the exact cleared ID is recognised. |
| `isDungeonCleared` | Repeat for a dungeon-clear event. | Only the exact cleared dungeon ID is recognised. |
| `isDungeonClearedCount4` | Emit clear events for four different dungeons. | The count progresses from two to four and earlier dungeons remain cleared. |

## Dungeon Layouts and Tooling — `team4/dungeon-redesign`

### `SnakeBurrowRoomTraversalTest`

This existing integration suite was adapted to the redesigned `dungeonTwoEnd` geometry. It constructs the configured room's wall fixtures and checks snake traversal; it is not coverage for every redesigned room.

| Test | Purpose | Expected Result |
|---|---|---|
| `centralOpeningAllowsTravelInBothDirectionsAcrossEveryWallBand` | Traverse the central opening in both directions. | The snake-sized ground route is clear across all wall bands. |
| `everyHorizontalLaneFitsSnakeAndConnectsBothSidesOfTheRoom` | Check seven horizontal lanes, including outer lanes. | Each supports travel in both directions without intersecting walls. |
| `configuredSpawnConnectsToBothLanesAndBothExitApproaches` | Follow routes from the configured spawn through the central lane to door/shelf approaches. | Every checked route segment is clear in both directions. |
| `stageOneControllerFollowsPlayerAcrossTheOpeningAndBack`; `stageTwoControllerFollowsPlayerAcrossTheOpeningAndBack` | Move the player across the opening in both boss stages. | The controller follows through the opening and returns without crossing walls. |
| `stageOneControllerDetoursLeftAroundLongRightWallAndReturns`; `stageTwoControllerDetoursLeftAroundLongRightWallAndReturns` | Block the direct approach with the right wall. | Both stage controllers detour left and complete the return route. |
| `stageOneControllerDetoursRightAroundLongLeftWallAndReturns`; `stageTwoControllerDetoursRightAroundLongLeftWallAndReturns` | Block the direct approach with the left wall. | Both stage controllers detour right and complete the return route. |
| `controllerUpdatesItsDetourWhenPlayerMovesBehindTheWall` | Move the target after the snake starts a detour. | The controller updates its route and reaches the moved target. |

### `RoomManagerTest` — historical branch regression

| Test | Purpose | Expected Result |
|---|---|---|
| `shouldFollowPairedDoorsAndRememberClearedRooms` | Travel between `dungeonOneEntrance` and `dungeonOneSide` and return. | Transitions are deferred, old rooms are disposed and cleared status is retained. The updated mocked return position is `(54, 50)`. |
| `shouldScaleRoomOnStart` | Start the room through the lightweight constructor. | The enemy manager receives `scale(0)`. |

`savefile2` removes the obsolete `RoomManager` and its tests. On an integrated revision, use `RoomSelectorTest`, `RoomLoaderTest` and manual paired-door checks instead of expecting this historical class to remain available. The Python layout/connection renderers have no dedicated automated tests in the redesign branch.

## Room Debug Commands — `goto-cmd`

No dedicated command tests were added by the feature commits. `RoomSelectorTest` provides ordinary transition regression coverage, but does not directly exercise `RoomCommand.action()`, `debugGotoRoom()`, `debugFinalBossStage()` or `getAnyVaidSpawn()`. Use the manual command matrix below.

## Save and Resume — `savefile2`

### `RunSaveAdapterTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `captureIncludesRoomPositionAndRunTimerData` | Capture a player at `(12.5, 8.25)` with saved run/dungeon time. | The room ID, exact position, 95-second run time and dungeon time entries are captured. |
| `restorePlayerRestoresPlayerStatsAndRunTimerData` | Restore saved gold, health and timer values. | Gold becomes 84, health 45, run time 80 seconds and Dungeon One time 55 seconds. |

### `RunSaveStateTest`

| Test | Purpose | Expected Result |
|---|---|---|
| `storesAndReturnsCurrentRoomId` | Set a room ID. | Reading returns that ID. |
| `returnsTheMostRecentlySetRoomId` | Set two room IDs successively. | Reading returns the second ID. |
| `throwsWhenNoCurrentRoomHasBeenSet` | Read immediately after reset. | Throws `IllegalStateException`. |
| `resetClearsTheCurrentRoomId` | Set an ID, reset, then read. | Throws `IllegalStateException`. |

### Room restoration additions

| Test | Purpose | Expected Result |
|---|---|---|
| `RoomClearServiceTest.shouldRestoreState` | Restore three room IDs and two dungeon IDs into a fresh service. | Restored membership matches the supplied collections, dungeon count is two and an unrelated room remains uncleared. |
| `RoomSelectorTest.startAtShouldMovePlayerToGivenPosition` | Start at saved world coordinates `(20, 10)`. | The player is explicitly positioned at those world coordinates. |
| `RoomSelectorTest.startAtShouldRegisterPlayerAndRoom` | Start at a saved room ID. | The requested room is loaded and both room and player are registered. |

The `startAt` tests accept any cleared boolean; they do not assert that the saved clear flag reaches the factory. `shouldRestoreState` does not test replacement of nonempty state or null collections.

### Save-format and equipment regression coverage

| Existing test | Purpose | Expected Result |
|---|---|---|
| `GameSaveDataTest.saveDataStoresProgress` | Populate the updated save object. | Version is 2; assigned resume coordinates, time, gold and inventory values are retained. |
| `GameSaveMapperTest.jsonRoundTripPreservesAchievementsAlongsideEquipmentAndStock` | Serialise and restore achievements and equipment. | Unlocked/progress state, equipment and stock survive the round trip. |
| `GameSaveMapperTest.jsonRoundTripPreservesSlotOrderEmptyPositionsAndBackpackStock` | Round-trip a partly empty consumable hotbar. | Slot order, empty slots and backpack quantities are retained. |
| `GameSaveMapperTest.jsonRoundTripPreservesIndividualDuplicateCharmStatesAndEffects` | Round-trip duplicate charms with different equipped states. | Individual states and resulting attack effects are retained. |
| `GameSaveMapperTest.legacyJsonWithoutEquipmentFieldsKeepsOriginalRestoration` | Read version-2 data omitting optional equipment fields. | Existing fallback equipment restoration still works. This is not version-1 save migration. |
| `GameSaveMapperTest.explicitEmptySlotsAndUnequippedCharmsStayEmptyAndUnequipped` | Restore explicit empty slots and an unequipped charm. | Empty/unequipped states remain and no unwanted attack bonus is applied. |
| `GameSaveMapperTest.invalidSlotAssignmentsAreRejectedBeforeChangingThePlayer` | Supply duplicate, unowned or incorrectly sized slot assignments. | Restoration throws before the asserted gold mutation. |
| `GameSaveMapperTest.charmStateMustMatchEveryOwnedOccurrence` | Supply mismatched or null charm states. | Restoration throws `IllegalArgumentException`. |
| `LoadGameScreenTest.savedSlotCanBeLoaded` | Save and load a slot with resume data. | The test's stored save fields are returned correctly. It does not drive the load-screen UI. |

## Final-Boss Access — `task/final-boss-room`

The branch registers `RoomClearService` through `ServiceLocator`, blocks `dungeonFiveShelf` until the dungeon-clear count reaches four, adds the matching prompt and introduces `room unlock_final`. Its enemy-manager test changes provide the required service fixture; they do not directly test the final-door lock. Run `EnemyManagerComponentTest` as regression coverage and use the manual lock/unlock checks below.

## Room-Management Refactor — `team4/refactor-RoomManager`

The refactor separates room construction/loading, active-room transitions and cleared-state tracking into `RoomFactory`, `RoomLoader`, `RoomSelector` and `RoomClearService`. It also reconnects NPC interaction, room scaling, room-clear notifications and room-switch events. A later attempted instance-service conversion was reverted on this branch; the subsequent `task/final-boss-room` branch supplies the service-locator instance used by newer tests.

Use the `room-unit-tests` suites above for the replacement classes on an integrated revision. Run the available `EnemyManagerComponentTest` and `FriendlyNpcManagerComponentTest` as supporting regression suites. The older adapted `RoomManagerTest` covers the transitional implementation and is removed by `savefile2`.

# Manual Gameplay Test Plan

Use a revision containing all seven branches for combined-feature checks. Record the tested commit, steps, actual result and pass/fail after execution. Use disposable saves/configuration copies for edited-data cases. Debug jumps help reach rooms but do not replace normal progression.

## Final-Boss Textures and Attic Hub

| Test | Steps | Expected Result |
|---|---|---|
| Final-arena textures | Enter `finalBossRoom` and inspect floors, perimeter, corners and props. | The revised fifth tileset loads with consistent alignment, readable contrast and no missing or incorrectly sliced tiles. |
| Other dungeon themes | Visit each regular dungeon and compare its theme before/after entering the final arena. | Each keeps its configured tileset; final-arena textures do not leak into other rooms. |
| Attic starting room | Start a fresh run and inspect `selection`. | The 40-by-24 configured attic, furniture, reading table and tutorial guide appear without clipping or blocked essential routes. |
| Five dungeon tomes | Approach each tome on the reading table, then move away. | The correct nearby prompt appears and disappears; regular tomes glow and their destinations match configuration. |
| Final-tome glow | Inspect the final tome with fewer than four dungeons cleared, then after all four. | Its halo stays off while locked and turns on when final-dungeon access unlocks. |
| Interaction range | Approach tomes/doors and the tutorial guide from several directions, pressing E inside and outside range. | Exit interactions use the reduced 0.5-world-unit range; the tutorial guide uses its configured 0.8 range. Prompts agree with usable distance. |
| Furniture collision and draw order | Walk behind/in front of the table, shelves and rugs; inspect elevated tomes. | Solid furniture blocks appropriately, rugs remain walkable, and table/glow/book/player layering is coherent. |
| Lighting | Observe candles, stove and tome lights; resize the window and leave/re-enter the attic. | Darkness and light falloff remain readable, flames flicker, glows pulse and no stale lighting overlays appear in other rooms. |
| Relocated NPCs | Visit the entrance and middle rooms of all four regular dungeons. | Hecate appears in each entrance and the merchant in each middle room, on reachable floor. Neither remains incorrectly duplicated in the attic. |
| NPC services and dialogue | Use Hecate, purchase from the merchant and talk to the tutorial guide. | Existing services work; guide dialogue refers to books and no longer implies that the merchant is beside the guide. |
| Hub route regression | Walk from spawn to every tome and return from each completed dungeon. | Removed crate clutter does not block travel; arrivals avoid furniture, walls and accidental immediate re-entry. |

## Dungeon Layouts and Tooling

| Test | Steps | Expected Result |
|---|---|---|
| Full room traversal | Explore Entrance, Side, Middle, Antechamber and End rooms in each of the four regular dungeons. | All configured rooms and intended routes are reachable; enemies and required exits are accessible. |
| Alternate routes | In Dungeon One, traverse the Side/Antechamber/Middle loop; in Two/Three, reach End through Antechamber; in Four, try both Middle and Antechamber routes to End. | Connections follow `rooms.json`; return doors lead to the corresponding room without dead ends. |
| Paired-door arrivals | Use every configured paired door in both directions. | The player arrives inside the destination, outside walls/props and clear of immediate retriggering. |
| Revised side room | Explore `dungeonOneSide`, fight every enemy and use both exits. | The revised layout and enemy positions leave combat space and reachable exits. |
| Wall and void boundaries | Move along walls and corners; dash or take knockback near boundaries. | The player stays in accessible space without clipping through walls or becoming trapped. |
| Enemy and trap placement | Fight through each room and approach burn/freeze traps and obstacles. | Spawns are on usable terrain; traps and obstacles do not make progression impossible. |
| Snake arena | Fight both snake stages, moving across the central opening and behind both long walls. | The snake can detour, follow target changes and reach both sides without crossing walls or getting stuck. |
| Other boss arenas | Complete each regular boss encounter and use the return shelf. | Arena geometry supports attacks/movement, dungeon completion is recorded and the return reaches selection safely. |
| Layout renderer | Run `python tools/render_dungeon_layouts.py` with Pillow installed. | Generates `source/core/build/reports/tactical-layouts.png` with four dungeon rows, room labels, terrain, spawns, traps, exits and arrival markers. |
| Connection renderer | Run `python tools/render_dungeon_graphs.py` and compare with configuration. | Generates `source/core/build/reports/dungeon-graphs.png`; reciprocal/one-way links, entrance/boss colours and exclusions match configuration. |
| Tool path overrides | Run each script from another directory using its absolute script path; repeat with explicit `--config` and `--output` paths. | Defaults resolve relative to the script; explicit paths resolve from the current directory and outputs go to the requested location. |

The renderers omit the hub and separate final dungeon. Their schematics do not prove collider clearance or gameplay reachability.

## Room Debug Commands

| Test | Steps | Expected Result |
|---|---|---|
| Valid room jump | Enter `room goto dungeonOneEntrance`, then `room goto selection`. | Each command queues a transition, loads the requested room and updates camera/HUD state. |
| Invalid room | Enter `room goto doesNotExist`. | Returns failure and leaves the current room unchanged. |
| Missing/unknown arguments | Enter `room`, `room goto`, `room fb_stage` and `room unknown`. | Each returns failure without an exception or transition. |
| Entry-point preference | Jump to a configured room with both entry points and exits. | Uses the first entry point before applying normal player-spawn conversion. |
| Exit fallback | In a disposable config, provide a room with no entry points but a valid exit. | Uses the first exit position before normal player-spawn conversion. |
| Last-resort fallback | In a disposable config, provide a room with neither entries nor exits. | Uses tile `(10, 10)` before the selector's `(2, -2)` adjustment. Check walkability separately; the fallback does not validate it. |
| Final-boss stage jump | From outside the arena, run `room fb_stage 1`, `room fb_stage 2` and `room fb_stage 3` separately. | Loads a fresh final-boss room and starts the requested stage after the scheduled switch. |
| Stage jump inside arena | While in `finalBossRoom`, repeat a valid stage command. | Rebuilds the arena and starts the requested stage without leaving old hazards or duplicate bosses. |
| Invalid stages | Enter `room fb_stage 0`, `room fb_stage 4` and `room fb_stage invalid`. | Returns failure without switching rooms or changing the current encounter. |
| Clear regression | Enter an ordinary combat room and run `room clear`. | Enemies clear and normal room-clear/unlock behaviour occurs. |
| Repeated transitions | Jump repeatedly between rooms while enemies/projectiles are active. | Old entities clean up; no duplicate room entities, stale camera targets or physics-disposal crashes remain. |

`debugGotoRoom()` constructs its destination with `cleared=false`, so it can rebuild combat even in a previously cleared room. Test saved clear-state revisits through ordinary doors. The stage-command comment still says it only works outside the arena, but the branch's final change removes that restriction.

## Save and Resume

| Test | Steps | Expected Result |
|---|---|---|
| Exact-position resume | Move away from a room entry, note position and room, save/exit and load that slot. | Resumes in the saved room at the saved world position, rather than an entry-point or tile-offset position. |
| Current-room tracking | Change rooms several times before saving; load again. | Resumes in the last active room. A new run does not inherit a stale room ID. |
| Health restoration | Save with reduced positive health; load normally. | Restores saved health, clamped to the restored maximum health. |
| Checkpoint-mode health | Exercise the supported death/checkpoint load flow. | Restores maximum health through the checkpoint flag. This branch does not retain the old checkpoint-location data structure. |
| Inventory and equipment | Save with gold, consumables in selected slots, empty slots, duplicate charms and weapon upgrades. | Stock, slot ordering, equipped states, selected weapon and upgrades are restored consistently. |
| Achievement restoration | Save with partial and unlocked achievements; restart and load. | Progress and unlocked state return without duplicate unlock notifications or effects. |
| Timer restoration | Spend time in multiple dungeons, save/exit and load. | Run and per-dungeon times continue from saved totals, excluding time spent outside gameplay. |
| Cleared-room persistence | Clear a combat room, save, restart and load; revisit through a normal door. | Cleared enemies do not respawn and ordinary exits remain usable. |
| Uncleared-room resume | Save in a room with surviving enemies, then load. | Resumes safely in the uncleared room. Record that enemies are reconstructed; individual enemy health/positions are not stored by these changes. |
| Dungeon-clear persistence | Finish two regular dungeons, save and load, then finish the remaining two. | The initial two remain counted; completing the remaining two unlocks final-dungeon access. |
| New-run isolation | After loading a progressed run, start a fresh run in another slot. | Room/dungeon clears, saved location and timers do not leak into the new run. |
| Save-slot selection | Start new runs with an empty slot available, then with all slots occupied, using disposable slots. | Chooses the first empty slot; when all are occupied, the implemented fallback is slot 1. |
| Load-screen details | Save in different rooms and inspect the load menu at supported resolutions. | Displays the saved last location and correct slot details without clipping. |
| Unsupported/incomplete save | Try copies with version 1, missing player data, missing resume position or null resume room ID. | Load screen treats them as invalid/unloadable without crashing. Version-1 migration is not implemented here. |
| Repeated save/load | Resume, change rooms/equipment, save to the active slot and load again. | The latest location, state and progression replace the previous values consistently. |

## Final-Boss Access

| Test | Steps | Expected Result |
|---|---|---|
| Initially locked | Start a fresh run, approach the final tome and press E. | Remains in selection and displays `Clear all other dungeons before attempting.` |
| Partial completion | Repeat after one, two and three distinct regular dungeons are cleared. | The final tome remains locked; prompt and interaction agree. |
| Room clear versus dungeon clear | Clear ordinary rooms without completing all four bosses. | Room completion alone does not unlock final access. |
| All four complete | Complete Dungeons One through Four naturally, then use the final tome. | Access unlocks and loads `finalBossRoom`. |
| Duplicate dungeon completion | Revisit an already completed dungeon and trigger completion again. | Its ID is counted once; repeated completion does not substitute for another dungeon. |
| Debug unlock | In a disposable run, enter `room unlock_final` and use the final tome; repeat the command. | Marks the four regular dungeon IDs cleared and allows entry; repeating does not inflate the count. |
| Persisted unlock | Save after natural completion of all four dungeons, restart and load. | Final access and tome glow remain unlocked from restored dungeon-clear state. |

The implementation gates on the number of distinct cleared dungeon IDs being at least four. It does not explicitly validate that those IDs are exactly the four regular dungeons. Debug travel bypasses the ordinary selection-room gate.

## Room-Management Refactor

| Test | Steps | Expected Result |
|---|---|---|
| Initial lifecycle | Start gameplay, leave for the menu and begin another run. | One active player/room exists; services initialise for the new run without stale listeners. |
| Transition lifecycle | Travel through paired doors while enemies and effects are active. | Room replacement occurs safely, disposes the old room and registers the new room once. |
| Camera and room-switch consumers | Traverse rooms with different dimensions. Observe camera bounds, minimap, timer, music and achievements where present. | Each follows the new room; no old bounds, duplicate notifications or stale room state persist. |
| Room-clear notification | Kill the last enemy in an ordinary combat room; leave and revisit. | Clear notification appears appropriately and cleared status is remembered. |
| Initially empty room | Enter a room configured without enemies. | Exits remain usable without an inappropriate fresh combat-clear notification. |
| Enemy scaling | Compare the same enemy type before and after completing regular dungeons. | Enemy scaling follows the tracked dungeon-clear count and is not applied twice during reconstruction. |
| NPC and item interaction | Talk to NPCs, use training teleport/return, and press E beside a drop near a door. | NPC/teleport flows remain usable; picking up an in-range item does not also trigger a door transition. |

# Areas Not Covered by Automated Tests

- Final texture readability, sprite seams, furniture footprints, full lighting rendering and relocated NPC accessibility require visual/gameplay checks. Attic tests inspect metadata, anchors, shade calculations and draw-order values rather than complete rendered frames.
- The seven tileset-selection tests do not verify actual fifth-sheet artwork or texture loading through a real renderer.
- The redesigned JSON layouts lack comprehensive automated reachability checks for every room, spawn, trap and paired door. Snake traversal covers its specific arena; layout/graph PNGs are inspection aids.
- The historical `RoomManagerTest` is removed by `savefile2`; passing it on an earlier branch would not establish correctness of the replacement architecture.
- Dedicated tests are absent for command parsing, debug arrival fallbacks, in-arena stage rebuilding and `unlock_final`. Ordinary transition mocks do not simulate real Box2D scheduling/disposal.
- No dedicated gate tests were added by `task/final-boss-room` for zero/three/four dungeon clears, duplicate clears, prompts or tome-glow integration.
- The save additions test room-state restoration and position assignment separately. They do not establish a complete disk-to-screen round trip containing clear state, correct cleared factory flags, restored unlocks and subsequent normal revisits.
- `RoomClearServiceTest.shouldRestoreState` does not cover null input, replacement of existing state, duplicate IDs or independence of returned collections.
- Save-slot allocation/full-slot fallback, unsupported version handling, load-screen rendering, health clamping/checkpoint mode and new-run isolation need dedicated coverage or the manual checks above. Existing optional-equipment compatibility tests do not prove version-1 support.
- The changed save data does not preserve an in-progress final-boss phase, individual enemy health/positions or transient projectiles; do not assume exact encounter restoration from player-position tests.
- No pass/fail result, team review or manual gameplay execution is claimed by this document.

# AI Declaration

This plan was generated with LLM assistance (Codex), using the supplied example, the seven locally available branch histories, test assertions and related game code. Team review and execution results should be recorded after they occur.
