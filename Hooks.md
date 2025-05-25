# Hooks & Events

Hooks are a fundamental part of Garry's Mod's architecture, allowing developers to execute code in response to specific events. Parallax integrates seamlessly with this system, enabling schema and module developers to define and manage hooks efficiently.

---

## 🔧 Understanding Hooks in Garry's Mod

In Garry's Mod, hooks are functions that are called when certain events occur. You can register a hook using `hook.Add`:

```lua
hook.Add("EventName", "UniqueIdentifier", function(args)
    -- Your code here
end)
````

* **EventName**: The name of the event you want to hook into.
* **UniqueIdentifier**: A unique name for your hook to prevent conflicts.
* **function(args)**: The function to execute when the event occurs.

For example, to print a message every time a player spawns:

```lua
hook.Add("PlayerSpawn", "PrintPlayerSpawn", function(client)
    print(client:Name() .. " has spawned.")
end)
```

You can also define hooks within the `GM` (gamemode) table:

```lua
function GM:PlayerSpawn(client)
    print(client:Name() .. " has spawned.")
end
```

Hooks added via `hook.Add` are called before the corresponding `GM:` function.

---

## 🧩 Hooks in Parallax

Parallax allows you to define hooks directly within your schema or modules using method definitions. This approach keeps your code organized and leverages Lua's metatable system.

### Schema Hooks

Define hooks in your schema by adding methods to the `SCHEMA` table:

```lua
function SCHEMA:PlayerSpawn(client)
    print("[Schema] " .. client:Name() .. " has spawned.")
end
```

This method will be called automatically when the `PlayerSpawn` event occurs.

### Module Hooks

Similarly, define hooks in your modules by adding methods to the `MODULE` table:

```lua
function MODULE:PlayerSpawn(client)
    print("[Module] " .. client:Name() .. " has spawned.")
end
```

This keeps module-specific logic encapsulated within the module.

---

## 🔄 Creating Custom Events

You can create and trigger your own custom events using `hook.Run`:

```lua
-- Define a hook
hook.Add("MyCustomEvent", "HandleMyCustomEvent", function(data)
    print("Custom event triggered with data: " .. data)
end)

-- Or define one like so
function SCHEMA:MyCustomEvent(data)
    print("Custom event triggered with data: " .. data)
end

-- Or like this
function MODULE:MyCustomEvent(data)
    print("Custom event triggered with data: " .. data)
end

-- And trigger the custom event inside of a command or function
hook.Run("MyCustomEvent", "SampleData")
```

This allows other parts of your code or other addons to respond to events you define.

---

## 📝 Best Practices

* **Unique Identifiers**: Always use unique identifiers for your hooks to avoid conflicts.
* **Avoid Overriding**: Prefer using `hook.Add` over overriding existing functions to maintain compatibility.
* **Documentation**: Keep your hooks well-documented for maintainability.

By understanding and utilizing hooks effectively, you can create responsive and modular code within the Parallax framework.

---

Next: [Database & Config](./Database) — learn how to store and load data with SQLite or MySQL.