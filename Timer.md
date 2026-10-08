<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Timer System</h1>
<h2>Overview</h2>
<p>The timer system tracks how long a run has lasted and how long the player has spent in each dungeon. It feeds the HUD, achievements, the save file, and the load screen.</p>

Class | Package | Role
-- | -- | --
GameTime | services | Frame delta and time scale
RunTimer | services | Total run time and per-dungeon times
TimerDisplay | components.gamearea | HUD panel showing the times
RoomManager | components.rooms | Starts and stops dungeon timing as rooms change


<h2>Integration</h2>
<h3>RoomManager</h3>
<ul>
<li>The constructor registers every room's <code>dungeonId</code>.</li>
<li><code>create()</code> starts timing the starting room's dungeon.</li>
<li><code>switchToRoom(...)</code> calls <code>stopDungeon()</code> and then <code>startDungeon(...)</code> when the dungeon id changes.</li>
<li><code>completeDungeon()</code> passes <code>getDungeonTime()</code> to the achievement system as the clear time.</li>
</ul>
<h3>Saving and loading</h3>
<ul>
<li>On save, <code>playTimeSeconds</code> is set to <code>getTotalTime()</code> and <code>dungeonTimesSeconds</code> to <code>getDungeonTimes()</code>. That method includes the dungeon currently being timed, so no <code>stopDungeon()</code> call is needed first.</li>
<li>On load, <code>MainGameScreen</code> calls <code>restoreRun(playTimeSeconds, dungeonTimesSeconds)</code>.</li>
<li>The load screen shows play time as <code>MM:SS</code> and the per-dungeon times as a <code>|</code>-separated list. See <a href="https://claude.ai/chat/Save-System">Save System</a>.</li>
</ul>
<h2>UML diagrams</h2>
<h3>Class diagram</h3>
<pre><code class="language-mermaid">classDiagram
    direction LR

    class GameTime {
        -long startTime
        -float timeScale
        +setTimeScale(float)
        +getDeltaTime() float
        +getRawDeltaTime() float
        +getTime() long
        +getTimeSince(long) long
    }

    class RunTimer {
        -float totalTime
        -float dungeonTime
        -Map~String,Float~ dungeonTimes
        -String currentDungeonId
        -boolean runRunning
        -boolean dungeonRunning
        -boolean paused
        -float dungeonStartTotal
        -float dungeonSyncedTime
        -MAX_DELTA = 0.25f
        +startRun()
        +restoreRun(float, Map)
        +registerDungeon(String)
        +startDungeon(String)
        +stopDungeon()
        +stopRun()
        +update()
        +requestPause()
        +requestResume()
        +getTotalTime() float
        +getDungeonTime() float
        +getDungeonTimes() Map
        +getDungeonSyncedTime() float
        +getCurrentDungeonId() String
        +formatTime(float) String
        +formatTimeWithNoMilliSec(float) String
    }

    class TimerDisplay {
        -RunTimer runTimer
        -boolean visible
        -Label runTime
        -Label dungeonTime
        -Label dungeonCaption
        +create()
        +draw(SpriteBatch)
        +toggle()
        +dispose()
    }

    class ToggleInput["TimerDisplay.ToggleInput"] {
        +keyDown(int) boolean
    }

    class UIComponent
    class InputComponent

    class RoomManager {
        -RunTimer runTimer
        +create()
        -switchToRoom(RoomConfig, PositionConfig)
        -completeDungeon()
    }

    class MainGameScreen {
        -RunTimer runTimer
        +render(float)
        -saveRun()
    }

    class GameSaveData {
        +float playTimeSeconds
        +Map~String,Float~ dungeonTimesSeconds
    }

    class LoadGameScreen {
        -formatPlayTime(float) String
        -formatDungeonTimes(Map) String
    }

    class ServiceLocator {
        +getRunTimer() RunTimer
        +registerRunTimer(RunTimer)
    }

    RunTimer --&gt; GameTime : reads delta from
    TimerDisplay --|&gt; UIComponent
    ToggleInput --|&gt; InputComponent
    TimerDisplay *-- ToggleInput : toggled by
    ToggleInput --&gt; TimerDisplay : toggle()
    TimerDisplay ..&gt; RunTimer : reads times
    RoomManager ..&gt; RunTimer : start/stop dungeon
    MainGameScreen *-- RunTimer : creates and updates
    MainGameScreen ..&gt; GameSaveData : writes times on save
    MainGameScreen ..&gt; RunTimer : restoreRun on load
    LoadGameScreen ..&gt; GameSaveData : displays times
    ServiceLocator o-- RunTimer
    RoomManager ..&gt; ServiceLocator : getRunTimer()
    TimerDisplay ..&gt; ServiceLocator : getRunTimer()
