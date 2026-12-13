# Magma Boss Mod

A Minecraft Fabric 1.21.1 mod adding a 3-phase Magma Golem boss with minions, armor mechanics, and flying healers.

## Features

### Magma Golem Boss (7 blocks tall, 4 blocks wide)
- **Phase 1 (65% HP)**: Spawns 4 Magma Minions. Boss is invulnerable until all minions are killed.
  - Attacks: Throw magma blocks, Jump attack (3 jumps), Melee
- **Phase 2 (30% HP)**: Gains magma armor (200 durability). Only vulnerable when "tired" (every ~20 seconds for 5 seconds).
  - More aggressive attacks
  - Armor breaks at 0 durability → Phase 3
- **Phase 3 (0% armor)**: Enraged state. Spawns 5 Lava Bats that heal the boss.
  - Only vulnerable when all bats are dead
  - New attack: Fire breath
  - Faster, more aggressive

### Minions
- **Magma Minions** (Phase 1): 40 HP, melee attackers, stay near boss
- **Lava Bats** (Phase 3): 20 HP, flying, heal boss when nearby

### Loot
- **Magma Golem Heart** (guaranteed): Epic trophy item
- **Magma Cores** (2-4): Crafting material
- **Magma Armor Fragments** (5-12): Crafting material
- **Netherite Scraps** (1-3), **Ancient Debris** (rare)
- **Diamonds** (8-16), **Emeralds** (4-8)
- **Magma Blocks** (32-64), **Lava Buckets** (2-4)

## Installation

1. Install Java 21 (required for Minecraft 1.21.1):
   ```powershell
   winget install Microsoft.OpenJDK.21
   # or
   winget install EclipseAdoptium.Temurin.21.JDK
   ```

2. Build the mod:
   ```powershell
   .\gradlew.bat build
   ```

3. The JAR will be in `build/libs/`. Place it in your `mods` folder.

4. Run with Fabric Loader 0.16.14+ for Minecraft 1.21.1

## Development Setup

```powershell
# Generate sources for IDE
.\gradlew.bat genSources

# Run client
.\gradlew.bat runClient

# Run server
.\gradlew.bat runServer
```

## Creating Models in Blockbench

The mod uses **GeckoLib** for animated models. Models are stored as `.geo.json` files.

### Magma Golem (128x128 texture)
1. Open Blockbench → New Model → "Java Entity" → "GeckoLib"
2. Set texture size: 128x128
3. Create bones matching `geo/magma_golem.geo.json`:
   - root → body → head, jaw, right_arm, left_arm
   - root → right_leg, left_leg
   - root → shoulder_spikes_r, shoulder_spikes_l, back_spikes
4. Animate using the animations in `animations/magma_golem.animation.json`
5. Export as `geo/magma_golem.geo.json` and texture as `textures/entity/boss/magma_golem.png`

### Magma Minion (64x64 texture)
- Bones: root → body → head, right_arm, left_arm, right_leg, left_leg
- Export to `geo/magma_minion.geo.json` and `textures/entity/minion/magma_minion.png`

### Lava Bat (64x64 texture)
- Bones: root → body → head, left_wing, right_wing, tail
- Export to `geo/lava_bat.geo.json` and `textures/entity/minion/lava_bat.png`

## Commands

```
/summonmagmagolem              # Summon at phase 1
/summonmagmagolem <phase>      # Summon at specific phase (1-3)
```
Requires permission level 2 (operator).

## Advancement

- **"The Volcano's Heart"** - Kill the Magma Golem (challenge frame)

## Configuration

Key constants in `MagmaGolemEntity.java`:
- `MAX_MINIONS_PHASE1 = 4`
- `MAX_BATS_PHASE3 = 5`
- `ARMOR_MAX_DURABILITY = 200`
- `TIRED_DURATION = 100` (ticks = 5 seconds)
- `TIRED_COOLDOWN = 400` (ticks = 20 seconds)
- `JUMP_ATTACK_COUNT = 3`

## Credits

- Fabric API
- GeckoLib for animations
- Blockbench for modeling

## License

MIT