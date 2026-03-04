# Conveyor Belt & Egg Spawning — System Guide


The conveyor belt is the **core gameplay loop**. The server spawns random eggs at a fixed interval on **two parallel conveyor belts**. Each egg appears at a **Start** point, then the client smoothly moves it along its belt toward an **End** point. Players can purchase eggs as they travel along either belt. After purchase, eggs are placed on the player's plot and eventually hatch into pigeons.


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `NewEggSpawner.luau` | ServerStorage/Services | Knit service — server-side egg spawning loop, rarity selection, pity system, purchase handling |
| `EggSpawnInfo.luau` | ReplicatedStorage/Info | Configuration — spawn cooldown, duration, rarity weights, pity timers |
| `EggInfo.luau` | ReplicatedStorage/Info | Egg data — cost, pigeons, hatch time, hold duration, VFX per rarity |
| `MutationsInfo.luau` | ReplicatedStorage/Info | Mutation spawn chances and weight multipliers |
| `ServerLuck.luau` | ReplicatedStorage/Info | Global server luck boost multiplier |
| `EggMovement.client.luau` | StarterPlayer/StarterPlayerScripts | Client-side — lerps eggs along the conveyor belt using raycasting |
| `NewEggService.luau` | ServerStorage/Services | Knit service — placed egg management, hatching, pigeon reward |
| `EggController.luau` | ReplicatedStorage/Controllers | Knit controller — client-side placed-egg UI (hatch timer, progress bar, hatch prompt) |
| `EggPlacingHandler.client.luau` | ReplicatedStorage/GameHandlers | Client-side — tool-based egg placement onto player's plot |
| `EggSkipRemote.client.luau` | StarterPlayer/StarterPlayerScripts | Client-side — skip-timer prompt for placed eggs (dev product) |
| `EggSpawn.luau` | ServerScriptService/Cmdr/Commands | Admin command definition — force-spawn a rarity egg across all servers |
| `EggSpawnServer.luau` | ServerScriptService/Cmdr/Commands | Admin command handler — calls `EggSpawnerService:SpawnEggEverywhere` |


## 2. Workspace Layout


```
workspace
├── Map
│   ├── Points (Belt 1)
│   │   ├── Start (Part — egg spawn position for Belt 1)
│   │   └── End (Part — egg despawn position for Belt 1)
│   ├── Belt2 (Belt 2)
│   │   ├── Start (Part — egg spawn position for Belt 2)
│   │   └── End (Part — egg despawn position for Belt 2)
│   ├── Unsorted
│   │   ├── ConveyorBelt (Model — physical belt surface for Belt 1, used for raycasting)
│   │   └── EggTimerBoard (Model — SurfaceGui showing pity countdown timers)
│   │       └── SurfaceGui → Holder → {Rarity} → Timer (TextLabel)
│   └── Plots (Folder — player plots for placing eggs)
├── {Egg Models} (spawned eggs live as direct children of workspace)
```


> **📝 Note:** The conveyor belt models, Start/End points, and EggTimerBoard are all Roblox instances in the game map. They are not stored as source files — they are referenced by path in the scripts (e.g. `Workspace.Map.Points.Start` for Belt 1, `Workspace.Map.Belt2.Start` for Belt 2).


## 3. Egg Spawning (Server Side)


The `EggSpawnerService` in **NewEggSpawner.luau** is the heart of the conveyor belt. It runs as a Knit service on the server.


### 3.1 Spawn Loops


Inside `KnitStart()`, **two parallel spawn loops** run — one for each conveyor belt. Each spawns an egg every `SpawnCooldown` seconds (default: **3.5s**):


```lua
-- Belt 1
task.spawn(function()
    while true do
        local egg, rarity, mutation = getRandomEgg()
        if egg then
            setupEgg(egg, rarity, mutation)           -- defaults to Belt 1 (Map.Points.Start)
        end
        task.wait(spawnCooldown)
    end
end)

-- Belt 2
task.spawn(function()
    while true do
        local egg, rarity, mutation = getRandomEgg()
        if egg then
            setupEgg(egg, rarity, mutation, start2)   -- Belt 2 (Map.Belt2.Start)
        end
        task.wait(spawnCooldown)
    end
end)
```


Both loops share the same `getRandomEgg()` logic (rarity weights, pity timers, mutations, server luck). The only difference is the start point passed to `setupEgg()`.


### 3.2 Random Egg Selection (`getRandomEgg()`)


Egg selection uses a **weighted random** system with **pity timers** and **server luck**. The process:


