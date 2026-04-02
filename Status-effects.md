<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Status Effects</h1>
<p>BuffMobs can grant mobs permanent (or long-duration) positive status effects on top of their buffed attributes. These are configured separately from the attribute multipliers.</p>
<hr>
<h2>Available effects</h2>

Effect | Config key | Notes
-- | -- | --
Strength | strengthAmplifier | Increases melee damage
Speed | speedAmplifier | Increases movement speed
Resistance | resistanceAmplifier | Reduces incoming damage
Regeneration | regenerationAmplifier | Restores health over time — skipped for undead mobs
Absorption | absorptionAmplifier | Adds extra yellow hearts


<hr>
<h2>Configuration</h2>
<p>All options live under <code>[effects]</code> in <code>buffmobs.toml</code>.</p>
<pre><code class="language-toml">[effects]
duration = -1          # Seconds; -1 = infinite
strengthAmplifier = 0
speedAmplifier = 0
resistanceAmplifier = 0
regenerationAmplifier = 0
absorptionAmplifier = 0
</code></pre>
<p><strong>Amplifier values</strong> follow vanilla conventions:</p>
<ul>
<li><code>0</code> — effect is disabled</li>
<li><code>1</code> — Level I (e.g. Strength I)</li>
<li><code>2</code> — Level II</li>
<li>… and so on up to <code>10</code></li>
</ul>
<p><strong>Duration:</strong> <code>-1</code> makes the effect infinite (re-applied every 20 ticks). Any positive value is in seconds and will expire naturally.</p>
<hr>
<h2>Undead mobs and Regeneration</h2>
<p>Vanilla Minecraft's Regeneration effect damages undead mobs (zombies, skeletons, etc.) instead of healing them. BuffMobs skips the Regeneration effect entirely for undead mob types to avoid accidentally helping you kill them faster.</p>
<p>If you want undead mobs to have self-sustain, use the <strong>[[Combat Draft]]</strong> system instead — it grants Absorption to undead mobs when they drink their potion.</p>
<hr>
<h2>Visual particles</h2>
<p>When <code>visualEffects = true</code> in <code>[general]</code>, mobs display the particle effects associated with their active status effects (the same swirling particles you see on potion-boosted mobs in vanilla). Set it to <code>false</code> to hide them if they're distracting.</p>
<hr>
<h2>Interaction with Combat Draft</h2>
<p><strong>[[Combat Draft]]</strong> applies a <em>separate</em> Regeneration (or Absorption) effect temporarily when a mob is low on health. This is independent of the permanent effects configured here and stacks on top of them.</p>
<hr>
<h2>Tips</h2>
<ul>
<li>Combining <strong>Resistance I</strong> with high health multipliers creates very tanky mobs.</li>
<li><strong>Absorption</strong> gives mobs a "shield" of extra hearts that must be depleted before real damage begins — effective even at amplifier 1.</li>
<li>If you want mobs to feel faster without touching [[Attribute Buffs]], use <code>speedAmplifier</code> here instead of <code>speedMultiplier</code> in attributes.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>