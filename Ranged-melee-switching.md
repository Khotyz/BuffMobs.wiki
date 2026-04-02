<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ranged ↔ Melee Switching</h1>
<p>This system gives ranged mobs (Skeletons, Pillagers, Piglins, Strays, and any custom additions) dynamic close-range behavior. When a player gets too close, they either switch to a sword and charge, or run away to maintain shooting distance.</p>
<hr>
<h2>Affected mobs</h2>
<p>By default, the following mob types participate:</p>
<ul>
<li><code>AbstractSkeleton</code> (Skeleton, Wither Skeleton, Stray)</li>
<li><code>Pillager</code></li>
<li><code>Piglin</code></li>
</ul>
<p>You can add any additional mob ID via the <code>customRangedMobs</code> list in config.</p>
<hr>
<h2>Behavior modes</h2>
<p>Set <code>behaviorMode</code> in <code>[rangedMeleeSwitching]</code>:</p>

Mode | Description
-- | --
MELEE | All ranged mobs switch to a sword and rush the player when close
KITE | All ranged mobs flee to maintain distance and keep shooting
RANDOM | Each mob individually rolls MELEE or KITE when it spawns


<p>Enchantment level increases by 1 every <code>daysPerEnchantmentLevel</code> days after the unlock day.</p>
<hr>
<h2>Piglin special behavior</h2>
<p>Piglins have <strong>conditional hostility</strong> — they won't attack players wearing gold armor. BuffMobs respects this: it <strong>never forces a Piglin to target a player</strong>. Instead, it reads the Piglin's existing vanilla target. If the Piglin has no target (because you're wearing gold armor), the melee/kite system stays dormant.</p>
<hr>
<h2>Configuration reference</h2>
<p>Under <code>[rangedMeleeSwitching]</code> in <code>buffmobs.toml</code>:</p>
<pre><code class="language-toml">enabled = true
behaviorMode = "RANDOM"
switchDistance = 4.0
meleeSpeedMultiplier = 0.9
customRangedMobs = []
enchantmentsEnabled = true
maxEnchantmentsPerWeapon = 2
daysPerEnchantmentLevel = 7
stoneSwordUnlockDay = 0
ironSwordUnlockDay = 7
diamondSwordUnlockDay = 21
netheriteSwordUnlockDay = 60
goldenAxeUnlockDay = 0
diamondAxeUnlockDay = 14
netheriteAxeUnlockDay = 45
sharpnessUnlockDay = 0
sharpnessMaxLevel = 5
fireAspectUnlockDay = 14
fireAspectMaxLevel = 2
knockbackUnlockDay = 7
knockbackMaxLevel = 2
sweepingEdgeUnlockDay = 21
sweepingEdgeMaxLevel = 3
</code></pre>
<hr>
<h2>Tips</h2>
<ul>
<li>Use <code>KITE</code> mode for a more tactical feel — skeletons that run from you while shooting feel genuinely dangerous.</li>
<li>Lower <code>switchDistance</code> (e.g. <code>2.0</code>) means mobs only react when you're almost touching them — easier to deal with. Raise it (e.g. <code>8.0</code>) for more aggressive triggering.</li>
<li>Setting all unlock days to <code>0</code> means mobs immediately get their best available weapon from day one.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>