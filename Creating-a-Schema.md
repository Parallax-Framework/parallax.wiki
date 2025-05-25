# Creating a Schema

Schemas are the core of Parallax. They define your gamemode’s logic, structure, content, and bootstrapping. This page explains how to create your own schema from scratch using the Skeleton Schema.

---

## 📁 Folder Setup

1. Navigate to your `garrysmod/gamemodes/` directory.
2. Copy the `parallax-skeleton` folder and rename it to your schema’s name:
```

parallax-yourproject

````

3. Inside `schema/boot.lua`, update the metadata:

```lua
SCHEMA.Name = "Your Project Name"
SCHEMA.Description = "A roleplay schema based on Parallax."
SCHEMA.Author = "Your Name"
````

---

## 🧱 Schema Structure

```
schema/
├── boot.lua              # Main schema definition
├── factions/             # Faction files
├── classes/              # Class definitions per faction
├── items/                # Item definitions
├── config/maps/          # Optional per-map config
├── libraries/            # Shared/client/server schema logic
├── system/               # Schema-specific systems
├── net/                  # Net message definitions
└── ui/                   # Derma or VGUI files
```

Everything inside `schema/` is loaded automatically by Parallax based on its folder structure and naming conventions.

---

## 📦 Adding Content

Create your content using Parallax APIs:

* Factions → `schema/factions/sh_example.lua`
* Classes → `schema/classes/sh_example.lua`
* Items → `schema/items/sh_example.lua`

**Example: Faction**

```lua
FACTION_EXAMPLE = ax.faction:Register({
    Name = "Example Faction",
    Color = Color(255, 200, 50),
    IsDefault = true
})
```

**Example: Item**

```lua
ITEM.Name = "Example Item"
ITEM.Description = "This is a test item."
ITEM.Model = "models/props_junk/PopCan01a.mdl"
ITEM.Weight = 1
```

---

## 🧩 Adding Modules

If your schema needs extra systems (e.g. radios, logging, wounds), place them in the `/modules/` folder.

Parallax auto-loads modules with `boot.lua` (folder-based) or `sh_`, `sv_`, `cl_` prefixes (single-file).

**Example:**

```
modules/
└── mymodule/
    └── boot.lua
```

```lua
MODULE.Name = "MyModule"
MODULE.Description = "Test module."

function MODULE:Initialized()
    ax.util:Print("Module loaded.")
end
```

---

## 🧪 Testing Your Schema

1. Add launch parameter:

   ```
   +gamemode parallax-yourproject
   ```

2. Join your server! It's that easy!

---

Continue to [Modules](./Modules) to learn how to build self-contained features.
