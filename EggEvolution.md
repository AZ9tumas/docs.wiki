# Egg Evolution — System Guide


The **Egg Evolution** system allows players to upgrade eggs through a timed evolution process. Players place an egg into an **Evolution Machine** on their plot, wait for a configurable duration, then collect the result — which may be a **higher-tier egg** (success) or a **lower-tier egg** (failure). Evolution data is persisted in the player's DataStore profile, so timers continue even while the player is offline.

Each player's plot has **multiple Evolution Machine models** located in a shared workspace folder. The first machine is free; additional machines can be purchased with Robux. All machines operate independently, allowing **concurrent evolutions**.


## 1. Architecture Overview


```
EggEvolutionConfig.luau (ReplicatedStorage — all configurable settings)
        ↓
EggEvolutionInfo.luau (ReplicatedStorage/Info — egg path, costs, times, chances)
        ↓
EggEvolutionService.luau (ServerStorage/Services — Knit service, all server logic)
        ↓
EggEvolutionClient.client.luau (StarterPlayer — client UI, prompt handling)
        ↓
StoreManager/init.server.luau (ServerScriptService — DevProduct receipt processing)
```


To change paths, limits, or the unlock product ID, **only edit `EggEvolutionConfig.luau`**. To change egg progression (times, costs, success rates), edit `EggEvolutionInfo.luau`.


## 2. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `EggEvolutionConfig.luau` | ReplicatedStorage | Central config — paths, model limits, unlock product ID |
| `EggEvolutionInfo.luau` | ReplicatedStorage/Info | Egg evolution path, per-egg settings (Time, Cost, SuccessChance, ProductIds) |
| `EggEvolutionService.luau` | ServerStorage/Services | Knit service — initialization, start/finish/accept/cancel, skip, protection, unlock |
| `EggEvolutionClient.client.luau` | StarterPlayer/StarterPlayerScripts | Client — proximity prompt setup, UI interaction, Robux purchase prompts |
| `StoreManager/init.server.luau` | ServerScriptService/StoreManager | DevProduct receipt handler — delegates to EggEvolutionService for skip/protection/unlock |
| `Manager.luau` (DataService) | ServerStorage/Services | Player profile template — `EggEvolutions = {}` field |


## 3. Workspace Layout


Evolution machines are located under `workspace.Map.EggEvolutions`, organized by plot:


```
workspace
└── Map
    └── EggEvolutions
        ├── EggEvolution1/           (Plot 1's machines)
        │   ├── EggEvolution1        (Model — free, always unlocked)
        │   ├── EggEvolution2        (Model — purchasable)
        │   ├── EggEvolution3        (Model — purchasable)
        │   ├── EggEvolution4        (Model — purchasable)
        │   ├── EggEvolution5        (Model — purchasable)
        │   └── EggEvolution6        (Model — purchasable)
        ├── EggEvolution2/           (Plot 2's machines)
        │   ├── EggEvolution1
        │   └── ...
        ├── EggEvolution3/           (Plot 3's machines)
        │   └── ...
        ├── EggEvolution4/           (Plot 4's machines)
        │   └── ...
        ├── EggEvolution5/           (Plot 5's machines)
        │   └── ...
        └── EggEvolution6/           (Plot 6's machines)
            └── ...
```


**Path pattern:** `workspace.Map.{BasePath}.{PlotFolderPrefix}{PlotIndex}.{ModelPrefix}{ModelIndex}`

For example, plot 3's second machine is at:
`workspace.Map.EggEvolutions.EggEvolution3.EggEvolution2`


### Model Internal Structure

Each `EggEvolution{N}` model has the following children:


