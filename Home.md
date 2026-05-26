# Welcome to the NexusBeacon Wiki

![NexusBeacon GUI](https://dynacraft.cl/assets/img/nexubeacon_full_logo.png)

Welcome to the official NexusBeacon Wiki.

NexusBeacon is an advanced beacon system designed for modern Minecraft servers running Paper/Purpur 1.21+.

This plugin expands vanilla beacon mechanics with:

- Custom beacon effects
- Dynamic beacon power system
- Configurable effect upgrades
- Per-beacon visual beams
- Range particles
- Trust system
- Economy/item/experience payments
- GUI menus
- SQLite/MySQL/YAML storage support
- Multi-language support
- PlaceholderAPI support

---

# Requirements

## Supported software

- Paper 1.21+
- Purpur 1.21+
- Folia support is experimental
- Spigot may work, but is not officially recommended

## Optional dependencies

- Vault (required for economy payments)
- PlaceholderAPI
- WorldGuard compatibility supported by addons/hooks

---

# Installation

## 1. Download the plugin

Download the latest NexusBeacon `.jar` release.

---

## 2. Install the plugin

Place the `.jar` file inside your server `plugins/` folder.

Example:
```
/plugins/NexusBeacon.jar
```
---

## 3. Start the server

Start or restart your server.

NexusBeacon will automatically generate its configuration files.

Generated folders:
```
/plugins/NexusBeacon/
/plugins/NexusBeacon/languages/
/plugins/NexusBeacon/storage.yml
```

## 4. Configure the plugin

## Main configuration files

| File | Purpose |
| --- | --- |
| `config.yml` | General plugin configuration |
| `beacon.yml` | Beacon mechanics, power system, particles and visual beams |
| `effects.yml` | Beacon effects and upgrade settings |
| `gui.yml` | GUI layouts, buttons and menus |
| `languages/es_cl.yml` | Spanish language file |
| `languages/en_us.yml` | English language file |