<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands</h1>
<p>BuffMobs provides a set of in-game commands under the <code>/buffmobs</code> prefix for debugging, inspection, and live reloading.</p>
<hr>
<h2>Command overview</h2>

Command | Description
-- | --
/buffmobs debug | Print detailed stats for the nearest mob
/buffmobs info | Show a summary of the mod's current state
/buffmobs presets | List all configured presets and mob mappings
/buffmobs reload | Re-apply buffs to all loaded mobs


<p>All commands require <strong>operator permissions</strong> (permission level 2) by default in a vanilla server setup.</p>
<hr>
<h2><code>/buffmobs debug</code></h2>
<p><strong>Player-only command.</strong></p>
<p>Finds the nearest mob within 5 blocks of the player and prints a detailed report:</p>
<pre><code>=== BuffMobs Debug ===
Mob ID:      minecraft:skeleton
Mod:         minecraft
Dimension:   minecraft:overworld
Valid mob:   yes

=== Preset ===
Presets enabled: yes
Preset found: yes
  Health mult:        2.0
  Damage mult:        1.8
  Speed mult:         1.1
  Atk speed mult:     1.2
  Armor addition:     5.0
  Toughness addition: 2.0

=== Scaling ===
Day multiplier:       1.2
Dim health mult:      1.0
Dim damage mult:      1.0

=== Stats ===
Health: 28.8 / 40.0  (base: 20.0)
Damage: 4.32  (base: 3.0)
Active effects: 2
  effect.minecraft.strength (level 1)
  effect.minecraft.speed (level 1)
</code></pre>
<p><strong>Use this command to:</strong></p>
<ul>
<li>Verify a mob is being buffed correctly</li>
<li>Check which preset is applied</li>
<li>See the exact day and dimension multipliers in effect</li>
<li>Confirm active status effects</li>
</ul>
<hr>
<h2><code>/buffmobs info</code></h2>
<p>Prints a global summary of the mod's current configuration and state:</p>
<pre><code>=== BuffMobs Info ===
Enabled:          true
Initialized mobs: 312
Health mult:      1.5
Damage mult:      1.5
Day scaling:      true
Presets:          false
</code></pre>
<p>This is useful for quickly confirming the mod is active and seeing how many mobs have been initialized in the current session.</p>
<hr>
<h2><code>/buffmobs presets</code></h2>
<p>Lists all configured preset slots and the <code>mobMapping</code> entries:</p>
<pre><code>=== Mob Presets ===
Presets enabled: yes
  1. default  | HP×1.5  DMG×1.5  SPD×1.0  ASPD×1.0  Arm+5.0  Tough+0.0
  2. boss     | HP×5.0  DMG×3.0  SPD×1.1  ASPD×1.2  Arm+15.0 Tough+8.0

Mob Mappings:
  minecraft:zombie   -&gt; default
  minecraft:skeleton -&gt; default
  minecraft:wither   -&gt; boss
</code></pre>
<p>Preset slots with empty names are not shown. Invalid mapping entries are flagged.</p>
<hr>
<h2><code>/buffmobs reload</code></h2>
<p>Re-applies buffs to <strong>every mob currently loaded</strong> in the dimension where the command is executed. Useful after editing <code>buffmobs.toml</code> without restarting the server.</p>
<pre><code>[BuffMobs] Re-applying buffs...
[BuffMobs] Done. 147 mobs updated.
</code></pre>
<blockquote>
<p><strong>Note:</strong> Reload only affects mobs in the current dimension at the time of execution. Mobs in other dimensions are updated when they next load or when the server restarts.</p>
</blockquote>
<hr>
<h2>Tips</h2>
<ul>
<li>Use <code>/buffmobs debug</code> immediately after spawning a mob with <code>/summon</code> to verify your config changes applied.</li>
<li>If a mob shows "Valid mob: no" in the debug output, check your [[Mob Filters]] configuration — it may be excluded by a blacklist or filter mode.</li>
<li><code>/buffmobs reload</code> is safe to run on a live server — it uses try/catch per mob so a single failure won't stop the rest from being updated.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>