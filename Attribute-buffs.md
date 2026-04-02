<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Attribute Buffs</h1>
<p>Attribute buffs are the core of BuffMobs. They scale every eligible mob's base stats using multipliers and flat additions defined in <code>buffmobs.toml</code>.</p>
<hr>
<h2>How it works</h2>
<p>When a mob spawns (or when <code>/buffmobs reload</code> is run), BuffMobs applies <strong>attribute modifiers</strong> to its vanilla attributes. These are non-destructive: the base value is preserved and the modifier is layered on top, exactly like how vanilla enchantments or potion effects work.</p>
<p>The final value for any attribute follows this formula:</p>
<pre><code>final = base × globalMultiplier × dayScalingMultiplier × dimensionMultiplier × presetMultiplier
</code></pre>
<p>For flat additions (armor, armor toughness) the preset and global values are summed, then added to the base.</p>
<hr>
<h2>Config keys</h2>
<p>All under <code>[attributes]</code> in <code>buffmobs.toml</code>.</p>

Key | Default | Effect
-- | -- | --
healthMultiplier | 1.5 | Multiplies generic.max_health
damageMultiplier | 1.5 | Multiplies generic.attack_damage
speedMultiplier | 1.0 | Multiplies generic.movement_speed
attackSpeedMultiplier | 1.0 | Multiplies generic.attack_speed
armorAddition | 5.0 | Added flat to generic.armor
armorToughnessAddition | 0.0 | Added flat to generic.armor_toughness


<hr>
<h2>Multiplier stacking order</h2>
<p>If multiple systems are active simultaneously, their multipliers compound:</p>
<ol>
<li><strong>Base multiplier</strong> from <code>[attributes]</code></li>
<li><strong>Day scaling multiplier</strong> from <code>[dayScaling]</code> (if enabled)</li>
<li><strong>Dimension multiplier</strong> from <code>[dimensionScaling]</code> (if the mob is in a scaled dimension)</li>
<li><strong>Preset multiplier</strong> from <code>[mobPresets]</code> (if the mob has a preset assigned)</li>
</ol>
<p>Example: a Zombie in the Nether on day 14 with default settings and Nether health mult = 1.5 and day scaling enabled (interval 7, +0.1/interval):</p>
<pre><code>base health mult:   1.5
day mult (day 14):  1.0 + 0.2 = 1.2
nether mult:        1.5
final mult:         1.5 × 1.2 × 1.5 = 2.7×
</code></pre>
<hr>
<h2>Setting a multiplier to 1.0</h2>
<p>A multiplier of <code>1.0</code> means "no change". You can disable individual attributes this way without touching others.</p>
<h2>Disabling buffs entirely</h2>
<p>Set <code>enabled = false</code> in <code>[general]</code>. This removes all modifiers from every loaded mob immediately.</p>
<hr>
<h2>Which mobs are affected?</h2>
<p>See [[Mob Filters]] for the full logic. By default, all hostile and neutral mobs are eligible. Peaceful mobs (cows, chickens, villagers, etc.) are never buffed.</p>
<hr>
<h2>Viewing a mob's current stats</h2>
<p>Use <code>/buffmobs debug</code> while standing next to a mob. It prints current health, max health, base health, and attack damage — see [[Commands]] for details.</p></body></html><!--EndFragment-->
</body>
</html>