# Database & Config

Parallax features a hybrid database layer that supports both **SQLite** and **MySQL** through its internal wrapper. This allows schema developers to work with persistent data without worrying about database engine specifics.

---

## 🧠 Overview

All database interaction in Parallax is handled through the `ax.database` library. Depending on server configuration, it will automatically use either:

- **SQLite** (default; no setup required)
- **MySQL** (if configured via MySQLOO)

---

## 🔧 Setup

### Default (SQLite)

No setup is needed. Parallax will store data in `sv.db` within the garry's mod files itself.

### MySQL (Optional)

To enable MySQL:

1. Install the MySQLOO module on your server.
2. Configure your schema with:

```lua
ax.database:Initialize({
    host = "127.0.0.1",
    port = 3306,
    username = "root",
    password = "",
    database = "parallax"
})
````

Place this in `schema/database.lua` if it exists, if it doesn't create a new lua file and insert it with your database details.

---

## 📁 Schema Table Usage

Schemas can register their own data tables for things like characters, player data, or custom systems.

### Example: Loading Player Data

```lua
ax.database:LoadRow("ax_players", "steamid", client:SteamID64(), function(data)
    if ( data ) then
        client:SetDBVar("last_login", os.time())
        client:SaveDB()
    end
end)
```

---

## 🔄 Saving Data

Use `SetDBVar` and `SaveDB`:

```lua
client:SetDBVar("money", 200)
client:SaveDB()
```

These automatically update the player’s row in the `ax_players` table.

---

## ➕ Registering Tables

Parallax allows you to define your own tables:

```lua
ax.database:RegisterTable("my_table", {
    id = "INTEGER PRIMARY KEY AUTOINCREMENT",
    steamid = "TEXT",
    data = "TEXT"
})
```

Do this inside `SCHEMA:PostDatabaseTablesLoaded()` or a module’s `MODULE:PostDatabaseTablesLoaded()`.

---

## 📄 Example Use Case

Tracking player ranks:

```lua
ax.database:RegisterTable("ranks", {
    steamid = "TEXT PRIMARY KEY",
    rank = "TEXT",
    updated_at = "INTEGER"
})
```

Saving a rank:

```lua
ax.database:Update("ranks", {
    steamid = client:SteamID64(),
    rank = "Enlisted",
    updated_at = os.time()
}, "steamid = " .. client:SteamID664())
```

---

## 🗺️ Map Configuration

Per-map settings can be created inside:

```
schema/config/maps/gm_construct.lua
```

Example:

```lua
ax.config:SetDefault("mainmenu.pos", Vector(1075.1514892578, 5697.61328125, 2065.0930175781))
ax.config:SetDefault("mainmenu.ang", Angle(19.0080909729, -134.59184265137, 0))
ax.config:SetDefault("mainmenu.fov", 75)
```

These are automatically loaded and accessible via:

```lua
ax.config:Get("mainmenu.pos") -- Only the pos for example.
```

You can modify these with `ax.config:Set(key, value)` or reload them with:

```lua
ax.config:Reset(key)
```

---

## 📌 Tips

* Always validate player data before trusting it.
* Avoid saving large JSON blobs inside SQL unless necessary.
* Use the `ax.relay` system to mirror data across client/server without frequent queries.

---

Next: [Admin System](./Admin-System) (coming soon).