1. **Pity Check:** For each rarity with a pity timer, if the countdown has reached 0, that rarity is force-spawned and its timer resets. This guarantees rare eggs appear periodically.
2. **Mutation Roll:** A mutation (Golden, Rainbow, etc.) is rolled from `MutationsInfo.SpawnChances` using cumulative probability.
3. **Server Luck Adjustment:** The base rarity weights from `EggSpawnInfo.RarityRates` are adjusted by the server luck multiplier:
  - **Common**: weight is *divided* by the multiplier (less common when luck is high)
  - **Uncommon**: slight increase (5% per luck point above 1)
  - **Rare / Epic / Beach / Kingdom**: multiplied by the luck value
  - **All others** (Nature, Candy, Volcano, etc.): multiplied by luck × 2
4. **Weighted Roll:** A random number is rolled against the total adjusted weight. The cumulative weight determines which rarity is selected.
5. **Egg Clone:** A random egg model is picked from `ReplicatedStorage.Game.Eggs.{Rarity}` and cloned.


### 3.3 Rarity Weights & Pity Timers


| Rarity | Weight | Pity Timer |
| --- | --- | --- |
| Common | 320 | — |
| Uncommon | 195 | — |
| Rare | 96 | 30 s |
| Epic | 46.5 | 40 s |
| Beach | 25.1 | 52 s |
| Miner | 7.65 | 3 min 5 s |
| Kingdom | 5.45 | 5 min |
| Nature | 2.65 | 15 min 10 s |
| Candy | 2 | 10 min 5 s |
| Volcano | 1.65 | 30 min |
| Winter | 0.9 | 20 min 30 s |
| Pumpkin | 0.85 | 35 min 45 s |
| Zombie | 0.6 | — |
| Glitched | 0.5 | — |
| Space | 0.4 | — |
| Secret | 0.3 | — |
| Creature | 0.2 | — |
| Ancient | 0.15 | — |


### 3.4 Mutation System


Mutations are rolled independently from rarity. When an egg spawns, a mutation may be applied:


| Mutation | Spawn Chance (%) | Weight Multiplier |
| --- | --- | --- |
| Golden | 1% | 2× |
| Rainbow | 0.2% | 3× |
| Shocked | 0% (disabled) | 1.2× |
| Volcanic | 0% (disabled) | 1.2× |


If a mutation is rolled, the egg's `BillboardGui` shows the mutation icon and particle effects are attached to the egg model.


### 3.5 Egg Setup (`setupEgg()`)


Once an egg model is cloned and a rarity/mutation is determined, `setupEgg(egg, rarity, mutation, startPoint)` does the following:


1. **Position:** The egg is parented to `Workspace` and placed at the given `startPoint.CFrame` (defaults to `Map.Points.Start` for Belt 1, or `Map.Belt2.Start` for Belt 2).
2. **Attributes set on the egg model:**

`Belt` — `1` or `2`, indicating which conveyor belt this egg belongs to
`Rarity` — the selected rarity string
`Mutation` — the mutation name (or nil)
`SpawnTime` — `os.clock()` timestamp
`Duration` — how long the egg takes to reach the end (default: **40 seconds**)
`SpawnId` — a unique GUID for purchase identification
`Price` — the egg's cost in Beaks (from `EggInfo`)
  - `Belt` — `1` or `2`, indicating which conveyor belt this egg belongs to
  - `Rarity` — the selected rarity string
  - `Mutation` — the mutation name (or nil)
  - `SpawnTime` — `os.clock()` timestamp
  - `Duration` — how long the egg takes to reach the end (default: **40 seconds**)
  - `SpawnId` — a unique GUID for purchase identification
  - `Price` — the egg's cost in Beaks (from `EggInfo`)
3. **Billboard:** The `BillboardGui.Price` text is set to the formatted price.
4. **ProximityPrompt:** A `PurchasePrompt` is cloned onto the egg's `PrimaryPart`, with the object text set to `"{Rarity} {EggName}"`.
5. **Spawn Sound:** If `EggInfo` defines a `SpawnSound` for this egg, it plays and a global chat message is sent.
6. **Auto-Destroy:** `Debris:AddItem(egg, Duration)` removes the egg after its lifetime expires.
7. **Mutation VFX:** If mutated, the mutation label is shown on the BillboardGui and particle effects are enabled.


> **⚠️ Important:** **Key detail:** The server does NOT move the egg along the belt. It simply spawns the egg at the Start position with attributes. Movement is entirely client-side.


## 4. Egg Movement (Client Side)


**EggMovement.client.luau** runs on every player's client and is responsible for moving eggs along the conveyor belt.


### 4.1 Detection Loop


A `RunService.Heartbeat` connection scans all direct children of `Workspace` every frame. It looks for Models that have:


- A `Duration` attribute (set by the server spawner)
- A `PrimaryPart`
- No `Moving` attribute yet (to avoid processing the same egg twice)


When a new egg is found, `moveEggClient()` is called. Only **one new egg is picked up per frame cycle** (with a 1-second cooldown) to avoid performance spikes.


### 4.2 Movement via Lerp + Raycast


