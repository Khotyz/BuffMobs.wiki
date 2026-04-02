<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mob Presets</h1>
<p>Mob Presets let you assign a specific, named stat profile to individual mobs. A preset overrides the global multipliers from <code>[attributes]</code> for any mob it's assigned to, allowing fine-grained per-mob tuning.</p>
<hr>
<h2>How it works</h2>
<p>When a mob is initialized, BuffMobs checks if it has a preset assigned in the <code>mobMapping</code> list. If it does, the preset's multipliers are used <strong>instead of</strong> the global <code>[attributes]</code> values for that mob. Day Scaling and Dimension Scaling still apply on top of the preset.</p>
<hr>
<h2>Enabling presets</h2>
<p>Presets are <strong>disabled by default</strong>. Enable them in <code>buffmobs.toml</code>:</p>
<pre><code class="language-toml">[mobPresets]
enabled = true
</code></pre>
<hr>
<h2>Defining presets</h2>
<p>There are five preset slots (<code>preset1</code> through <code>preset5</code>). Each slot has the following fields:</p>

Field | Description | Range
-- | -- | --
presetName | Unique name used in mobMapping | string
healthMultiplier | Health multiplier | 0.01–100.0
damageMultiplier | Damage multiplier | 0.01–100.0
speedMultiplier | Movement speed multiplier | 0.01–10.0
attackSpeedMultiplier | Attack speed multiplier | 0.01–10.0
armorAddition | Flat armor points added | 0.0–30.0
armorToughnessAddition | Flat armor toughness added | 0.0–20.0


<hr>
<h2>Use cases</h2>
<p><strong>"Boss tier" for specific mobs:</strong>
Define a <code>boss</code> preset with 5× health and 3× damage, then assign it to the Ender Dragon and Wither.</p>
<p><strong>"Weakened" passive-adjacent mobs:</strong>
Use <code>preset4</code> (default 0.5× health and damage) to make bats and cave spiders less annoying while keeping other mobs strong.</p>
<p><strong>Modded mob tuning:</strong>
Assign tighter multipliers to mobs from a mod that already feel strong, without affecting vanilla mobs.</p>
<hr>
<h2>Debugging presets</h2>
<p>Use <code>/buffmobs debug</code> to see whether the nearest mob has a preset assigned and what values it's using. Use <code>/buffmobs presets</code> to list all configured presets and their mappings. See [[Commands]].</p></body></html><!--EndFragment-->
</body>
</html>