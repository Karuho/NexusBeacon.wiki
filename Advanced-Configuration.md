This page explains the most important advanced settings available in `beacon.yml`.

The default configuration is designed to work out of the box, but server owners can customize beacon range, power blocks, visual effects, recipes and performance settings.

---

## Beacon Range

```yaml
beacon:
  default-range: 48
  max-range: 150
```

| Option | Description |
| --- | --- |
| `default-range` | Default range used by the beacon when range calculation is disabled or no valid power is detected. |
| `max-range` | Maximum range a beacon can reach. |

---

## Range Particles

Range particles draw a visual circle around the beacon area.

```yaml
beacon:
  particles:
    enabled: true
    interval-ticks: 20
    radius-points: 96
    type: VILLAGER_HAPPY
```

| Option | Description |
| --- | --- |
| `enabled` | Enables or disables beacon range particles globally. |
| `interval-ticks` | How often range particles are drawn. 20 ticks = 1 second. |
| `radius-points` | Amount of points used to draw the circle. Higher values make smoother circles but may cost more performance. |
| `type` | Default Bukkit/Paper particle type. |

Range particles can also be changed per beacon from the GUI.

---

## Range Calculator

NexusBeacon can calculate range dynamically based on the beacon pyramid power.

```yaml
beacon:
  range-calculator:
    enabled: true
    mode: EXPONENTIAL
```

| Mode | Description |
| --- | --- |
| `FIXED` | Always uses `default-range`. |
| `PERCENTILE` | Calculates range using beacon power multiplied by a percentage. |
| `EXPONENTIAL` | Calculates range using a power exponent. |
| `CLASSIFIED` | Uses predefined power thresholds. |

---

## Percentile Mode

```yaml
percentile:
  min-range: 16
  percentage: 100
  max-range: 150
```

| Option | Description |
| --- | --- |
| `min-range` | Minimum range. |
| `percentage` | Percentage applied to beacon power. |
| `max-range` | Maximum range allowed for this mode. |

---

## Exponential Mode

```yaml
exponential:
  min-range: 16
  exponent: 0.9
  max-range: 150
```

| Option | Description |
| --- | --- |
| `min-range` | Minimum range. |
| `exponent` | Exponent used to scale beacon power. |
| `max-range` | Maximum range allowed for this mode. |

---

## Classified Mode

```yaml
classified:
  0: 16
  9: 32
  34: 48
  83: 64
  164: 96
  285: 128
```

Classified mode uses power thresholds.

Example:

| Power Required | Resulting Range |
| --- | --- |
| `0` | `16` blocks |
| `9` | `32` blocks |
| `34` | `48` blocks |
| `83` | `64` blocks |
| `164` | `96` blocks |
| `285` | `128` blocks |

---

## Beacon Power Blocks

Power blocks define which blocks can be used in the beacon pyramid and how much power they provide.

```yaml
beacon:
  power:
    enabled: true
    max-layers: 4
```

| Option | Description |
| --- | --- |
| `enabled` | Enables or disables the power system. |
| `max-layers` | Maximum pyramid layers checked by NexusBeacon. |

---

## Vanilla Power Blocks

```yaml
vanilla-blocks:
  IRON_BLOCK: 1
  GOLD_BLOCK: 1
  EMERALD_BLOCK: 2
  DIAMOND_BLOCK: 3
  NETHERITE_BLOCK: 4
```

Vanilla blocks are normal Minecraft beacon pyramid blocks.

---

## Custom Power Blocks

```yaml
custom-blocks:
  COPPER_BLOCK: 1
  REDSTONE_BLOCK: 1
  LAPIS_BLOCK: 2
  AMETHYST_BLOCK: 2
```

Custom blocks allow server owners to expand beacon pyramid materials beyond vanilla behavior.

---

## Beacon Item

```yaml
item:
  material: BEACON
  display-name: "&b&lNexusBeacon"
  lore:
    - ""
    - "&8[&b+&8] &7Owner: &f{owner}"
    - "&8[&b+&8] &7Range: &f{range} blocks"
    - "&8[&b+&8] &7Trust: &f{trusted}"
    - ""
    - "&8[&b+&8] &7Effects:"
    - "{effect_list}"
```

| Placeholder | Description |
| --- | --- |
| `{owner}` | Beacon owner. |
| `{range}` | Current beacon range. |
| `{trusted}` | Trust status or trusted players. |
| `{effect_list}` | List of acquired effects. |

