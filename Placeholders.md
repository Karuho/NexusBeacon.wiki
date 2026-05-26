# Internal Placeholders

NexusBeacon includes internal placeholders that can be used in GUIs, lore, messages and other configurable sections.

---

## Beacon Placeholders

| Placeholder | Description |
| --- | --- |
| `%beacon_id%` | Beacon unique identifier. |
| `%beacon_owner%` | Beacon owner name. |
| `%active_effects%` | Amount of active effects on the beacon. |
| `%beacon_world%` | World where the beacon is located. |
| `%beacon_x%` | Beacon X coordinate. |
| `%beacon_y%` | Beacon Y coordinate. |
| `%beacon_z%` | Beacon Z coordinate. |
| `%beacon_location%` | Formatted beacon location. |
| `%beacon_range%` | Current beacon range. |
| `%beacon_level%` | Current beacon level. |
| `%protect_base_blocks%` | Whether base protection is enabled. |
| `%beam_style%` | Current visual beam style. |

---

## Effect Placeholders

| Placeholder | Description |
| --- | --- |
| `%effect_id%` | Internal effect identifier. |
| `%effect_name%` | Effect display name. |
| `%effect_type%` | Effect category/type. |
| `%effect_status%` | Current effect status. |
| `%effect_level%` | Current effect level. |
| `%effect_max_level%` | Maximum upgrade level. |
| `%effect_power%` | Power consumption of the effect. |

---

## Player Placeholders

| Placeholder | Description |
| --- | --- |
| `%player%` | Player name. |
| `%player_uuid%` | Player UUID. |
| `%player_world%` | Player current world. |
| `%player_level%` | Player experience level. |
| `%player_exp%` | Player total experience. |
| `%player_health%` | Current player health. |
| `%player_max_health%` | Maximum player health. |
| `%player_gamemode%` | Current player gamemode. |

---

## Server Placeholders

| Placeholder | Description |
| --- | --- |
| `%plugin_name%` | Plugin name. |
| `%plugin_version%` | Current plugin version. |
| `%server_name%` | Server name. |
| `%server_version%` | Server software version. |

---

## Example Usage

Example lore configuration:

```yaml
lore:
  - "&7Owner: &f%beacon_owner%"
  - "&7Range: &f%beacon_range%"
  - "&7Effects: &f%active_effects%"
```

Example GUI title:

```yaml
title: "&bNexusBeacon &8- &f%player%"
```

# External Placeholders

NexusBeacon includes PlaceholderAPI support for external plugins such as:

- DecentHolograms
- DeluxeMenus
- TAB
- Scoreboard plugins
- Chat plugins
- Other PlaceholderAPI compatible plugins

---

## Plugin Placeholders

| Placeholder | Description |
| --- | --- |
| `%nexusbeacon_plugin_name%` | Plugin name. |
| `%nexusbeacon_plugin_version%` | Current plugin version. |

---

## Player Placeholders

| Placeholder | Description |
| --- | --- |
| `%nexusbeacon_player%` | Player name. |
| `%nexusbeacon_player_uuid%` | Player UUID. |

---

## Beacon Placeholders

| Placeholder | Description |
| --- | --- |
| `%nexusbeacon_beacon_id%` | Beacon identifier. |
| `%nexusbeacon_beacon_unique_id%` | Beacon unique UUID identifier. |
| `%nexusbeacon_beacon_owner%` | Beacon owner name. |
| `%nexusbeacon_active_effects%` | Amount of active effects. |
| `%nexusbeacon_beacon_world%` | Beacon world name. |
| `%nexusbeacon_beacon_x%` | Beacon X coordinate. |
| `%nexusbeacon_beacon_y%` | Beacon Y coordinate. |
| `%nexusbeacon_beacon_z%` | Beacon Z coordinate. |
| `%nexusbeacon_beacon_location%` | Formatted beacon location. |
| `%nexusbeacon_beacon_range%` | Current beacon range. |
| `%nexusbeacon_beacon_level%` | Current beacon level. |
| `%nexusbeacon_trusted_players%` | Amount of trusted players. |
| `%nexusbeacon_protect_base_blocks%` | Whether base protection is enabled. |
| `%nexusbeacon_beam_style%` | Current beam style. |
| `%nexusbeacon_range_particle_type%` | Current range particle type. |
| `%nexusbeacon_range_particles_enabled%` | Whether range particles are enabled. |

---

## Notes

- Beacon placeholders use the nearest NexusBeacon relative to the player.
- If no beacon is found nearby, placeholders may return empty values.
- Some placeholders require the player to be online.
