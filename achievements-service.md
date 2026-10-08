<html>
<body>
<!--StartFragment--><h2 dir="ltr">AchievementService</h2>
<h3 dir="ltr">Purpose</h3>
<p dir="ltr"><code dir="ltr">AchievementService</code> holds every achievement for the current run and passes game events to them. It is registered once in <code dir="ltr">ServiceLocator</code>, so any system can report an event without holding a reference to a manager, and nothing needs to re-subscribe when rooms change.</p>
<h3 dir="ltr">Setup</h3>
<p dir="ltr"><code dir="ltr">MainGameScreen</code> builds it from <code dir="ltr">configs/achievements.json</code> and registers it:</p>
<div><div role="group" aria-label="java code" tabindex="0" dir="ltr"><div><div></div></div><div>java</div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-java" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>ServiceLocator<span style="color: rgb(43, 48, 59);">.</span><span style="color: rgb(0, 81, 194);">registerAchievementService</span><span style="color: rgb(43, 48, 59);">(</span><span style="color: rgb(0, 81, 194);">createAchievementService</span><span style="color: rgb(43, 48, 59);">());</span></span></span></code></pre></div></div></div>
<p dir="ltr">Fetch it anywhere with:</p>
<div><div role="group" aria-label="java code" tabindex="0" dir="ltr"><div><div></div></div><div>java</div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-java" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>ServiceLocator<span style="color: rgb(43, 48, 59);">.</span><span style="color: rgb(0, 81, 194);">getAchievementService</span><span style="color: rgb(43, 48, 59);">()</span></span></span></code></pre></div></div></div>
<p dir="ltr">It is created before <code dir="ltr">RoomManager</code>, because <code dir="ltr">RoomManager</code>'s constructor subscribes to its events. Don't construct your own.</p>
<h3 dir="ltr">API</h3>
<div dir="ltr">
Method | Description
-- | --
register(Achievement) | Adds an achievement to the list
update(AchievementContext) | Sends an event to every achievement and announces any that unlock
getEvents() | The service's EventHandler, for listening to "achievementUnlocked"
getAchievements() | All achievements, used by the inventory page

</div>
<p dir="ltr">Fields you don't set stay <code dir="ltr">null</code> or <code dir="ltr">false</code>, and every achievement ignores fields it doesn't use. Report one kind of event per context.</p>
<h3 dir="ltr">What happens on <code dir="ltr">update</code></h3>
<p dir="ltr">For each achievement, the service calls <code dir="ltr">achievement.update(ctx)</code>. That returns <code dir="ltr">true</code> only on the call that unlocks it. Achievements that are already unlocked return <code dir="ltr">false</code> without evaluating their condition, so an unlock is announced exactly once. The service then:</p>
<ol dir="ltr">
<li>Logs <code dir="ltr">Achievement unlocked: &lt;name&gt;</code>.</li>
<li>Triggers <code dir="ltr">"achievementUnlocked"</code> with the achievement's name as a <code dir="ltr">String</code>.</li>
</ol>
<h3 dir="ltr">Listening for unlocks</h3>
<div><div role="group" aria-label="java code" tabindex="0" dir="ltr"><div><div></div></div><div>java</div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code class="language-java" style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>ServiceLocator<span style="color: rgb(43, 48, 59);">.</span><span style="color: rgb(0, 81, 194);">getAchievementService</span><span style="color: rgb(43, 48, 59);">()</span>
</span><span>    <span style="color: rgb(43, 48, 59);">.</span><span style="color: rgb(0, 81, 194);">getEvents</span><span style="color: rgb(43, 48, 59);">()</span>
</span><span>    <span style="color: rgb(43, 48, 59);">.</span><span style="color: rgb(0, 81, 194);">addListener</span><span style="color: rgb(43, 48, 59);">(</span><span style="color: rgb(0, 128, 0);">"achievementUnlocked"</span><span style="color: rgb(43, 48, 59);">,</span> <span style="color: rgb(129, 0, 194);">this::</span>onUnlocked<span style="color: rgb(43, 48, 59);">);</span></span></span></code></pre></div></div></div>
<p dir="ltr"><code dir="ltr">RoomManager</code> is the existing listener. It passes the name to the current room's <code dir="ltr">GameAreaDisplay.showAchievement(name)</code>, which queues the toast.</p>
<h3 dir="ltr">Testing</h3>
<ul dir="ltr">
<li><strong>Achievement logic:</strong> test through <code dir="ltr">AchievementsFactory.build(config)</code> and <code dir="ltr">achievement.update(ctx)</code> with no service involved (see <code dir="ltr">AchievementsFactoryTest</code>).</li>
<li><strong>Code that reports events:</strong> the code calls <code dir="ltr">ServiceLocator.getAchievementService()</code>, so tests that build players, enemies or inventories need a service available. Register one in <code dir="ltr">setUp()</code>, or make <code dir="ltr">ServiceLocator</code> default to an empty service.</li></ul><!--EndFragment-->
</body>
</html>