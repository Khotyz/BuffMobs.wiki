# Configuration Guide

BuffMobs is highly customizable. While it works out of the box, you can fine-tune every aspect using the **Cloth Config** GUI or the `buffmobs.toml` file.

### Mob Mapping & Presets
The mod features a powerful Preset system with 5 customizable slots. You can assign specific mobs to specific power levels.

**Format for Mapping:**
In the config, use the list `mobMapping` with the following syntax:
`modid:mob_id:preset_name`

**Examples:**
* `minecraft:zombie:default` -> Uses the standard buff preset.
* `minecraft:ender_dragon:boss` -> Uses a high-tier "boss" preset with massive health/damage boosts.

### Filters & Compatibility
* **ModID Filter:** Whitelist or Blacklist entire mods. Useful if you want to keep a specific mod's creatures at their original strength.
* **Entity Filter:** Specifically exclude certain entities. 
    * *Note: Slimes, Magma Cubes, and Ghasts are blacklisted by default to prevent unintended balance issues.*
* **Global Toggle:** You can disable the mod at any time. When disabled, the mod will attempt to strip all active modifiers from loaded mobs.