<html>
<body>
<!--StartFragment--><h2 dir="ltr">Wiki: Timer System</h2>
<h3 dir="ltr">Overview</h3>
<p dir="ltr">The timer system tracks how long a run has lasted and how long the player has spent in each dungeon. It feeds the HUD, achievements, the save file, and the load screen.</p>
<div dir="ltr">
Class | Package | Role
-- | -- | --
GameTime | services | Frame delta and time scale
RunTimer | services | Total run time and per-dungeon times
TimerDisplay | components.gamearea | HUD panel showing the times
RoomManager | components.rooms | Starts and stops dungeon timing as rooms change
<html>
<body>
<!--StartFragment--><h3 dir="ltr">TimerDisplay (HUD)</h3>
<ul dir="ltr">
<li>It is a panel in the <strong>bottom-left</strong> corner of the screen, scaled to 0.9.</li>
<li>It shows <code dir="ltr">RUN:</code> with the total time, and <code dir="ltr">DUNGEON</code> with the dungeon time.</li>
<li>Outside a dungeon the dungeon row shows <code dir="ltr">--:--</code>. Inside one the caption becomes <code dir="ltr">DUNGEON: &lt;n&gt;</code>, using the mapping below.</li>
<li>Initial visibility comes from <code dir="ltr">UserSettings.get().showTimer</code>.</li>
<li>Pressing <strong>T</strong> (handled by <code dir="ltr">TimerDisplay.ToggleInput</code>) shows or hides the panel. The timers keep running while it is hidden, and the choice is not saved to settings.</li>
</ul>
<div dir="ltr">

<html>
<body>
<!--StartFragment--><h3 dir="ltr">RunTimer</h3>
<h4 dir="ltr">State</h4>
<ul dir="ltr">
<li><strong>Run clock</strong> (<code dir="ltr">totalTime</code>): seconds elapsed in the run.</li>
<li><strong>Dungeon clock</strong> (<code dir="ltr">dungeonTime</code>): seconds in the dungeon currently being timed.</li>
<li><strong>Dungeon times</strong> (<code dir="ltr">dungeonTimes</code>): a map of dungeon id to seconds, kept in insertion order.</li>
</ul>
<h4 dir="ltr">Lifecycle</h4>
<div dir="ltr">
Method | Behaviour
-- | --
startRun() | Resets everything and starts the run clock. Does nothing if the run is already running.
registerDungeon(id) | Adds the dungeon with 0 seconds so unvisited dungeons still show in the save list. Ignores null or blank ids.
startDungeon(id) | Stops any running dungeon, then continues from that dungeon's stored time. Does nothing if that dungeon is already running.
stopDungeon() | Stores the current dungeon's time and clears the current dungeon id.
update() | Called once per frame from MainGameScreen.render(). Adds the delta to the run clock and recalculates the dungeon clock.
stopRun() | Stops the run clock and the current dungeon. Called when the player dies.
restoreRun(seconds, dungeonTimes) | Loads saved times, then continues counting. Throws IllegalArgumentException for negative, NaN or infinite values, or for blank dungeon ids.

</div>
<h4 dir="ltr">How dungeon time works</h4>
<p dir="ltr">The dungeon clock is derived from the run clock rather than counted separately:</p>
<div><div role="group" aria-label="Code" tabindex="0" dir="ltr"><div><div></div></div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">dungeonStartTotal = totalTime - savedDungeonTime   // set in startDungeon
dungeonTime       = totalTime - dungeonStartTotal  // set every update</code></pre></div></div></div>
<p dir="ltr">So re-entering a dungeon continues from its previous time, and both clocks always advance together.</p>
<h4 dir="ltr">Delta clamp</h4>
<p dir="ltr"><code dir="ltr">update()</code> caps each frame's delta at <code dir="ltr">0.25f</code> seconds (<code dir="ltr">MAX_DELTA</code>). A long hitch, such as dragging the window, therefore adds at most a quarter of a second.</p>
<h4 dir="ltr">Pausing</h4>
<p dir="ltr"><code dir="ltr">requestPause()</code> sets a flag and <code dir="ltr">requestResume()</code> clears it. While paused, <code dir="ltr">update()</code> returns early and neither clock advances. Pausing is separate from <code dir="ltr">GameTime.setTimeScale</code>.</p>
<h4 dir="ltr">Synced display time</h4>
<p dir="ltr"><code dir="ltr">getDungeonSyncedTime()</code> returns the dungeon time aligned to the run clock's whole-second boundaries, so the run and dungeon labels tick over in the same frame.</p>
<h4 dir="ltr">Formatting</h4>
<ul dir="ltr">
<li><code dir="ltr">formatTimeWithNoMilliSec(seconds)</code> returns <code dir="ltr">MM:SS</code>.</li>
<li><code dir="ltr">formatTime(seconds)</code> returns <code dir="ltr">MM:SS.hh</code>.</li>
</ul>
<p dir="ltr">Minutes do not roll over into hours, so 100 minutes displays as <code dir="ltr">100:00</code>.</p><!--EndFragment-->
</body>
</html>
</div><!--EndFragment-->
</body>
</html>
</div>
<h3 dir="ltr">Integration</h3>
<h4 dir="ltr">RoomManager</h4>
<ul dir="ltr">
<li>The constructor registers every room's <code dir="ltr">dungeonId</code>.</li>
<li><code dir="ltr">create()</code> starts timing the starting room's dungeon.</li>
<li><code dir="ltr">switchToRoom(...)</code> calls <code dir="ltr">stopDungeon()</code> and then <code dir="ltr">startDungeon(...)</code> when the dungeon id changes.</li>
<li><code dir="ltr">completeDungeon()</code> passes <code dir="ltr">getDungeonTime()</code> to the achievement system as the clear time.</li>
</ul>
<h4 dir="ltr">Saving and loading</h4>
<ul dir="ltr">
<li>On save, <code dir="ltr">playTimeSeconds</code> is set to <code dir="ltr">getTotalTime()</code> and <code dir="ltr">dungeonTimesSeconds</code> to <code dir="ltr">getDungeonTimes()</code>. That method includes the dungeon currently being timed, so no <code dir="ltr">stopDungeon()</code> call is needed first.</li>
<li>On load, <code dir="ltr">MainGameScreen</code> calls <code dir="ltr">restoreRun(playTimeSeconds, dungeonTimesSeconds)</code>.</li>
<li>The load screen shows play time as <code dir="ltr">MM:SS</code> and the per-dungeon times as a <code dir="ltr">|</code>-separated list.</li></ul><!--EndFragment-->
</body>
</html>