```lua
local startPos = primary.Position
local endPos = (egg:GetAttribute("Belt") == 2 and finish2 or finish).Position
local duration = egg:GetAttribute("Duration")  -- 40 seconds

RunService.RenderStepped:Connect(function()
    local alpha = math.clamp(elapsed / duration, 0, 1)
    local pos = startPos:Lerp(endPos, alpha)

    -- Raycast down onto belt surface to follow height
    local result = workspace:Raycast(pos + Vector3.new(0, 50, 0),
        Vector3.new(0, -200, 0), rayParams)
    if result then
        primary.CFrame = CFrame.new(groundedPos, endPos)
    end
end)
```


The key mechanics:


- **Belt selection:** The egg's `Belt` attribute (set by the server) determines which end point to use: `Map.Points.End` for Belt 1 or `Map.Belt2.End` for Belt 2.
- **Lerp:** The egg's X/Z position is linearly interpolated from Start → End over the configured duration.
- **Raycast:** A vertical ray is cast downward with a filter that includes both `workspace.Map.Unsorted.ConveyorBelt` and `workspace.Map.Belt2`. The egg follows the physical surface of whichever belt it's on.
- **Y-offset:** The egg's bounding box is measured so its bottom rests on the belt surface (not its center).
- **Facing:** The egg always faces the End point.
- **Cleanup:** The egg is destroyed client-side after 51 seconds as a safety net, and the RenderStepped connection disconnects when alpha reaches 1.


### 4.3 Purchase Prompt (Client Side)


After a 0.1-second delay, the client finds the `ProximityPrompt` on the egg and connects its `Triggered` event. When a player activates the prompt:


1. A rapid-buy cooldown is enforced (max 6 purchases within a 6-second window before a cooldown kicks in).
2. The `BuyEgg` RemoteEvent is fired to the server with the egg's `SpawnId`.


## 5. Egg Purchase (Server Side)


The `BuyEgg` RemoteEvent handler in **NewEggSpawner.luau** processes purchases:


1. **Find egg:** The server iterates all workspace children to find the egg matching the given `SpawnId`.
2. **Validation:** Checks that the egg exists, isn't already being processed (`InProccess` table), and the player has enough Beaks.
3. **Inventory add:** Calls `InventoryService:AddItem(player, "{Rarity} {EggName}", "Egg", { ID = GUID, Mutation = mutation })`.
4. **On success:**
  - Deducts Beaks from the player's profile
  - Updates `EggsBought` stat
  - Fires achievement tracking for the rarity and any mutation
  - Plays a tween animation (egg parts grow 1.65× and fade to transparent), then destroys the egg
  - Plays the "BoughtEgg" sound on the player's character
5. **On failure** (full inventory): Shows an error notification and error VFX.
6. **Not enough Beaks:** Shows a notification and refreshes the store UI.


## 6. After Purchase — Egg Lifecycle


Once an egg is in the player's inventory, the lifecycle continues through several more scripts:


### 6.1 Egg Placing (`EggPlacingHandler.client.luau`)


The egg becomes a Tool in the player's backpack. When equipped:


