NexusBeacon includes a layout-based GUI system configured from `gui.yml`.

Each menu uses rows of characters to define where items should appear.

---

## Layout System

Each line represents one inventory row.

Each character represents either an item, a filler, or an empty slot.

Example:

```yaml
layout:
  - "#########"
  - "#.......#"
  - "#..E.S..#"
  - "#.......#"
  - "#########"
  - "####C####"
```

---

## Special Characters

| Character | Description |
| --- | --- |
| `#` | Decoration or filler item. |
| `.` | Empty slot. |

Other characters are custom item keys defined under `items`.

Example:

| Character | Meaning |
| --- | --- |
| `E` | Effects button. |
| `S` | Settings button. |
| `C` | Close button. |
| `B` | Back button. |

---

## Menu Titles

```yaml
titles:
  main: "&8NexusBeacon"
  effects: "&8NexusBeacon - Effects"
  settings: "&8NexusBeacon - Settings"
  trust: "&8NexusBeacon - Trust"
  payment-acquire: "&8NexusBeacon - Acquire"
  payment-upgrade: "&8NexusBeacon - Upgrade"
```

---

## Menu Structure

A menu is defined inside:

```yaml
menus:
  main:
    title: "&8NexusBeacon"
```

Each menu can contain:

| Section | Description |
| --- | --- |
| `title` | Inventory title. |
| `layout` | Visual layout of the menu. |
| `items` | Items used by the layout. |
| `dynamic` | Dynamic item placeholders, such as effect slots. |

---

## Item Example

```yaml
items:
  E:
    material: BEACON
    name: "&bEffects"
    lore:
      - "&7Active effects: &f%active_effects%"
      - "&eClick to open."
    action: "open:effects"
```

| Option | Description |
| --- | --- |
| `material` | Bukkit/Paper material name. |
| `name` | Item display name. |
| `lore` | Item lore lines. |
| `action` | Action executed when clicked. |

---

## Available Actions

| Action | Description |
| --- | --- |
| `close` | Closes the current menu. |
| `open:<menu>` | Opens another registered menu. |
| `beam-style:<style>` | Changes the beacon visual beam style. |

Examples:

```yaml
action: "close"
```

```yaml
action: "open:effects"
```

```yaml
action: "open:main"
```

```yaml
action: "beam-style:aqua"
```

---

## Dynamic Effect Slots

The effects menu can use dynamic slots.

```yaml
dynamic:
  E: effects
```

Example layout:

```yaml
layout:
  - "#########"
  - "#EEEEEEE#"
  - "#EEEEEEE#"
  - "#EEEEEEE#"
  - "#########"
  - "####B####"
```

This means all `E` slots will be filled automatically with available effects.

---

## Beam Style Menu Example

```yaml
beam-style:
  title: "&8NexusBeacon - Beams"
  layout:
    - "#########"
    - "#.......#"
    - "#.A.R.G.#"
    - "#...P...#"
    - "#########"
    - "####B####"

  items:
    A:
      material: LIGHT_BLUE_DYE
      name: "&bAqua"
      action: "beam-style:aqua"

    R:
      material: RED_DYE
      name: "&cRed"
      action: "beam-style:red"

    G:
      material: LIME_DYE
      name: "&aGreen"
      action: "beam-style:green"

    P:
      material: PURPLE_DYE
      name: "&dPurple"
      action: "beam-style:purple"
```

---

## Supported Placeholders

GUI items can use NexusBeacon internal placeholders.

Example:

```yaml
lore:
  - "&7Active effects: &f%active_effects%"
  - "&7Beam Style: &f%beam_style%"
```

See the Placeholders page for the full list.