Beacon effects are configured inside `effects.yml`.

NexusBeacon supports potion-based effects and custom advanced effects.

---

## Basic Effect Structure

```yaml
effects:
  speed:
    enabled: true
    display-name: "&bSpeed"
    description:
      - "&7Grants speed inside the beacon range."
    icon: DIAMOND_BOOTS
    type: POTION
    potion: SPEED
    target: PLAYERS
    amplifier-per-level: 1
    duration-ticks: 100
    max-level: 3
    power-consumption: 2
```

| Option | Description |
| --- | --- |
| `enabled` | Enables or disables the effect. |
| `display-name` | Name shown in GUI. |
| `description` | Lore description shown in GUI. |
| `icon` | Item material used as GUI icon. |
| `type` | Effect type. |
| `potion` | PotionEffectType used by potion effects. |
| `target` | Target affected by the effect. |
| `amplifier-per-level` | Potion amplifier gained per level. |
| `duration-ticks` | Potion duration in ticks. |
| `max-level` | Maximum upgrade level. |
| `power-consumption` | Beacon power consumed by this effect. |

---

## Targets

| Target | Description |
| --- | --- |
| `PLAYERS` | Affects players inside the beacon range. |
| `MONSTERS` | Affects hostile mobs inside the beacon range. |

---

## Cost Types

NexusBeacon supports different payment types.

| Type | Description |
| --- | --- |
| `ITEM` | Requires a Minecraft item. |
| `EXP_LEVEL` | Requires player experience levels. |
| `VAULT_MONEY` | Requires money through Vault economy. |

---

## Simple Cost Format

Simple costs are defined directly inside the effect.

```yaml
costs:
  acquire:
    options:
      diamond:
        type: ITEM
        material: DIAMOND
        amount: 8
      exp:
        type: EXP_LEVEL
        amount: 20
      money:
        type: VAULT_MONEY
        amount: 5000

  upgrade:
    options:
      diamond:
        type: ITEM
        material: DIAMOND
        amount-per-level: 8
      exp:
        type: EXP_LEVEL
        amount-per-level: 15
      money:
        type: VAULT_MONEY
        amount-per-level: 3000
```

| Field | Description |
| --- | --- |
| `acquire` | Cost used to unlock the effect. |
| `upgrade` | Cost used to upgrade the effect. |
| `amount` | Fixed cost amount. |
| `amount-per-level` | Cost multiplied by the target level. |

---

## Advanced Level Cost Format

Advanced costs can be defined per level.

```yaml
levels:
  1:
    enabled: true
    power-consumption: 3
    costs:
      acquire:
        options:
          money:
            type: VAULT_MONEY
            amount: 1000

  2:
    enabled: true
    power-consumption: 5
    costs:
      upgrade:
        options:
          money:
            type: VAULT_MONEY
            amount: 3500
```

This allows every level to have exact values and exact costs.

---

## Cost Priority

NexusBeacon uses this priority:

| Priority | Source |
| --- | --- |
| 1 | `levels.<level>.costs.<action>` |
| 2 | `costs.<action>` |

If a level-specific cost exists, it is used first.  
If not, NexusBeacon falls back to the global cost.

---

## Custom Effect Types

NexusBeacon includes advanced custom effect types.

| Type | Description |
| --- | --- |
| `CROP_BOOST` | Speeds up crop growth. |
| `BURNER` | Sets hostile mobs on fire. |
| `DAMAGE_FIELD` | Damages hostile mobs. |
| `GRAVITY_WELL` | Pulls hostile mobs toward the beacon. |
| `BLOCK_PROCESS_BOOST` | Speeds up furnaces, blast furnaces or smokers. |
| `SPAWNER_BOOST` | Reduces nearby spawner delay. |

---

## Block Process Boost Example

```yaml
furnace_boost:
  enabled: true
  display-name: "&6Furnace Booster"
  icon: FURNACE
  type: BLOCK_PROCESS_BOOST
  target-blocks:
    - FURNACE
  max-level: 3
```

| Option | Description |
| --- | --- |
| `target-blocks` | Blocks affected by the effect. |
| `speed-up-time` | Processing speed bonus. |
| `fuel-speed-up-time` | Fuel processing speed bonus. |

---

## Spawner Boost Example

```yaml
spawner_boost:
  enabled: true
  display-name: "&5Spawner Booster"
  icon: SPAWNER
  type: SPAWNER_BOOST
  max-level: 5
```

| Option | Description |
| --- | --- |
| `speed-up-percentage` | Percentage used to reduce spawner delay. |
| `cooldown-ticks` | Cooldown between boost applications. |

---

## Notes

- Economy payments require Vault and an economy plugin.
- Invalid materials or potion names will be reported in console.
- Disabled levels cannot be purchased or upgraded.
- Power consumption should be balanced with your beacon power configuration.