<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Harmful Effects</h1>
<p>The Harmful Effects system gives mobs a chance to apply a debuff to the player every time they deal damage. It turns combat into a more resource-intensive challenge — you cannot simply tank hits without consequence.</p>
<hr>
<h2>How it works</h2>
<p>Every time a mob damages a player (either with a melee hit or through a projectile the mob fired), BuffMobs rolls a random number. If it falls below <code>chance</code>, one of three effects is randomly chosen and applied to the player:</p>

Effect | Config key | Default duration
-- | -- | --
Poison | poisonDuration | 5 seconds
Slowness | slownessDuration | 3 seconds
Wither | witherDuration | 2 seconds


<hr>
<h2>Eligibility</h2>
<p>The attacker must pass BuffMobs' mob validity check (<code>isValidMob</code>). This means the mob must:</p>
<ul>
<li>Be an eligible hostile/neutral type (subject to [[Mob Filters]])</li>
<li>Not be filtered out by whitelist/blacklist rules</li>
</ul>
<p>Damage from traps, environmental hazards, or non-mob entities never triggers Harmful Effects.</p>
<p><strong>Projectile support:</strong> if an arrow or other projectile fired by an eligible mob hits the player, the owner mob counts as the attacker and the effect can still proc.</p>
<hr>
<h2>Tips</h2>
<ul>
<li>Setting <code>chance = 0.0</code> effectively disables the system without touching <code>enabled</code>.</li>
<li>Long Wither durations at low health players are lethal — keep <code>witherDuration</code> short unless you want very punishing combat.</li>
<li>Combine with high <code>damageMultiplier</code> for a "hard mode" feel: mobs hit hard <em>and</em> apply debuffs.</li>
<li>Set <code>chance = 1.0</code> for guaranteed debuffs on every hit from an eligible mob.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>