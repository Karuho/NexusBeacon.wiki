
NexusBeacon supports multiple storage systems depending on your server size and requirements.

Storage type can be configured inside:

```yaml
storage:
  type: YAML
```

---

## Available Storage Types

| Type | Description | Recommended For |
| --- | --- | --- |
| `YAML` | Stores all beacon data inside `plugins/NexusBeacon/storage.yml`. | Small servers, testing and development. |
| `SQLITE` | Stores data inside a local SQLite database file. | Medium servers wanting cleaner local storage without external databases. |
| `MYSQL` | Stores data inside a MySQL/MariaDB database. | Large servers, networks and external synchronization setups. |

---

## YAML Storage

YAML storage is enabled by default.

Example:

```yaml
storage:
  type: YAML
```

Data will be saved in:

```text
/plugins/NexusBeacon/storage.yml
```

### Advantages

- Simple setup
- No database required
- Easy to edit manually

### Disadvantages

- Not ideal for large networks
- Less scalable with very high beacon counts

---

## SQLite Storage

SQLite uses a local database file stored directly inside the plugin folder.

Example:

```yaml
storage:
  type: SQLITE
```

Generated database file:

```text
/plugins/NexusBeacon/nexusbeacon.db
```

### Advantages

- Better organization than YAML
- No external database needed
- Good performance for most servers

### Disadvantages

- Not intended for multi-server synchronization

---

## MySQL Storage

MySQL/MariaDB storage is recommended for large servers and networks.

Example:

```yaml
storage:
  type: MYSQL

mysql:
  host: localhost
  port: 3306
  database: nexusbeacon
  username: root
  password: password
```

### Advantages

- Best scalability
- External database support
- Suitable for networks and advanced setups

### Disadvantages

- Requires database configuration
- Slightly more complex setup

---

## Recommendations

| Server Type | Recommended Storage |
| --- | --- |
| Small private server | `YAML` |
| Survival server | `SQLITE` |
| Large server/network | `MYSQL` |

---

## Migrating Storage

NexusBeacon supports storage migration between providers.

Example:

```text
/nb storage migrate YAML SQLITE
```

Another example:

```text
/nb storage migrate SQLITE MYSQL
```

Always create backups before migrating storage systems.