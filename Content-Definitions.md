# Content Definitions

In Parallax, all schema-specific gameplay content — such as factions, classes, and items — is defined through structured Lua files inside designated schema folders. These definitions control what players can play as, what items exist in the world, and what properties those items or roles have.

---

## 📁 Folder Overview

Within your schema directory:

```

schema/
├── factions/       # Faction definitions
├── classes/        # Class definitions tied to factions
└── items/          # Item definitions

```

Each content file must follow a naming convention (`sh_*.lua`) to be included automatically.

---

## 🏳️ Factions

Factions define major playable groups (e.g., Citizens, Scientists, Military).

**File location:**
```

schema/factions/sh_citizen.lua

````

**Example:**

```lua
FACTION_CITIZEN = ax.faction:Register({
    Name = "Citizen",
    Description = "Regular urban residents living under Combine rule.",
    Color = Color(120, 120, 120),
    IsDefault = true,

    Image = "gamepadui/hl2/chapter1",

    Models = {
        "models/Humans/Group01/Male_01.mdl",
        "models/Humans/Group01/Female_01.mdl",
        -- Add more as needed
    }
})
````

### Faction Fields

| Field         | Description                                                                         |
| ------------- | ----------------------------------------------------------------------------------- |
| `Name`        | Display name of the faction                                                         |
| `Description` | Optional lore/help text shown in UI                                                 |
| `Color`       | Color used in the UI or player lists                                                |
| `IsDefault`   | If player's are allowed to create a character without a whitelist on this faction.  |
| `Image`       | Visual Banners when creating a character.                                           |
| `Models`      | List of available models for this faction                                           |

---

## 🧍 Classes

Classes represent specific roles *within* a faction, like "Worker", "Medic", or "Engineer".

**File location:**

```
schema/classes/sh_citizen_standard.lua
```

**Example:**

```lua
CLASS_CITIZEN = ax.class:Register({
    Name = "Citizen",
    Faction = FACTION_CITIZEN,
    IsDefault = true, -- Character start's with this class, only one class can have this or bugs might occur.

    CanSwitchTo = function(ply)
        return false -- Disallows manual switching
    end
})
```

### Class Fields

| Field         | Description                                       |
| ------------- | ------------------------------------------------- |
| `Name`        | Class name                                        |
| `Faction`     | The faction this class belongs to                 |
| `IsDefault`   | Whether this is the default class in that faction |
| `CanSwitchTo` | Optional function to control switching logic      |

You may define additional behavior such as loadouts, spawnpoints, or logic hooks inside class files.

---

## 📦 Items

Items in Parallax are Lua-defined objects that can be interacted with in an inventory system. Each item file represents a single item and supports behavior like use, drop, equip, combine, and more.

### 🗃️ File Location

Create item files inside:

```
schema/items/
```


**Example File location:**

```
schema/items/sh_scrap_metal.lua
```

**Example File contents:**

```lua
ITEM.Name = "Scrap Metal"
ITEM.Description = "Useful for crafting or selling."
ITEM.Category = "Junk"
ITEM.Model = Model("models/gibs/metal_gib4.mdl")
ITEM.Weight = 0.7
```

#### Item Fields

| Field         | Description                            |
| ------------- | -------------------------------------- |
| `Name`        | Display name of the item               |
| `Description` | Tooltip or inventory description       |
| `Category`    | Grouping (e.g. Weapons, Medical, Junk) |
| `Model`       | World and inventory model path         |
| `Weight`      | Weight used in inventory systems       |

Here's an updated, more detailed explanation for the **Item Definition** section of your documentation, using the `Weapon Base` item as an example:

---


Each item file must be named with the `sh_` prefix to ensure it loads properly, e.g.:

```
sh_weapons.lua
```

---

### 🔫 Weapon Item Example

```lua
ITEM.Name = "Pistol"
ITEM.Description = "A standard sidearm, effective at close to medium range."
ITEM.Category = "Weapons"
ITEM.Model = Model("models/weapons/w_pistol.mdl")

ITEM.Weight = 1.5

ITEM.WeaponClass = "weapon_pistol"
```

This defines a basic weapon item with an associated weapon entity (`weapon_pistol`) that can be given to players.

---

### 🎯 Action System

Parallax uses the `ITEM.Actions` table to define interactions players can perform on items.

#### Equip Action

```lua
ITEM.Actions.Equip = {
    Name = "Equip",
    Description = "Equip the pistol.",

    OnRun = function(this, item, client)
        local weapon = client:Give(item.WeaponClass)
        if (!IsValid(weapon)) then return end

        local owWeapons = client:GetRelay("weapons", {})
        owWeapons[item.WeaponClass] = item:GetID()
        client:SetRelay("weapons", owWeapons)

        client:SelectWeapon(item.WeaponClass)
        item:SetData("equipped", true)

        return true
    end,

    OnCanRun = function(this, item, client)
        local owWeapons = client:GetRelay("weapons", {})
        return !owWeapons[item.WeaponClass] and !client:HasWeapon(item.WeaponClass)
    end
}
```

This gives the weapon to the player, marks it as equipped using `SetData`, and stores its ownership with `client:SetRelay`.

#### Unequip Action

```lua
ITEM.Actions.EquipUn = {
    Name = "Unequip",
    Description = "Unequip the pistol.",

    OnRun = function(this, item, client)
        client:StripWeapon(item.WeaponClass)
        client:SelectWeapon("ax_hands")

        local owWeapons = client:GetRelay("weapons", {})
        owWeapons[item.WeaponClass] = nil
        client:SetRelay("weapons", owWeapons)

        item:SetData("equipped", false)

        return true
    end,

    OnCanRun = function(this, item, client)
        local owWeapons = client:GetRelay("weapons", {})
        local owWeaponID = owWeapons[item.WeaponClass]
        return owWeaponID and client:HasWeapon(item.WeaponClass) and owWeaponID == item:GetID()
    end
}
```

This removes the weapon and clears its tracked state. The `OnCanRun` logic ensures only equipped weapons can be unequipped.

---

### 📉 Hooking Events

You can use `ITEM:Hook()` to attach logic to framework events, like when the item is dropped:

```lua
ITEM:Hook("Drop", function(item, client)
    if ( client:HasWeapon(item.WeaponClass) ) then
        client:StripWeapon(item.WeaponClass)
        client:SelectWeapon("ax_hands")

        local owWeapons = client:GetRelay("weapons", {})
        owWeapons[item.WeaponClass] = nil
        client:SetRelay("weapons", owWeapons)

        item:SetData("equipped", false)
    end
end)
```

---

### 🔄 Caching State

Use `ITEM:OnCache()` to prepare item data when it's loaded into memory:

```lua
function ITEM:OnCache()
    self:SetData("equipped", self:GetData("equipped", false))
end
```

This ensures consistent internal state for things like UI or logic checks.

---

### ✅ Summary

* Use `ITEM.Actions` to define context menu behavior.
* Use `client:GetRelay()` and `client:SetRelay()` to track ownership or state.
* Items are powerful: they support persistent data, events, conditions, and full player interaction.
* Always handle cleanup on drop or unequip to prevent duplicating weapons.

---

## 📌 Tips

* Use one file per faction/class/item for cleanliness.
* `FACTION_` and `CLASS_` variables are globally accessible.

---

Next: [Hooks & Events](./Hooks) — learn how to interact with and extend core framework behavior.
