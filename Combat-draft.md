<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Combat Draft</h1>
<p>CombatDraft gives eligible hostile and neutral mobs the ability to drink a regeneration potion mid-fight when their health drops below a threshold. It makes mobs feel more intelligent and creates more tense, drawn-out fights.</p>
<hr>
<h2>How it works</h2>
<p>Every 20 ticks (1 second), BuffMobs checks each eligible mob:</p>
<ol>
<li><strong>Health check:</strong> Is the mob's health ≤ <code>healthThreshold × maxHealth</code>? (default: 20%)</li>
<li><strong>Cooldown check:</strong> Has enough time passed since the last use (<code>cooldownTicks</code>)?</li>
<li><strong>Use limit check:</strong> Has the mob exceeded <code>maxUses</code> (if limited)?</li>
</ol>
<p>If all three pass, the mob:</p>
<ol>
<li>Stores its current off-hand item.</li>
<li>Places a Potion item in its off-hand.</li>
<li>Begins the vanilla "drink" animation (32 ticks / 1.6 seconds).</li>
<li>Plays the drink sound.</li>
<li>Applies the effect immediately.</li>
<li>Restores the original off-hand item after the animation.</li>
</ol>
<p>The mob's off-hand drop chance is set to 0 to prevent the temporary potion from dropping if the mob dies during the animation.</p>
<hr>
<h2>Living vs. Undead behavior</h2>

Mob type | Effect applied
-- | --
Living (normal) | Regeneration I–X for regenDuration seconds
Undead (zombie, skeleton, etc.) | Absorption I–X + flat heal equal to (amplifier + 1) × 4 HP


<hr>
<h2>Whitelist / Blacklist</h2>
<p>The blacklist is always applied (on top of the hardcoded list). The whitelist is only consulted when <code>useWhitelist = true</code>.</p>
<p><strong>Blacklist example — prevent zombies from drinking:</strong></p>
<pre><code class="language-toml">blacklist = ["minecraft:zombie", "minecraft:zombie_villager"]
</code></pre>
<p><strong>Whitelist example — only let bosses drink:</strong></p>
<pre><code class="language-toml">useWhitelist = true
whitelist = ["minecraft:wither_skeleton", "minecraft:elder_guardian"]
</code></pre>
<hr>
<h2>Tips</h2>
<ul>
<li><strong>Lower <code>healthThreshold</code></strong> (e.g. <code>0.10</code>) means mobs wait until they're nearly dead before drinking — fights stay short but the comeback is dramatic.</li>
<li><strong>Raise <code>healthThreshold</code></strong> (e.g. <code>0.50</code>) for mobs that drink when half-health — creates much longer, more sustained fights.</li>
<li><strong><code>maxUses = 1</code></strong> gives every mob exactly one "second wind" per life, balancing challenge without making mobs unkillable.</li>
<li><strong><code>cooldownTicks = 200</code></strong> (10 seconds) makes the system more aggressive; lower cooldowns mean mobs can chain-drink in very long fights.</li>
<li>Combine with high <code>regenAmplifier</code> (6–8) for bosses or named mobs via the whitelist for dramatic comeback moments.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>