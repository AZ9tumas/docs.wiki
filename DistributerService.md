# DistributerService — System Guide


The **DistributerService** is a general-purpose **Knit service** that clones a template part (or picks randomly from a folder of variants) and places each clone at a **random position inside a defined region**. It is designed to be fully configurable so the same service can distribute starfish across the aquatic map, scatter coins around an island, or place any other collectible in any area of the game.


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `DistributerService.luau` | ServerStorage/Services | Knit service — core distribution logic (clone, position, cleanup) |
| `ActivityHubConfig.luau` | ReplicatedStorage | Configuration — contains `DistributerConfig` table used for starfish distribution |
| `Aquatic.luau` | ServerScriptService/NewGlobalEventManager/Events | Aquatic event module — calls `DistributerService:Distribute()` to scatter starfish |


## 2. How It Works


The service exposes a `Distribute(config)` method that:


1. Resolves the **template** (a single Instance or a Folder of variants).
2. Resolves the **region** — a `BasePart` whose `Position` and `Size` define the bounding box where clones can appear.
3. Resolves the **container** — the parent Instance for all clones (e.g. a Folder in Workspace).
4. For each clone (up to `Count`), picks a random template variant, clones it, and places it at a **random XZ position** inside the region bounding box with an optional **Y offset** and **random Y rotation**.
5. Returns a **distribution ID** (GUID) that can later be passed to `Clear()` to remove all clones.


### 2.1 Region Part


The region is any `BasePart` placed in the workspace. Its `Position` is the centre of the spawn area and its `Size` defines how far clones can spread on the X and Z axes. The part can be fully transparent and non-collidable — it is only used for its bounding box.


```
workspace
└── AquaticEvent
    ├── StarfishRegion (Part — transparent, defines spawn bounds)
    ├── Starfish (Folder — clones are parented here)
    ├── Map (the island geometry)
    ├── Portal / PortalLeave
    └── SpawnLocation
```


> **📝 Note:** The `StarfishRegion` part and the `Starfish` folder are Roblox instances in the game map. They are not stored as source files — they are referenced by path string in the configuration (e.g. `"Workspace.AquaticEvent.StarfishRegion"`).


## 3. Configuration


All fields are passed as a Lua table to `DistributerService:Distribute(config)`. String paths (e.g. `"Workspace.AquaticEvent.Starfish"`) are resolved at runtime, so you can also pass direct Instance references.


| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `Template` | Instance | One of Template / Templates | A single part or model to clone. |
| `Templates` | Instance \| string | One of Template / Templates | Folder of variants (or string path). A random child is picked for each clone. |
| `Region` | Instance \| string | Yes | BasePart whose Position + Size define the spawn bounding box. |
| `Container` | Instance \| string | Yes | Parent for all clones (e.g. a Folder in Workspace). |
| `Count` | number | No (default 10) | Number of clones to create. |
| `YOffset` | number | No (default 0) | Vertical offset above the region centre for each clone. |
| `RandomRotation` | boolean | No (default false) | Apply a random Y-axis rotation to each clone. |
| `NamePrefix` | string | No | Clone naming prefix ( `Prefix_1` , `Prefix_2` , …). Defaults to the template name. |


### 3.1 Example — Minimal Call


```lua
local Knit = require(game:GetService("ReplicatedStorage").Packages.Knit)
local DistributerService = Knit.GetService("DistributerService")

local id = DistributerService:Distribute({
    Template  = workspace.MyTemplate,           -- single part to clone
    Region    = workspace.MyRegionPart,          -- BasePart bounding box
    Container = workspace.MyFolder,              -- where clones go
    Count     = 30,
})

-- later, remove all clones
DistributerService:Clear(id)
```


### 3.2 Example — Folder of Variants with String Paths


```lua
local id = DistributerService:Distribute({
    Templates      = "ReplicatedStorage.Game.EventVFX.Starfish",
    Region         = "Workspace.AquaticEvent.StarfishRegion",
    Container      = "Workspace.AquaticEvent.Starfish",
    Count          = 50,
    YOffset        = 1,
    RandomRotation = true,
    NamePrefix     = "Starfish",
})
```