---

## Visual Beam

Visual beams are custom particle beams used mainly for non-vanilla pyramid blocks.

```yaml
visual-beam:
  enabled: true
  style-mode: PLAYER_OR_GLOBAL
  render-mode: AUTO
```

| Option | Description |
| --- | --- |
| `enabled` | Enables or disables visual beams. |
| `style-mode` | Controls how beam styles are selected. |
| `render-mode` | Controls when visual beams are rendered. |

---

## Beam Style Modes

| Mode | Description |
| --- | --- |
| `GLOBAL` | All beacons use `global-style`. |
| `PLAYER` | Each beacon uses its selected style. |
| `PLAYER_OR_GLOBAL` | Uses the beacon style if selected, otherwise uses `global-style`. |

---

## Beam Render Modes

| Mode | Description |
| --- | --- |
| `AUTO` | Renders visual beams only when the beacon base uses custom materials. |
| `ALWAYS` | Always renders visual beams. |
| `CUSTOM_ONLY` | Only renders visual beams for custom base materials. |

---

## Visual Beam Settings

```yaml
visual-beam:
  interval-ticks: 4
  height: 96
  step: 0.45
  count: 1
```

| Option | Description |
| --- | --- |
| `interval-ticks` | How often the visual beam is rendered. |
| `height` | Beam height in blocks. |
| `step` | Distance between each particle point. Lower values create denser beams. |
| `count` | Particle count per point. |

---

## Custom Beam Materials

```yaml
custom-materials:
  - COPPER_BLOCK
  - REDSTONE_BLOCK
  - LAPIS_BLOCK
  - AMETHYST_BLOCK
```

These materials are considered custom for visual beam rendering when using `AUTO` or `CUSTOM_ONLY`.

---

## Beam Styles

```yaml
beam-styles:
  aqua:
    name: "&bAqua"
    particle: DUST
    color: AQUA
    size: 1.2
    permission: ""
```

| Option | Description |
| --- | --- |
| `name` | Display name shown in GUI/messages. |
| `particle` | Particle type used by the beam. |
| `color` | Beam color. Mainly used by `DUST`. |
| `size` | Particle size. |
| `permission` | Optional permission required to use this style. Empty means no permission required. |

---

## Protection

```yaml
protection:
  owner-only-interact: true
  owner-only-break: true
  protect-base-blocks: true
```

| Option | Description |
| --- | --- |
| `owner-only-interact` | Only the owner or admins can interact with the beacon. |
| `owner-only-break` | Only the owner or admins can break the beacon. |
| `protect-base-blocks` | Protects valid pyramid/base blocks from other players. |

---

## Vanilla Beacon Options

```yaml
vanilla-beacon:
  disable-vanilla: false
  disable-recipe: false
```

| Option | Description |
| --- | --- |
| `disable-vanilla` | Blocks players from placing vanilla beacons. |
| `disable-recipe` | Disables or blocks the vanilla beacon recipe. |

---

## Performance Settings

```yaml
performance:
  spawner-boost:
    scan-radius: 16
    vertical-radius: 16
    max-blocks-per-tick: 8
    disable-when-spawnermeta-enabled: true
```

| Option | Description |
| --- | --- |
| `scan-radius` | Horizontal radius used to scan nearby blocks/entities. |
| `vertical-radius` | Vertical scan radius. |
| `max-blocks-per-tick` | Maximum blocks processed per tick. |
| `disable-when-spawnermeta-enabled` | Prevents conflicts with SpawnerMeta. |

---

## Crop Boost Performance

```yaml
crop-boost:
  scan-radius: 16
  vertical-radius: 8
  max-blocks-per-tick: 16
```

| Option | Description |
| --- | --- |
| `scan-radius` | Horizontal crop scan radius. |
| `vertical-radius` | Vertical crop scan radius. |
| `max-blocks-per-tick` | Maximum crops processed per tick. |

---

## Custom Recipe

```yaml
recipe:
  enabled: true
  shape:
    - "DDD"
    - "DBD"
    - "OOO"
  ingredients:
    B: BEACON
    D: DIAMOND_BLOCK
    O: OBSIDIAN
```

| Option | Description |
| --- | --- |
| `enabled` | Enables or disables the custom NexusBeacon recipe. |
| `shape` | Crafting recipe shape. |
| `ingredients` | Materials used by the recipe shape. |