</code></pre>
<h3>Sequence diagram: timer lifecycle</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant MGS as MainGameScreen
    participant RT as RunTimer
    participant GT as GameTime
    participant RM as RoomManager
    participant TD as TimerDisplay

    alt new game
        MGS-&gt;&gt;RT: startRun()
    else loaded save
        MGS-&gt;&gt;RT: restoreRun(playTimeSeconds, dungeonTimesSeconds)
    end
    MGS-&gt;&gt;RM: new RoomManager(...)
    RM-&gt;&gt;RT: registerDungeon(id) for each room
    MGS-&gt;&gt;RM: create()
    RM-&gt;&gt;RT: startDungeon(startRoom.dungeonId)

    loop every frame
        MGS-&gt;&gt;RM: update()
        MGS-&gt;&gt;RT: update()
        RT-&gt;&gt;GT: getDeltaTime()
        GT--&gt;&gt;RT: delta (clamped to 0.25s)
        TD-&gt;&gt;RT: getTotalTime() / getDungeonSyncedTime()
        TD-&gt;&gt;TD: refresh labels
    end

    Note over RM,RT: player changes room
    RM-&gt;&gt;RT: stopDungeon()
    RM-&gt;&gt;RT: startDungeon(newDungeonId)

    Note over MGS,RT: Save and exit
    MGS-&gt;&gt;RT: getTotalTime()
    MGS-&gt;&gt;RT: getDungeonTimes()
    MGS-&gt;&gt;MGS: write to GameSaveData
</code></pre>
<h3>State diagram: timer states</h3>
<pre><code class="language-mermaid">stateDiagram-v2
    [*] --&gt; Idle
    Idle --&gt; RunRunning : startRun() / restoreRun()
    RunRunning --&gt; DungeonRunning : startDungeon(id)
    DungeonRunning --&gt; DungeonRunning : startDungeon(other id), stops the old one first
    DungeonRunning --&gt; RunRunning : stopDungeon()
    RunRunning --&gt; Stopped : stopRun()
    DungeonRunning --&gt; Stopped : stopRun()
    Stopped --&gt; RunRunning : restoreRun()
</code></pre>
<h2>Known issues</h2>
<ol>
<li><strong>Two <code>GameTime</code> instances.</strong> <code>MainGameScreen</code> creates one for <code>RunTimer</code> and registers a second one with <code>ServiceLocator</code>. Anything that calls <code>setTimeScale</code> on the registered instance does not affect <code>RunTimer</code>. Delete the second <code>registerTimeSource(new GameTime())</code> call.</li>
<li><strong>Javadoc mismatches.</strong>
<ul>
<li><code>RunTimer.update()</code> says it uses scaled delta so that time scale pauses the timers, which only holds once issue 1 is fixed.</li>
<li><code>requestPause()</code> mentions per-owner requests, but it is a single boolean, so one <code>requestResume()</code> undoes any number of pauses.</li>
<li><code>TimerDisplay</code>'s class comment says the panel is upper-right and fades, but it is bottom-left and is simply shown or hidden.</li>
</ul>
</li>
<li><strong>No hours.</strong> Runs over 99 minutes show three-digit minutes.</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Timer System

## Overview
The timer system tracks how long a run has lasted and how long the player has spent in each dungeon. It feeds the HUD, achievements, the save file, and the load screen.

| Class | Package | Role |
|---|---|---|
| `GameTime` | `services` | Frame delta and time scale |
| `RunTimer` | `services` | Total run time and per-dungeon times |
| `TimerDisplay` | `components.gamearea` | HUD panel showing the times |
| `RoomManager` | `components.rooms` | Starts and stops dungeon timing as rooms change |

## GameTime
`GameTime` wraps libGDX's frame delta.

| Method | Returns |
|---|---|
| `getDeltaTime()` | Seconds since the last frame, multiplied by the time scale |
| `getRawDeltaTime()` | Seconds since the last frame, ignoring the time scale |
| `getTime()` | Milliseconds since this `GameTime` was created |
| `getTimeSince(lastTime)` | `getTime() - lastTime` |
| `setTimeScale(scale)` | `1.0` is normal speed and `0.0` stops time |

## RunTimer

