## What is NexusBeacon?

NexusBeacon is an advanced beacon system for Paper/Purpur servers that extends vanilla beacon mechanics with:

- Custom effects
- Dynamic range
- GUI system
- Visual beams
- Particle rings
- Economy support
- Spawner and furnace boosts
- Trust/protection systems
- PlaceholderAPI support

---

## Which Minecraft versions are supported?

NexusBeacon is designed for:

| Software | Supported |
| --- | --- |
| Paper 1.21+ | ✅ Recommended |
| Purpur 1.21+ | ✅ Recommended |
| Folia 1.21+ | ⚠ Initial support |
| Spigot 1.21+ | ⚠ May work, not officially recommended |

---

## Does NexusBeacon support Folia?

Yes, initial Folia compatibility exists using regional/global schedulers.

However, Paper/Purpur are still the primary supported platforms.

---

## Does NexusBeacon support PlaceholderAPI?

Yes.

If PlaceholderAPI is installed, NexusBeacon automatically registers its placeholders.

Example:

```text
%nexusbeacon_beacon_range%
```

See the Placeholders page for the full list.

---

## Does NexusBeacon require Vault?

Only for economy-based payments.

| Feature | Requires Vault |
| --- | --- |
| Money costs | ✅ |
| Item costs | ❌ |
| Experience costs | ❌ |

---

## Can I disable vanilla beacons?

Yes.

Inside `beacon.yml`:

```yaml
vanilla-beacon:
  disable-vanilla: true
```

---

## Can I disable the vanilla beacon recipe?

Yes.

```yaml
vanilla-beacon:
  disable-recipe: true
```

---

## How do beacon ranges work?

Beacon range can be:

- Fixed
- Percentage-based
- Exponential
- Classified by power thresholds

Configured in:

```yaml
beacon:
  range-calculator:
```

---

## Why are my range particles very large?

Range particles use the beacon's real range value.

If your beacon has a range of 150 blocks, the particle circle will also render at 150 blocks.

This is normal behavior.

---

## Why do visual beams only appear on some pyramids?

This depends on the visual beam render mode.

```yaml
visual-beam:
  render-mode: AUTO
```

| Mode | Behavior |
| --- | --- |
| `AUTO` | Only custom block pyramids use visual beams |
| `ALWAYS` | All pyramids use visual beams |
| `CUSTOM_ONLY` | Only custom blocks render beams |

---

## Can players customize beam colors?

Yes.

Beam styles can be selected through the GUI and configured in:

```yaml
beam-styles:
```

---

## Can I add my own beam styles?

Yes.

Example:

```yaml
beam-styles:
  orange:
    name: "&6Orange"
    particle: DUST
    color: ORANGE
    size: 1.2
```

---

## Can I create custom effects?

Yes.

Effects are fully configurable inside `effects.yml`.

You can:

- Create potion effects
- Create advanced effects
- Configure custom costs
- Configure level scaling
- Configure power consumption

---

## Why are effects not working?

Common causes:

| Cause | Solution |
| --- | --- |
| Effect disabled | Set `enabled: true` |
| Beacon lacks power | Increase pyramid power |
| Effect not acquired | Purchase/unlock the effect |
| Player outside range | Move inside the beacon range |
| Vault missing | Install Vault for economy payments |

---

## Why does the beacon show "No power"?

The beacon pyramid does not provide enough configured power.

Check:

```yaml
beacon:
  power:
```

And verify the pyramid uses valid blocks.

---

## Can I use custom pyramid blocks?

Yes.

Example:

```yaml
custom-blocks:
  COPPER_BLOCK: 1
  REDSTONE_BLOCK: 1
  LAPIS_BLOCK: 2
```

---

## Can I disable protection systems?

Yes.

```yaml
protection:
  owner-only-interact: false
  owner-only-break: false
  protect-base-blocks: false
```

---

## How do trusted players work?

Trusted players can interact with the beacon depending on your configuration.

Trust is managed through the in-game GUI or commands.

---

## Can I change the GUI layout?

Yes.

All menus are fully configurable in:

```text
gui.yml
```

You can:

- Change layouts
- Move buttons
- Change materials
- Change actions
- Create new menus

---

## Can I translate NexusBeacon?

Yes.

Languages are stored inside:

```text
plugins/NexusBeacon/languages/
```

Example:

```text
es_cl.yml
en_us.yml
```

You can create your own language files.

---

## Can I use MySQL?

Yes.

Supported storage types:

| Storage | Supported |
| --- | --- |
| YAML | ✅ |
| SQLite | ✅ |
| MySQL/MariaDB | ✅ |

Configured in:

```text
config.yml
```

---

## Is NexusBeacon open source?

No.

NexusBeacon is proprietary source-available software.

The source code is visible for educational purposes and private server customization only.

You may:

- Learn from the code
- Modify the plugin for personal/private server use
- Configure and adapt it for your own server

You may NOT:

- Redistribute the plugin
- Sell the plugin
- Rent the plugin
- Reupload modified versions
- Clone the project and present it as your own
- Use substantial parts of the code in commercial products
- Sublicense or commercially exploit the project without explicit permission from the author

All rights remain reserved by the author.

See the LICENSE file for full details.

---

## Where can I report bugs?

Please use the GitHub Issues section of the repository.

Include:

- Minecraft version
- Server software
- NexusBeacon version
- Console errors
- Steps to reproduce

---

## Why does NexusBeacon use custom beams instead of vanilla beams?

Vanilla Minecraft beams are limited and cannot provide:

- Per-beacon styles
- Custom particles
- Custom colors
- Dynamic rendering modes

NexusBeacon visual beams allow full customization.

---

## Can I disable range particles but keep beams?

Yes.

Range particles and visual beams are separate systems.

You can disable range particles globally or per beacon without affecting beam rendering.

---

## Can I use NexusBeacon on survival servers?

Yes.

NexusBeacon was designed primarily for survival and SMP-style gameplay with configurable progression systems.

---

## Does NexusBeacon impact TPS?

NexusBeacon includes performance controls for:

- Crop boosts
- Furnace boosts
- Spawner boosts
- Particle systems

Most settings can be tuned inside:

```yaml
performance:
```

Paper/Purpur are strongly recommended for best performance.