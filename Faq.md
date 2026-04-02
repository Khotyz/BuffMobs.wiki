# FAQ

Common questions, troubleshooting steps, and known edge cases.

---

## General

### The mod doesn't seem to be doing anything.

1. Check that `enabled = true` in `[general]` of `buffmobs.toml`.
2. Run `/buffmobs info` in-game and confirm **Enabled: true** and **Initialized mobs > 0**.
3. Run `/buffmobs debug` next to a mob. If it says "Valid mob: no", the mob is being excluded by your [[Mob Filters]].
4. Make sure you're not in Creative or Spectator mode — mobs won't target you, so you may not notice their buffs.

---

### My config changes aren't taking effect.

Config is loaded at server start. Run `/buffmobs reload` to re-apply buffs without restarting. If you changed filter settings, the full effect won't apply until the next server start.

---

### I changed a multiplier but the mob's stats look the same.

The debug command (`/buffmobs debug`) shows the **current** applied value. If it still shows the old value after `/buffmobs reload`, the mob may have been initialized before the reload ran. Try killing and respawning the mob, or restarting the server.

---

## Compatibility

### Will BuffMobs work with mobs from other mods?

Yes. BuffMobs works on any `Mob` entity class. Mobs from Alex's Mobs, Ice and Fire, or any other mod will be buffed by default. Use [[Mob Filters]] (`modidFilter` blacklist) to exclude specific mods if their mobs feel out of place.

---

### Does BuffMobs work with boss mobs?

It works with the Wither. The Ender Dragon is technically not a `Mob` subclass in vanilla — it may or may not be affected depending on the Minecraft version and how it's registered. Use `/buffmobs debug` next to a boss to verify.

---

### Is BuffMobs compatible with other difficulty mods?

Generally yes. BuffMobs uses standard NeoForge / Fabric attribute modifier APIs, so modifiers stack with other mods' modifiers. Be careful about combining very high multipliers from multiple mods — the result can make mobs effectively unkillable.

---

### Does BuffMobs affect mob spawning?

No. BuffMobs only modifies mobs that already exist or that just spawned. It does not change spawn rates, spawn conditions, or biome spawn tables.

---

## Ranged Melee Switching

### My skeleton is stuck in melee mode.

This can happen if the mob-state cache gets out of sync. Use `/buffmobs reload` to reset mob states. If it persists across reloads, check whether the mob is in a modded dimension with unusual AI.

---

### The skeleton dropped a sword when it died.

Weapon drop chance is set to 0 when a melee weapon is generated. If a sword dropped, the mob may have had the sword in its main hand before BuffMobs initialized it (e.g. it was a natural spawn with equipment). BuffMobs does not remove pre-existing equipment — only the generated weapon has drop chance forced to 0.

---

## Combat Draft

### Mobs aren't drinking potions.

1. Check `enabled = true` under `[combatDraft]`.
2. Confirm the mob type is eligible (not slime, magma cube, or ghast — those are hardcoded exclusions).
3. Check if the mob is in the CombatDraft blacklist.
4. The mob's health must fall below `healthThreshold × maxHealth`. With a heavily buffed mob, 20% of max health may be a very large number in absolute terms — it may take a lot of hits.

---

### The potion animation looks wrong / the mob holds a potion item forever.

The off-hand restore is triggered 32 ticks (1.6 seconds) after the animation starts. If the mob dies during that window, the restore is still attempted when the `EntityLeaveLevelEvent` fires. If items appear stuck, it's likely a temporary visual artifact — the actual item is cleaned up on entity removal.

---

## Mob Presets

### My preset mapping isn't working.

- Make sure `enabled = true` in `[mobPresets]`.
- The format is strictly `modid:mob_id:preset_name`. Three parts, two colons.
- The `preset_name` must exactly match a `presetName` value in one of the five preset slots (case-sensitive).
- Use `/buffmobs presets` to see all registered presets and verify the mapping appears.
- Use `/buffmobs debug` next to the mob to see whether a preset is found for it.

---

### Can I have more than 5 presets?

Not at this time. The five preset slots cover most use cases (e.g. default, elite, boss, weakened, custom). If you need more granular control, combine presets with [[Mob Filters]] to isolate specific groups.

---

## Performance

### Will BuffMobs slow down my server?

BuffMobs processes mobs every 20 ticks (once per second) per dimension. It uses a UUID-based set to track initialized mobs and skips already-processed ones. For large mob farms or servers with thousands of mobs, there may be a minor tick impact, but it's designed to be lightweight.

The [[Ranged Melee Switching]] system and [[Combat Draft]] also run every 20 ticks per mob, with early-exit conditions that skip most checks in normal circumstances.

---

### Can I report a bug or suggest a feature?

Yes — open an issue on the [[GitHub repository](https://github.com/khotyz/buffmobs)](https://github.com/khotyz/buffmobs) with:
- Your `buffmobs.toml`
- A description of the expected vs. actual behavior
- The relevant portion of your server log