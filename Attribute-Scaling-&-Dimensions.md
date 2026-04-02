# How Scaling Works

BuffMobs uses a layered approach to determine how strong a mob should be. The final attributes are calculated in real-time when a mob spawns or ticks.

### The Scaling Formula
The final value for any attribute (Health, Damage, Speed, etc.) is generally calculated as:
`Final Attribute = Base Value * (Dimension Multiplier) * (Day Scaling Multiplier)`

### 1. Dimension Multipliers
You can configure specific multipliers for each dimension. This allows you to make the Nether or The End significantly harder than the Overworld.
* **Detection:** The mod automatically identifies the Dimension ID (e.g., `minecraft:the_nether`).
* **Customization:** If you use modded dimensions, you can add their IDs to the config to apply unique scaling.

### 2. Day Scaling (World Age)
The "Day Scaling" system ensures that the game stays challenging as you progress:
* **Start Day:** The day when mobs start receiving buffs.
* **Max Day:** The point where mobs reach their maximum potential strength.
* **Intervals:** Buffs are updated based on a configurable day interval, ensuring a smooth difficulty curve.