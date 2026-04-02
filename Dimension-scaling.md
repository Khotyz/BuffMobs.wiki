<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dimension Scaling</h1>
<p>Dimension Scaling lets you apply separate health and damage multipliers per dimension. This means Nether mobs can be harder than Overworld mobs, End mobs harder still, and any modded dimension can have its own values.</p>
<hr>
<h2>How it works</h2>
<p>When a mob is initialized (or refreshed), BuffMobs reads which dimension it currently lives in and applies the corresponding multipliers on top of the base [[Attribute Buffs]] values. See [[Attribute Buffs]] for the full stacking order.</p>
<pre><code>finalHealth = baseHealth × globalHealthMult × dayMult × dimensionHealthMult × presetMult
</code></pre>
<hr>
<h2>Built-in dimensions</h2>
<p>Under <code>[dimensionScaling]</code> in <code>buffmobs.toml</code>:</p>
<pre><code class="language-toml">[dimensionScaling]
overworldHealthMult = 1.0
overworldDamageMult = 1.0
netherHealthMult    = 1.5
netherDamageMult    = 1.5
endHealthMult       = 2.0
endDamageMult       = 2.0
</code></pre>

Key | Default | Dimension
-- | -- | --
overworldHealthMult | 1.0 | minecraft:overworld
overworldDamageMult | 1.0 | minecraft:overworld
netherHealthMult | 1.5 | minecraft:the_nether
netherDamageMult | 1.5 | minecraft:the_nether
endHealthMult | 2.0 | minecraft:the_end
endDamageMult | 2.0 | minecraft:the_end


<hr>
<h2>Custom dimensions</h2>
<p>Use the <code>customDimensions</code> list to add any modded dimension:</p>
<pre><code class="language-toml">customDimensions = [
    "aether:the_aether:1.8:1.6",
    "twilightforest:twilight_forest:1.3:1.2"
]
</code></pre>
<p>Each entry follows the format:</p>
<pre><code>"namespace:dimension_id:healthMultiplier:damageMultiplier"
</code></pre>
<p>The dimension ID must match exactly what appears after <code>/</code> in Minecraft's internal key, e.g. <code>minecraft:overworld</code>, <code>aether:the_aether</code>.</p>
<hr>
<h2>Setting a dimension to 1.0</h2>
<p>A multiplier of <code>1.0</code> means "no change from base". This is the Overworld default — base multipliers from <code>[attributes]</code> apply, but no additional dimension layer is added.</p>
<hr>
<h2>Combining with other systems</h2>
<p>Dimension Scaling stacks multiplicatively with:</p>
<ul>
<li>[[Attribute Buffs]] — the base multiplier</li>
<li>[[Day Scaling]] — the time-based multiplier</li>
<li>[[Mob Presets]] — preset-specific overrides</li>
</ul>
<p>All three can be active simultaneously. Use <code>/buffmobs debug</code> to see the exact dimension multiplier applied to any specific mob.</p>
<hr>
<h2>Tips</h2>
<ul>
<li>Setting <code>netherHealthMult = 2.0</code> and <code>netherDamageMult = 2.0</code> on top of the default <code>1.5</code> attribute multiplier gives Nether mobs 3× health and 3× damage overall — very punishing without extra config.</li>
<li>If you want Overworld mobs to also scale but more gently, set <code>overworldHealthMult = 1.2</code> instead of leaving it at 1.0.</li>
<li>Custom modded dimensions that are meant to be "end-game" zones benefit from high multipliers; early-game dimensions should stay at or below 1.0.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>