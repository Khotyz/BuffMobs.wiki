<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mob Filters</h1>
<p>BuffMobs has three independent filter systems: <strong>Mob ID filters</strong>, <strong>Mod namespace filters</strong>, and <strong>Dimension filters</strong>. Each can be set to whitelist or blacklist mode. All three are checked before any buff is applied to a mob.</p>
<hr>
<h2>How eligibility works</h2>
<p>A mob is buffed only if it passes <strong>all three</strong> filter checks:</p>
<ol>
<li>It passes the <strong>Mob ID filter</strong> (<code>[mobFilter]</code>)</li>
<li>Its mod namespace passes the <strong>Mod ID filter</strong> (<code>[modidFilter]</code>)</li>
<li>The current dimension passes the <strong>Dimension filter</strong> (<code>[dimensionFilter]</code>)</li>
</ol>
<p>Additionally, BuffMobs never buffs peaceful mobs (animals, villagers, etc.). That check happens before filters.</p>
<hr>
<h2>Mob ID Filter</h2>
<p>Controls which individual mobs are buffed, by their full registry ID (e.g. <code>minecraft:zombie</code>).</p>
<pre><code class="language-toml">[mobFilter]
useWhitelist = false
whitelist = []
blacklist = []
</code></pre>

Mode | Behavior
-- | --
useWhitelist = false | All eligible mobs are buffed except those in blacklist
useWhitelist = true | Only mobs in whitelist are buffed; blacklist is ignored


<hr>
<h2>Checking a mob's filter status</h2>
<p>Use <code>/buffmobs debug</code> while standing next to any mob. The output shows whether it passed the validity check (<code>isValidMob</code>) and which modifiers are currently active. See [[Commands]].</p></body></html><!--EndFragment-->
</body>
</html>