```
EggEvolution1 (Model)
├── Display (Folder)
│   ├── DisplayPart (Part)
│   │   ├── Value (NumberValue — finish time for countdown)
│   │   └── SurfaceGui
│   │       └── Main (Frame)
│   │           └── TitleInfo (TextLabel — status text)
│   └── ActionPart (Part)
│       └── ProximityPrompt
├── MainStand (Folder)
│   └── CenterFoot (Part — reference point for egg model placement)
└── Egg (Model — cloned at runtime by the server, destroyed on accept/cancel)
```


> **📝 Note:** Each plot folder (e.g. `EggEvolution3`) may contain a **different number** of models. The server initializes all children of the folder, regardless of count. Only models whose names appear as keys in the player's `EggEvolutions` profile data are treated as unlocked.


## 4. Config File (`EggEvolutionConfig.luau`)


All path and limit settings live in `ReplicatedStorage/EggEvolutionConfig.luau`.


### 4.1 Core Settings


```lua
EggEvolutionConfig.Enabled = true
EggEvolutionConfig.PlotCount = 6                  -- number of plot folders
EggEvolutionConfig.DefaultModels = 1               -- free machines per plot
EggEvolutionConfig.MaxPurchasableModels = 5         -- max additional purchasable
EggEvolutionConfig.UnlockProductId = 0              -- DevProduct ID (0 = placeholder)
```


### 4.2 Path Settings


```lua
EggEvolutionConfig.BasePath = "EggEvolutions"
EggEvolutionConfig.PlotFolderPrefix = "EggEvolution"   -- folder name = prefix + plot index
EggEvolutionConfig.ModelPrefix = "EggEvolution"         -- model name = prefix + model index
```


| Field | Type | Purpose |
| --- | --- | --- |
| `Enabled` | boolean | Master toggle |
| `PlotCount` | number | Number of plot folders (must match workspace) |
| `DefaultModels` | number | Free machines each player starts with |
| `MaxPurchasableModels` | number | Maximum additional machines purchasable |
| `UnlockProductId` | number | Roblox DevProduct ID for buying extra machines (0 = disabled) |
| `BasePath` | string | Root folder name under `workspace.Map` |
| `PlotFolderPrefix` | string | Prefix for plot folders (`EggEvolution` → `EggEvolution1`) |
| `ModelPrefix` | string | Prefix for model names (`EggEvolution` → `EggEvolution1`) |


## 5. Data Persistence


### 5.1 Profile Structure


Evolution data is stored in `profile.Data.EggEvolutions` — a table keyed by model name:


```lua
EggEvolutions = {
    EggEvolution1 = {},                     -- unlocked, no active evolution
    EggEvolution2 = {                       -- unlocked, evolution in progress
        SourceEggData = { Name = "Rare Egg", UUID = "abc-123", Mutation = "Normal", Fav = false },
        SourceEggName = "Rare Egg",
        TargetEggName = "Epic Egg",
        FailEggName = "Uncommon Egg",
        StartTime = 1700000000,
        Duration = 30,
        FinishTime = 1700000030,
        Status = "InProgress",              -- or "Completed"
        FinalResultName = nil,              -- set on completion
        IsSuccess = nil,                    -- set on completion
        CanDevolve = false,
        ProtectionProductId = 3487625467,
        SkipProductId = 3487625317,
    },
    -- EggEvolution3 absent → locked (not purchased)
}
```


**Key rules:**
- A key **present with `{}`** (empty table) = unlocked, no active evolution
- A key **present with data** = unlocked, active/completed evolution
- A key **absent** = locked (not purchased)


### 5.2 Backward Compatibility


On player join, `RestoreEvolution()` migrates the legacy `ActiveEvolution` field:


```lua
if profile.Data.ActiveEvolution ~= nil then
    profile.Data.EggEvolutions["EggEvolution1"] = profile.Data.ActiveEvolution
    profile.Data.ActiveEvolution = nil
end
```


### 5.3 Offline Timer Continuation


Since `StartTime`, `Duration`, and `FinishTime` are stored as `os.time()` values, the server can compute remaining time on rejoin:

1. If `FinishTime < os.time()` → evolution finished while offline → `_finishEvolution()` runs immediately
2. If `FinishTime > os.time()` → `task.delay(timeLeft, ...)` schedules auto-completion


## 6. Server Service (`EggEvolutionService.luau`)


### 6.1 Path Resolution


The service uses `getPortalPart(pathStr)` to navigate from `workspace.Map` by dot-delimited path:


```lua
local Folder = workspace:WaitForChild("Map")

local function getPortalPart(pathStr)
    local current = Folder
    for segment in string.gmatch(pathStr, "[^%.]+") do
        current = current:FindFirstChild(segment)
        if not current then return nil end
    end
    return current
end
```


Helper functions build paths:

```lua
-- "EggEvolutions.EggEvolution3.EggEvolution2"
local function getModelPath(plotIndex, modelName)
    return string.format("%s.%s%d.%s",
        EggEvolutionConfig.BasePath,
        EggEvolutionConfig.PlotFolderPrefix, plotIndex,
        modelName
    )
end
```


### 6.2 InitializeModel(player, model)


Called for each model in the player's plot folder during `RestoreEvolution()`:

1. Reads `isModelUnlocked(player, model.Name)` from profile data
2. Sets attributes on the model: `OwnerUserId`, `Unlocked`, `ModelName`
3. Configures the `ProximityPrompt` text:
   - **Unlocked:** "Evolution Machine" / "Ready"
   - **Locked:** "Purchase" / "Locked"
4. If unlocked with active evolution, restores the egg model display


### 6.3 RestoreEvolution(player)


Called on `DataService.PlayerProfileLoaded`:

1. Gets the player's plot index from `PlotService:GetPlayerPlot(player)`
2. Finds the plot folder via `getPortalPart`
3. Migrates legacy `ActiveEvolution` if present
4. Ensures `EggEvolution1` is always unlocked
5. Calls `InitializeModel` for each child in the folder
6. Restores delay threads for in-progress evolutions


### 6.4 Evolution Flow


| Method | Trigger | What Happens |
| --- | --- | --- |
| `StartEvolution(player, modelName)` | Client prompt | Validates egg/beaks, removes egg, saves evolution data, starts timer |
| `_finishEvolution(player, modelName)` | Timer expiry or skip | Rolls `EggEvolutionInfo.Evolve()`, sets status to Completed |
| `AcceptEvolution(player, modelName)` | Client prompt | Adds result egg to inventory, clears evolution slot (keeps key as `{}`) |
| `CancelEvolution(player, modelName)` | Client prompt | Returns original egg, clears evolution slot |
| `ProcessSkip(player)` | StoreManager receipt | Instant-finishes via pending model name |
| `ProcessProtection(player)` | StoreManager receipt | Reverts failed result to source egg via pending model name |
| `UnlockNextModel(player)` | StoreManager receipt | Adds next model key to profile, reinitializes model |


### 6.5 Pending Purchase Pattern


Since `MarketplaceService.ProcessReceipt` only provides `player` and `productId` (no custom metadata), skip and protection purchases use a pending-model pattern:

1. **Client** calls `SetPendingSkip(modelName)` or `SetPendingProtection(modelName)` before prompting
2. **Server** stores `PendingPurchaseModel[player].skip = modelName`
3. **StoreManager** calls `ProcessSkip(player)` which reads the pending model name
4. If no pending model is found, the server falls back to the first matching in-progress evolution


## 7. Client Script (`EggEvolutionClient.client.luau`)


### 7.1 Plot Discovery


The client finds its plot the same way as before, then extracts the plot index:


```lua
local myPlot = getMyPlot()  -- checks OwnerUserId attribute
local plotIndex = tonumber(string.match(myPlot.Name, "%d+"))
```


It then locates the EggEvolutions folder for that plot:


```lua
local plotFolderPath = string.format("%s.%s%d",
    EggEvolutionConfig.BasePath,
    EggEvolutionConfig.PlotFolderPrefix,
    plotIndex
)
local plotFolder = getPortalPart(plotFolderPath)
```


### 7.2 Per-Model Prompt Setup


For each child in the plot folder, `setupModelPrompt(model)` is called:

- Reads `model:GetAttribute("Unlocked")` to determine prompt behavior
- **Locked models:** Prompt triggers `promptUnlockPurchase()`
- **Unlocked models (no evolution):** Prompt opens the evolve UI
- **Unlocked models (in progress):** Prompt triggers skip purchase
- **Unlocked models (complete):** Prompt accepts result or shows fail protection UI
- Sets `currentModelName` so all shared UI buttons operate on the correct model


### 7.3 Shared UI


The `EvolveEggs` and `FailEvolve` frames are shared across all models. When a prompt is triggered, `currentModelName` is updated, and all button handlers (`Evolve`, `Cancel`, `Close`, `Accept`, `Protect`) use that model name for server calls.


### 7.4 Global API


```lua
_G.EggEvolution = {
    StartEvolution = function(modelName) ... end,
    GetEvolutionStage = function(modelName) ... end,
    AcceptEvolution = function(modelName) ... end,
    CancelEvolution = function(modelName) ... end,
    PromptSkipPurchase = function(modelName) ... end,
    PromptProtectionPurchase = function(modelName) ... end,
    PromptUnlockPurchase = function() ... end,
    FormatTime = function(seconds) ... end,
    GetCurrentModelName = function() return currentModelName end,
}
```


## 8. StoreManager Integration


The `StoreManager` (`ServerScriptService/StoreManager/init.server.luau`) handles three types of egg evolution DevProducts:


```lua
-- Skip products (per-egg type)
if EggEvolutionSkipProducts[receiptInfo.ProductId] then
    EggEvolutionService:ProcessSkip(player)
end

-- Protection products (per-egg type)
if EggEvolutionProtectionProducts[receiptInfo.ProductId] then
    EggEvolutionService:ProcessProtection(player)
end

-- Unlock product (single ID from config)
if receiptInfo.ProductId == EggEvolutionConfig.UnlockProductId then
    EggEvolutionService:UnlockNextModel(player)
end
```


## 9. Egg Evolution Path


Defined in `EggEvolutionInfo.luau`, the linear evolution path has 20 eggs:


| # | Egg | Time | Cost | Success % | Enabled |
| --- | --- | --- | --- | --- | --- |
| 1 | Common Egg | 5s | 100 | 95% | ✅ |
| 2 | Uncommon Egg | 10s | 300 | 90% | ✅ |
| 3 | Rare Egg | 30s | 900 | 85% | ✅ |
| 4 | Epic Egg | 70s | 3,500 | 80% | ✅ |
| 5 | Beach Egg | 2m | 10,000 | 75% | ✅ |
| 6 | Miner Egg | 4m | 40,000 | 70% | ✅ |
| 7 | Kingdom Egg | 10m | 65,000 | 70% | ✅ |
| 8 | Nature Egg | 16m | 120,000 | 65% | ✅ |
| 9 | Candy Egg | 30m | 300,000 | 65% | ✅ |
| 10 | Volcano Egg | 1h | 750,000 | 60% | ✅ |
| 11 | Winter Egg | 1.5h | 2,000,000 | 60% | ✅ |
| 12 | Pumpkin Egg | 2h | 7,500,000 | 55% | ✅ |
| 13 | Wealth Egg | 5.6h | 20,000,000 | 40% | ❌ |
| 14 | Zombie Egg | 3h | 80,000,000 | 50% | ✅ |
| 15 | Glitched Egg | 4h | 450,000,000 | 45% | ✅ |
| 16 | Space Egg | 5h | 4,500,000,000 | 40% | ✅ |
| 17 | Secret Egg | 6h | 20,000,000,000 | 35% | ✅ |
| 18 | Creature Egg | 8h | 1,000,000,000 | 30% | ✅ |
| 19 | Ancient Egg | 8h | 100,000,000,000 | 30% | ✅ |
| 20 | Galaxy Egg | — | — | — | ❌ (terminal) |