### State
- **Run clock** (`totalTime`): seconds elapsed in the run.
- **Dungeon clock** (`dungeonTime`): seconds in the dungeon currently being timed.
- **Dungeon times** (`dungeonTimes`): a map of dungeon id to seconds, kept in insertion order.

### Lifecycle

| Method | Behaviour |
|---|---|
| `startRun()` | Resets everything and starts the run clock. Does nothing if the run is already running. |
| `registerDungeon(id)` | Adds the dungeon with 0 seconds so unvisited dungeons still show in the save list. Ignores null or blank ids. |
| `startDungeon(id)` | Stops any running dungeon, then continues from that dungeon's stored time. Does nothing if that dungeon is already running. |
| `stopDungeon()` | Stores the current dungeon's time and clears the current dungeon id. |
| `update()` | Called once per frame from `MainGameScreen.render()`. Adds the delta to the run clock and recalculates the dungeon clock. |
| `stopRun()` | Stops the run clock and the current dungeon. Called when the player dies. |
| `restoreRun(seconds, dungeonTimes)` | Loads saved times, then continues counting. Throws `IllegalArgumentException` for negative, NaN or infinite values, or for blank dungeon ids. |

### How dungeon time works
The dungeon clock is derived from the run clock rather than counted separately:

```
dungeonStartTotal = totalTime - savedDungeonTime   // set in startDungeon
dungeonTime       = totalTime - dungeonStartTotal  // set every update
```

So re-entering a dungeon continues from its previous time, and both clocks always advance together.

### Delta clamp
`update()` caps each frame's delta at `0.25f` seconds (`MAX_DELTA`). A long hitch, such as dragging the window, therefore adds at most a quarter of a second.

### Pausing
`requestPause()` sets a flag and `requestResume()` clears it. While paused, `update()` returns early and neither clock advances. Pausing is separate from `GameTime.setTimeScale`.

### Synced display time
`getDungeonSyncedTime()` returns the dungeon time aligned to the run clock's whole-second boundaries, so the run and dungeon labels tick over in the same frame.

### Formatting
- `formatTimeWithNoMilliSec(seconds)` returns `MM:SS`.
- `formatTime(seconds)` returns `MM:SS.hh`.

Minutes do not roll over into hours, so 100 minutes displays as `100:00`.

## TimerDisplay (HUD)
- It is a panel in the **bottom-left** corner of the screen, scaled to 0.9.
- It shows `RUN:` with the total time, and `DUNGEON` with the dungeon time.
- Outside a dungeon the dungeon row shows `--:--`. Inside one the caption becomes `DUNGEON: <n>`, using the mapping below.
- Initial visibility comes from `UserSettings.get().showTimer`.
- Pressing **T** (handled by `TimerDisplay.ToggleInput`) shows or hides the panel. The timers keep running while it is hidden, and the choice is not saved to settings.

| Dungeon id | Label |
|---|---|
| `dungeonOne` to `dungeonFour` | 1 to 4 |
| `finalDungeon` | END |
| anything else | empty |

## Integration

### RoomManager
- The constructor registers every room's `dungeonId`.
- `create()` starts timing the starting room's dungeon.
- `switchToRoom(...)` calls `stopDungeon()` and then `startDungeon(...)` when the dungeon id changes.
- `completeDungeon()` passes `getDungeonTime()` to the achievement system as the clear time.

