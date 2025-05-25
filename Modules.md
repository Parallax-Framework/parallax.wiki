# Working with Modules

**Modules** in Parallax are self-contained, optional packages of functionality. They allow you to add or override systems without modifying the core schema. Modules can be as simple as a single Lua file, or as complex as a full subsystem with UI, config, entities, and networking.

---

## 🔧 Why Use Modules?

- ✅ Keep your schema organized and clean
- ✅ Enable/disable features without touching schema core
- ✅ Reuse logic across different schemas
- ✅ Improve maintainability and testability

---

## 🗂️ Folder Structure

Modules live in the `/modules/` folder inside your schema. Parallax supports:

- **Folder-based modules** with a `boot.lua` file
- **Single-file modules** using prefixes like `sh_`, `sv_`, or `cl_`

```

modules/
├── radio/
│   ├── boot.lua
│   ├── system/
│   ├── net/
│   └── ui/
└── sh_example.lua

````

---

## 📁 Folder-Based Modules

If your module needs multiple files or subfolders, use a folder and include a `boot.lua`.

**Example: `/modules/logger/boot.lua`**

```lua
MODULE.Name = "Logger"
MODULE.Description = "Logs events and player actions."
MODULE.Author = "Riggs"

function MODULE:Initialized()
    ax.util:Print("Logger module loaded.")
end
````

Subfolders are automatically loaded, including:

* `system/`
* `libraries/shared`, `libraries/server`, `libraries/client`
* `hooks/`
* `net/`
* `ui/`
* `entities/`
* `config/`
* `meta/`
* `languages/`

Use `sh_`, `sv_`, `cl_` prefixes inside these folders to control environment-specific logic.

---

## 📄 Single-File Modules

For lightweight features, just drop a file in `modules/` with the proper prefix.

**Example: `/modules/sh_announcer.lua`**

```lua
MODULE.Name = "Announcer"
MODULE.Description = "Broadcasts admin messages."

function MODULE:Broadcast(text)
    for _, ply in ipairs(player.GetAll()) do
        ply:ChatPrint("[Broadcast] " .. text)
    end
end
```

Single-file modules are best for simple logic like hooks, timers, or utility functions.

---

## 🧠 Accessing Module Data

All loaded modules are stored inside:

```lua
ax.module.stored
```

You can access a module by its folder name:

```lua
PrintTable(ax.module.stored["logger"])
```

---

## 📌 Tips

* Use `ax.util:LoadFile()` to include custom files
* You can override schema behavior from modules using hooks
* Never put core schema logic inside modules unless meant to be optional
* Use `libraries/external/` to separate third-party or complex helpers

---

Next: [Content Definitions](./Content-Definitions) — learn how to create factions, classes, and items.
