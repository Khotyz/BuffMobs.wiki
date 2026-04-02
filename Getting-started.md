<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>This page walks you through installing BuffMobs and verifying it works correctly.</p>
<hr>
<h2>Requirements</h2>

Dependency | Required? | Notes
-- | -- | --
NeoForge or Fabric | ✅ Yes | Install one loader for your Minecraft version
Cloth Config | ❌ Optional | Enables the in-game configuration GUI
ModMenu | ❌ Optional | Fabric only — adds a config button in the mod list


<p>BuffMobs runs entirely without Cloth Config. If you skip it, you configure the mod by editing <code>buffmobs.toml</code> directly.</p>
<hr>
<h2>Installation</h2>
<h3>NeoForge</h3>
<ol>
<li>Download the BuffMobs <code>.jar</code> for NeoForge from Modrinth or CurseForge.</li>
<li>Drop the file into your <code>mods/</code> folder.</li>
<li><em>(Optional)</em> Download Cloth Config for NeoForge and drop it in <code>mods/</code> as well.</li>
<li>Launch the game.</li>
</ol>
<h3>Fabric</h3>
<ol>
<li>Download the BuffMobs <code>.jar</code> for Fabric.</li>
<li>Drop it into <code>mods/</code>.</li>
<li><em>(Optional)</em> Drop in Cloth Config for Fabric and ModMenu.</li>
<li>Launch the game.</li>
</ol>
<hr>
<h2>First launch</h2>
<p>On first launch the mod creates <code>config/buffmobs.toml</code> with sensible defaults:</p>
<ul>
<li>Mob health and damage are both set to <strong>×1.5</strong></li>
<li>Armor is increased by <strong>+5 points</strong></li>
<li>Day Scaling is <strong>disabled</strong> (opt-in)</li>
<li>Ranged ↔ Melee Switching is <strong>enabled</strong> in <code>RANDOM</code> mode</li>
<li>Combat Draft is <strong>enabled</strong></li>
</ul>
<p>You will see these log lines confirming the mod loaded:</p>
<pre><code>[BuffMobs] Initialized N existing mobs on startup
BuffMobs initialized successfully
</code></pre>
<p>If Cloth Config is present you will also see:</p>
<pre><code>[BuffMobs] Cloth Config detected — GUI enabled
[BuffMobs] Config screen registered via Cloth Config
</code></pre>
<hr>
<h2>Opening the config GUI</h2>
<ul>
<li><strong>NeoForge:</strong> Go to the in-game Mods screen → find BuffMobs → click <strong>Config</strong>.</li>
<li><strong>Fabric + ModMenu:</strong> Go to the in-game Mods screen → find BuffMobs → click the config icon.</li>
</ul>
<p>If Cloth Config is not installed the button will not appear. Edit <code>config/buffmobs.toml</code> in a text editor instead.</p>
<hr>
<h2>Applying config changes</h2>
<p>Config values are read on server start. To apply changes without restarting:</p>
<pre><code>/buffmobs reload
</code></pre>
<p>This re-applies buffs to every loaded mob in the current dimension.</p>
<hr>
<h2>Next steps</h2>
<ul>
<li>Read <strong>[[Configuration]]</strong> for a full reference of every option.</li>
<li>Read <strong>[[Attribute Buffs]]</strong> to understand how multipliers stack.</li>
<li>Read <strong>[[Mob Filters]]</strong> to limit which mobs are affected.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>