### Saving and loading
- On save, `playTimeSeconds` is set to `getTotalTime()` and `dungeonTimesSeconds` to `getDungeonTimes()`. That method includes the dungeon currently being timed, so no `stopDungeon()` call is needed first.
- On load, `MainGameScreen` calls `restoreRun(playTimeSeconds, dungeonTimesSeconds)`.
- The load screen shows play time as `MM:SS` and the per-dungeon times as a `|`-separated list. See [[Save System](https://claude.ai/chat/Save-System)](Save-System).

## UML diagrams

### Class diagram

```mermaid
classDiagram
    direction LR

    class GameTime {
        -long startTime
        -float timeScale
        +setTimeScale(float)
        +getDeltaTime() float
        +getRawDeltaTime() float
        +getTime() long
        +getTimeSince(long) long
    }

    class RunTimer {
        -float totalTime
        -float dungeonTime
        -Map~String,Float~ dungeonTimes
        -String currentDungeonId
        -boolean runRunning
        -boolean dungeonRunning
        -boolean paused
        -float dungeonStartTotal
        -float dungeonSyncedTime
        -MAX_DELTA = 0.25f
        +startRun()
        +restoreRun(float, Map)
        +registerDungeon(String)
        +startDungeon(String)
        +stopDungeon()
        +stopRun()
        +update()
        +requestPause()
        +requestResume()
        +getTotalTime() float
        +getDungeonTime() float
        +getDungeonTimes() Map
        +getDungeonSyncedTime() float
        +getCurrentDungeonId() String
        +formatTime(float) String
        +formatTimeWithNoMilliSec(float) String
    }

    class TimerDisplay {
        -RunTimer runTimer
        -boolean visible
        -Label runTime
        -Label dungeonTime
        -Label dungeonCaption
        +create()
        +draw(SpriteBatch)
        +toggle()
        +dispose()
    }

    class ToggleInput["TimerDisplay.ToggleInput"] {
        +keyDown(int) boolean
    }

    class UIComponent
    class InputComponent

    class RoomManager {
        -RunTimer runTimer
        +create()
        -switchToRoom(RoomConfig, PositionConfig)
        -completeDungeon()
    }

    class MainGameScreen {
        -RunTimer runTimer
        +render(float)
        -saveRun()
    }

    class GameSaveData {
        +float playTimeSeconds
        +Map~String,Float~ dungeonTimesSeconds
    }

    class LoadGameScreen {
        -formatPlayTime(float) String
        -formatDungeonTimes(Map) String
    }

    class ServiceLocator {
        +getRunTimer() RunTimer
        +registerRunTimer(RunTimer)
    }

    RunTimer --> GameTime : reads delta from
    TimerDisplay --|> UIComponent
    ToggleInput --|> InputComponent
    TimerDisplay *-- ToggleInput : toggled by
    ToggleInput --> TimerDisplay : toggle()
    TimerDisplay ..> RunTimer : reads times
    RoomManager ..> RunTimer : start/stop dungeon
    MainGameScreen *-- RunTimer : creates and updates
    MainGameScreen ..> GameSaveData : writes times on save
    MainGameScreen ..> RunTimer : restoreRun on load
    LoadGameScreen ..> GameSaveData : displays times
    ServiceLocator o-- RunTimer
    RoomManager ..> ServiceLocator : getRunTimer()
    TimerDisplay ..> ServiceLocator : getRunTimer()
```

### Sequence diagram: timer lifecycle

```mermaid
sequenceDiagram
    participant MGS as MainGameScreen
    participant RT as RunTimer
    participant GT as GameTime
    participant RM as RoomManager
    participant TD as TimerDisplay

    alt new game
        MGS->>RT: startRun()
    else loaded save
        MGS->>RT: restoreRun(playTimeSeconds, dungeonTimesSeconds)
    end
    MGS->>RM: new RoomManager(...)
    RM->>RT: registerDungeon(id) for each room
    MGS->>RM: create()
    RM->>RT: startDungeon(startRoom.dungeonId)

    loop every frame
        MGS->>RM: update()
        MGS->>RT: update()
        RT->>GT: getDeltaTime()
        GT-->>RT: delta (clamped to 0.25s)
        TD->>RT: getTotalTime() / getDungeonSyncedTime()
        TD->>TD: refresh labels
    end

    Note over RM,RT: player changes room
    RM->>RT: stopDungeon()
    RM->>RT: startDungeon(newDungeonId)

    Note over MGS,RT: Save and exit
    MGS->>RT: getTotalTime()
    MGS->>RT: getDungeonTimes()
    MGS->>MGS: write to GameSaveData
```

### State diagram: timer states

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> RunRunning : startRun() / restoreRun()
    RunRunning --> DungeonRunning : startDungeon(id)
    DungeonRunning --> DungeonRunning : startDungeon(other id), stops the old one first
    DungeonRunning --> RunRunning : stopDungeon()
    RunRunning --> Stopped : stopRun()
    DungeonRunning --> Stopped : stopRun()
    Stopped --> RunRunning : restoreRun()
```

## Known issues
1. **Two `GameTime` instances.** `MainGameScreen` creates one for `RunTimer` and registers a second one with `ServiceLocator`. Anything that calls `setTimeScale` on the registered instance does not affect `RunTimer`. Delete the second `registerTimeSource(new GameTime())` call.
2. **Javadoc mismatches.**
   - `RunTimer.update()` says it uses scaled delta so that time scale pauses the timers, which only holds once issue 1 is fixed.
   - `requestPause()` mentions per-owner requests, but it is a single boolean, so one `requestResume()` undoes any number of pauses.
   - `TimerDisplay`'s class comment says the panel is upper-right and fades, but it is bottom-left and is simply shown or hidden.
3. **No hours.** Runs over 99 minutes show three-digit minutes.