Disabled eggs are **skipped** at runtime. `GetEvolutionDetails()` searches forward for the next enabled egg and backward for the nearest enabled fail egg.


## 10. How to Add More Evolution Machines


### Step 1 — Place Models in Roblox Studio

For each plot folder (`EggEvolution1` through `EggEvolution6` under `workspace.Map.EggEvolutions`), add additional `EggEvolution{N}` models. Each model must follow the internal structure described in Section 3.


### Step 2 — Update Config

In `EggEvolutionConfig.luau`, increase `MaxPurchasableModels`:


```lua
-- Allow up to 7 additional purchasable machines (8 total per plot)
EggEvolutionConfig.MaxPurchasableModels = 7
```


### Step 3 — Set Unlock Product ID

Replace the placeholder `0` with a real Roblox DevProduct ID:


```lua
EggEvolutionConfig.UnlockProductId = 123456789  -- your DevProduct ID
```


### Step 4 — Verify Model Naming

Ensure model names follow the pattern `{ModelPrefix}{Index}`:

- `EggEvolution1` (default, always free)
- `EggEvolution2`, `EggEvolution3`, ... up to `EggEvolution{DefaultModels + MaxPurchasableModels}`


### Step 5 — Test

1. Join a test server and verify `EggEvolution1` is unlocked with the standard evolution prompt
2. Verify other models show "Purchase" / "Locked" prompts
3. Purchase an unlock and confirm the model reinitializes with the evolution prompt
4. Start evolutions on multiple machines simultaneously
5. Leave and rejoin — verify all active evolutions are restored correctly


## 11. How to Change Paths


If the `EggEvolutions` folder or model naming convention changes, update **only** `EggEvolutionConfig.luau`:


| Change | Config Field(s) |
| --- | --- |
| Move root folder | `BasePath` (e.g. `"NewFolder.EggEvolutions"`) |
| Rename plot folders | `PlotFolderPrefix` (e.g. `"EvolutionPlot"` → `EvolutionPlot1`) |
| Rename model prefix | `ModelPrefix` (e.g. `"Machine"` → `Machine1`, `Machine2`) |
| Change max per plot | `MaxPurchasableModels` |
| Change free models | `DefaultModels` |


> **⚠️ Important:** The plot folder index is derived from the player's assigned plot name (e.g. `"Plot3"` → index `3`). Ensure the number of plot folders in `workspace.Map.EggEvolutions` matches the number of plots in `workspace.Map.Plots`.


## 12. Summary


| Aspect | Detail |
| --- | --- |
| Feature | Multi-model Egg Evolution with timed offline persistence |
| Config File | `ReplicatedStorage/EggEvolutionConfig.luau` |
| Egg Path Config | `ReplicatedStorage/Info/EggEvolutionInfo.luau` |
| Service | `ServerStorage/Services/EggEvolutionService.luau` (Knit) |
| Client | `StarterPlayer/StarterPlayerScripts/EggEvolutionClient.client.luau` |
| StoreManager | `ServerScriptService/StoreManager/init.server.luau` |
| Profile Field | `profile.Data.EggEvolutions` (table keyed by model name) |
| Default Machines | 1 per plot (configurable via `DefaultModels`) |
| Max Purchasable | 5 additional (configurable via `MaxPurchasableModels`) |
| Concurrency | Yes — each machine operates independently |
| Offline Persistence | Yes — timers use `os.time()` comparisons on rejoin |
| Unlock Method | Robux DevProduct (configurable via `UnlockProductId`) |
| Backward Compat | Legacy `ActiveEvolution` auto-migrated to `EggEvolutions.EggEvolution1` |
