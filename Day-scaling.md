<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Day Scaling</h1>
<p>Day Scaling makes the world progressively more dangerous the longer a world has been running. Mob stats increase by a configurable amount every N in-game days, up to a configurable cap.</p>
<hr>
<h2>How it works</h2>
<p>Every <code>interval</code> days, a <strong>day multiplier</strong> increases by <code>multiplier</code>. This multiplier compounds with the base [[Attribute Buffs]] multipliers:</p>
<pre><code>dayMultiplier = 1.0 + (currentDay / interval) × multiplier
dayMultiplier = min(dayMultiplier, maxMultiplier)
</code></pre>
<p>For example, with <code>interval = 7</code> and <code>multiplier = 0.1</code>:</p>

Day | Day multiplier
-- | --
0–6 | 1.0
7–13 | 1.1
14–20 | 1.2
70+ | 1.0 + 10 × 0.1 = 2.0 (or maxMultiplier if lower)


<hr>
<h2>Notifications</h2>
<p>When <code>showNotifications = true</code>, the mod broadcasts a chat message to all players in the world.</p>
<p><strong><code>EVERY_DAY</code></strong> — sends a message every in-game day showing the current multiplier and days until the next increase.</p>
<p><strong><code>SCALING_INCREASE_ONLY</code></strong> — only sends a message when the multiplier actually goes up (every <code>interval</code> days). Quieter for long-running servers.</p>
<p>The message is fully localization-key driven (<code>buffmobs.notify.day_scaling</code>), so resource packs can translate or restyle it.</p>
<hr>
<h2>Per-dimension behavior</h2>
<p>Day Scaling uses the in-game day counter of the <strong>dimension the mob is in</strong>. If you play mostly in the Nether (which has no day/night cycle but does track game time), the same global counter applies — day time is a universal server value in Minecraft.</p>
<p>You can combine Day Scaling with [[Dimension Scaling]] for layered difficulty curves.</p>
<hr>
<h2>Checking the current multiplier</h2>
<p>Run <code>/buffmobs debug</code> next to any mob to see the current day multiplier applied to it. See [[Commands]].</p>
<hr>
<h2>Tips</h2>
<ul>
<li><strong>Long-term servers:</strong> keep <code>multiplier</code> small (0.05–0.1) and <code>maxMultiplier</code> at 2.0–3.0 so scaling feels gradual and never gets absurd.</li>
<li><strong>Hardcore / challenge playthroughs:</strong> raise <code>multiplier</code> to 0.2+ and set <code>maxMultiplier</code> to 5.0 or higher for steep early pressure.</li>
<li><strong>Turning it off mid-game:</strong> set <code>enabled = false</code> and reload — existing mobs get their day-scaling modifier removed on the next tick.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>