- The egg model follows the player's mouse/touch input as a preview.
- Raycasting ensures the preview sits on the ground surface.
- Rotation with `R` key / button.
- Green highlight = valid placement (on player's plot Floor, not overlapping other eggs/pigeons).
- Red highlight = invalid placement.
- On click/tap, calls `EggService:PlaceEgg()` on the server.


### 6.2 Placed Egg Hatching (`NewEggService.luau` + `EggController.luau`)


Once placed on a plot:


- The server tracks the egg's hatch time countdown.
- The client (`EggController`) shows a progress bar with remaining time on the egg's `BillboardGui`.
- When the timer reaches 0, the egg becomes "Ready" — the progress bar hides, a "Ready to hatch!" text appears, and the egg flashes/bounces.
- A `HatchPrompt` (ProximityPrompt) appears on the egg.
- When triggered, `EggService:HatchEgg(eggId)` is called on the server.
- The server validates the hatch request (readiness, distance, plot pigeon limit) and rewards a pigeon.


### 6.3 Skip Timer (`EggSkipRemote.client.luau`)


While an egg is hatching (timer not yet done), a "Skip Timer" ProximityPrompt can appear. When triggered, it prompts a developer product purchase (ID: `3405147695`) to instantly complete the hatch timer.


## 7. Pity Timer System


The pity system ensures rare eggs appear at minimum intervals. It runs as a separate `task.spawn` loop that decrements counters every second:


```lua
task.spawn(function()
    while true do
        task.wait(1)
        for rarity, counter in pairs(pityCounters) do
            if counter > 0 then
                pityCounters[rarity] = counter - 1
            end
            -- Update the EggTimerBoard display
            local board = getTimerBoard(rarity)
            if board then board.Text = formatTime(counter) end
        end
    end
end)
```


When `getRandomEgg()` runs, it first checks if any pity counter has reached 0. If so, that rarity is force-spawned (bypassing the weighted roll) and the timer resets to its full duration.


> **📝 Note:** **Timer Board:** The pity countdown is displayed on the in-game `EggTimerBoard` (a SurfaceGui in `workspace.Map.Unsorted.EggTimerBoard`). Each rarity with a pity timer has a visible countdown in HH:MM:SS format.


## 8. Admin Spawn Command


Admins can force-spawn eggs across all servers using the Cmdr command `SpawnEgg` (alias `SE`):


1. The command calls `EggSpawnerService:SpawnEggEverywhere(rarity)`.
2. This publishes to `MessagingService` topic `"SpawnEggGlobal"`.
3. All servers subscribe to this topic and call `forceEgg(rarity)` → `setupEgg()`.
4. A notification is sent to all players in each server.


## 9. Architecture Diagram — Full Flow


```lua
┌─────────────────────────────────────────────────────────────────┐
│  SERVER (NewEggSpawner.luau)                                    │
│                                                                 │
│  Two parallel loops → getRandomEgg()                            │
│    1. Check pity timers (force-spawn if expired)                │
│    2. Roll mutation (Golden 1%, Rainbow 0.2%)                   │
│    3. Adjust rarity weights by ServerLuck                       │
│    4. Weighted random roll → pick rarity                        │
│    5. Clone random egg model from Eggs/{Rarity}                 │
│                                                                 │
│  setupEgg(egg, rarity, mutation, startPoint)                    │
│    → Parent egg to Workspace at startPoint CFrame               │
│    → Set Belt attribute (1 or 2)                                │
│    → Set attributes (Rarity, Mutation, Duration, SpawnId, Price)│
│    → Add ProximityPrompt + BillboardGui price                   │
│    → Debris:AddItem(egg, 40)                                    │
│    → wait(3.5) → loop                                           │
│                                                                 │
│  Belt 1: Map.Points.Start → Map.Points.End                     │
│  Belt 2: Map.Belt2.Start  → Map.Belt2.End                      │
│                                                                 │
│  BuyEgg remote handler                                          │
│    → Find egg by SpawnId                                        │
│    → Validate Beaks ≥ Price                                     │
│    → InventoryService:AddItem (Egg)                             │
│    → Deduct Beaks → Destroy egg                                 │
└─────────────────────────────────────────────────────────────────┘
                          │
                          │ Egg model appears in Workspace
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  CLIENT (EggMovement.client.luau)                               │
│                                                                 │
│  Heartbeat loop scans Workspace children                        │
│    → Detects new egg model (has Duration, no Moving attribute)  │
│    → moveEggClient()                                            │
│      → Read Belt attribute (1 or 2) to pick End point           │
│      → Lerp position: Start → End over Duration (40s)           │
│      → Raycast onto belt surface for Y position                 │
│      → RenderStepped updates CFrame each frame                  │
│                                                                 │
│  ProximityPrompt.Triggered                                      │
│    → Rate-limit (6 buys / 6s window)                            │
│    → FireServer("BuyEgg", SpawnId)                              │
└─────────────────────────────────────────────────────────────────┘
                          │
                          │ Egg added to inventory
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│  EGG PLACEMENT (EggPlacingHandler.client.luau)                  │
│    → Egg becomes a Tool                                         │
│    → Preview follows mouse on player's plot                     │
│    → PlaceEgg() → server validates                              │
│                                                                 │
│  HATCHING (NewEggService.luau + EggController.luau)             │
│    → Server tracks hatch timer                                  │
│    → Client shows progress bar + countdown                      │
│    → Timer done → "Ready to hatch!" + HatchPrompt               │
│    → HatchEgg() → server rewards pigeon                         │
└─────────────────────────────────────────────────────────────────┘
```


## 10. Key Configuration Reference


### EggSpawnInfo.luau


| Field | Value | Description |
| --- | --- | --- |
| `SpawnCooldown` | `3.5` | Seconds between each egg spawn |
| `Duration` | `40` | Seconds for an egg to travel Start → End |
| `RarityRates` | *(table)* | Base weighted chances per rarity (see table in §3.3) |
| `PityTimes` | *(table)* | Guaranteed spawn interval per rarity (see table in §3.3) |


### ServerLuck.luau


| Field | Value | Description |
| --- | --- | --- |
| `Boost` | `4` | Global luck multiplier applied to rarity weight adjustments |


### MutationsInfo.luau


| Field | Description |
| --- | --- |
| `SpawnChances` | Percent chance each mutation is rolled on a new egg (Golden=1%, Rainbow=0.2%) |
| `Multipliers` | Pigeon weight multiplier when an egg has a mutation (e.g., Rainbow=3×, Golden=2×) |