## 4. API Reference


### 4.1 `DistributerService:Distribute(config) → string`


Clones and positions parts according to `config`. Returns a **distribution ID** (GUID string) for later management.


### 4.2 `DistributerService:Clear(distributionId)`


Destroys every clone belonging to the given distribution and removes it from internal tracking.


### 4.3 `DistributerService:ClearAll()`


Destroys **all** active distributions at once.


### 4.4 `DistributerService:GetClones(distributionId) → {Instance}`


Returns the array of live clone Instances for a distribution. Useful for applying effects, connecting `.Touched` events, etc.


## 5. Starfish Generation (Aquatic Event)


The Aquatic Event uses the DistributerService to scatter starfish across the underwater island. This is the primary real-world example of the system and demonstrates how developers can reuse it for future updates.


### 5.1 How Starfish Are Generated


1. The **Aquatic event module** (`Events/Aquatic.luau`) runs when the aquatic portal opens.
2. It reads the `DistributerConfig` table from `ActivityHubConfig.luau`.
3. It calls `DistributerService:Distribute(ActivityHubConfig.DistributerConfig)` which:
  - Picks random starfish variants from `ReplicatedStorage.Game.EventVFX.Starfish`.
  - Clones each variant and positions it at a random spot inside the `StarfishRegion` bounding box.
  - Parents each clone into `Workspace.AquaticEvent.Starfish`.
4. Players walk into starfish → client-side touch detection fires the `ActivityHubCollect` remote → the **[ActivityHubService](ActivityHubEvent)** awards currency.
5. When the event ends (or a new run starts), `DistributerService:Clear(id)` removes all starfish.


### 5.2 Configuration in ActivityHubConfig


```lua
-- DistributerService config for starfish
ActivityHubConfig.DistributerConfig = {
    Templates      = "ReplicatedStorage.Game.EventVFX.Starfish",
    Region         = "Workspace.AquaticEvent.StarfishRegion",
    Container      = "Workspace.AquaticEvent.Starfish",
    Count          = 50,
    YOffset        = 1,
    RandomRotation = true,
    NamePrefix     = "Starfish",
}
```


To adjust the number of starfish or move the spawn area, simply edit these fields — no code changes needed.


### 5.3 Aquatic.luau Integration


```lua
local ActivityHubConfig = require(ReplicatedStorage.ActivityHubConfig)

-- ID for cleanup on next run
local currentDistributionId = nil

function Aquatic.run(mainScript)
    -- … portal setup …

    -- Distribute starfish
    local DistributerService = Knit.GetService("DistributerService")
    if currentDistributionId then
        DistributerService:Clear(currentDistributionId)
    end
    currentDistributionId = DistributerService:Distribute(ActivityHubConfig.DistributerConfig)
end
```


> **⚠️ Important:** The `StarfishRegion` part must exist in `Workspace.AquaticEvent` for the distribution to work. It should be a transparent, non-collidable `Part` sized and positioned to cover the area where starfish should appear. If the region or container cannot be found at runtime, the service will error.


## 6. Reusing for Other Updates


To distribute a **different item** in a **different area**, create a new config table and call `Distribute()`:


```lua
-- Example: scatter coins on a desert island
local coinDistId = DistributerService:Distribute({
    Template       = ReplicatedStorage.Game.CoinTemplate,
    Region         = workspace.DesertIsland.CoinRegion,
    Container      = workspace.DesertIsland.Coins,
    Count          = 80,
    YOffset        = 0.5,
    RandomRotation = true,
    NamePrefix     = "Coin",
})

-- Clean up when the event ends
DistributerService:Clear(coinDistId)
```


Multiple independent distributions can coexist — each gets its own ID and can be cleared separately.


> **📝 Note:** **Tip:** Store the config table in your event's config module (just like `ActivityHubConfig.DistributerConfig`) so designers can tweak counts, regions, and templates without editing service code.
