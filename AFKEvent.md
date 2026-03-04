# AFK World — System Guide


The **AFK World** is a separate Roblox place that players can teleport to from the main game. It serves as a **passive income feature** — while a player is present in the AFK World, they earn **Gems on a timed interval**. Access is provided through a **Goblin NPC** located in the main game at `workspace.AFKWorld`. The system follows the same **Config → Service → NPC Script** modular architecture used by [DirectTrade](DirectTradeScalingEvent) and other event NPCs.


## 1. Architecture Overview


The AFK World system is split into three layers, following the same pattern as [DirectTrade](DirectTradeScalingEvent):


```
AFKWorldConfig.luau (ReplicatedStorage — all configurable settings)
        ↓
AFKWorldService.luau (ServerStorage/Services — Knit service, server-side teleport)
        ↓
dialogScript.server.luau (Workspace/AFKWorld/Goblin — NPC dialog, reads config)
        ↓
DialogModule.luau (ReplicatedStorage — shared typewriter dialog system)
```


To change AFK World behavior (place ID, reward amounts, NPC name, dialog text), **only edit `AFKWorldConfig.luau`**. No code changes are needed in the service or NPC script.


## 2. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `AFKWorldConfig.luau` | ReplicatedStorage | Central config — PlaceId, NPCName, dialog text, reward display, Enabled flag |
| `AFKWorldService.luau` | ServerStorage/Services | Knit service — creates `AFKWorldTeleport` remote, handles server-side teleport |
| `dialogScript.server.luau` | Workspace/AFKWorld/Goblin | NPC dialog script — reads config, fires remote to service for teleport |
| `Goblin.client.luau` | StarterGui/NPCLookAt | Client script — makes the Goblin NPC head/body track the nearest player |
| `DialogModule.luau` | ReplicatedStorage | Shared module — typewriter dialog system used by all NPCs |
| `Manager.client.luau` | StarterGui/MainUI/GemDisplay | Client script — displays and updates the player's Gem count in the UI |
| `Manager.luau` (DataService) | ServerStorage/Services | Knit service — stores `profile.Data.Gems` and exposes `GetGems()` |


## 3. Workspace Layout


```
workspace
└── AFKWorld (Folder — ignoreUnknownInstances: true)
    └── Goblin (Model — NPC character with dialog)
        ├── Head (Part)
        │   └── gui (BillboardGui — NPC name display)
        ├── HumanoidRootPart (Part — NPC root)
        ├── Humanoid (Humanoid)
        ├── ProximityPrompt (ProximityPrompt — triggers dialog on interaction)
        └── dialogScript (LocalScript — dialog handler, reads AFKWorldConfig)
```


> **📝 Note:** The `AFKWorld` folder and `Goblin` model both use `init.meta.json` with `ignoreUnknownInstances: true`, meaning Rojo will preserve any additional Roblox-only instances (meshes, decals, accessories, etc.) that exist in the published place but are not tracked in source.


## 4. Config File (`AFKWorldConfig.luau`)


All configurable settings live in a single ModuleScript in `ReplicatedStorage`. Both the NPC dialog script and the service read from this file at runtime.


### 4.1 Core Settings


```lua
AFKWorldConfig.Enabled = true                     -- enable/disable the entire feature
AFKWorldConfig.NPCName = "AFK Goblin"              -- dialog title bar name
AFKWorldConfig.PlaceId = 105156421212166           -- Roblox Place ID of AFK World
```


### 4.2 Reward Display


```lua
AFKWorldConfig.GemRewardAmount = 1                -- gems per interval (display only)
AFKWorldConfig.RewardIntervalMinutes = 20         -- minutes between rewards (display only)
```


> **📝 Note:** These reward fields are **display only** — they control what the NPC tells the player. The actual reward logic runs inside the AFK World place (a separate Roblox experience).


### 4.3 Dialog Text


```lua
AFKWorldConfig.DialogQuestion = "What do you want?"
AFKWorldConfig.DialogOptions = {
    "Teleport me to AFK world",
    "What do i get in the AFK world?",
    "Nevermind...",
}
AFKWorldConfig.TeleportQuip = "Sure thing! Taking you there!"
AFKWorldConfig.RewardInfoQuip = "You get %d+ Gem every %d Minutes."  -- string.format(quip, amount, minutes)
AFKWorldConfig.DismissQuips = {
    "bye, i like gems btw",
}
```


| Field | Type | Purpose |
| --- | --- | --- |
| `Enabled` | boolean | Master toggle — `false` disables the service and NPC script entirely |
| `NPCName` | string | Name shown in the dialog title (passed to `DialogModule.new()` ) |
| `PlaceId` | number | Roblox Place ID for `TeleportService:Teleport()` |
| `GemRewardAmount` | number | Gems per interval (used in reward info quip only) |
| `RewardIntervalMinutes` | number | Minutes between rewards (used in reward info quip only) |
| `DialogQuestion` | string | The question text the NPC asks |
| `DialogOptions` | {string} | Array of 3 response option texts |
| `TeleportQuip` | string | Exit quip shown before teleport |
| `RewardInfoQuip` | string | Format string for reward info ( `%d` placeholders for amount and minutes) |
| `DismissQuips` | {string} | Array of random dismiss quips (one is picked at random) |


## 5. Service (`AFKWorldService.luau`)


The `AFKWorldService` is a **Knit service** that runs on the server. It handles teleportation securely — the client never calls `TeleportService` directly.


### 5.1 Remote Event


On `KnitStart()`, the service creates `ReplicatedStorage.Remotes.AFKWorldTeleport` (a `RemoteEvent`). The NPC dialog script fires this remote; the service listens and processes requests.


```lua
-- Client (NPC dialog script) fires:
ReplicatedStorage.Remotes.AFKWorldTeleport:FireServer("Teleport")

-- Server (AFKWorldService) handles:
remote.OnServerEvent:Connect(function(player, actionType)
    if actionType == "Teleport" then
        handleTeleport(player, remote)
    end
end)
```


### 5.2 Teleport Handler


```lua
local function handleTeleport(player, remote)
    local placeId = AFKWorldConfig.PlaceId

    local success, err = pcall(function()
        TeleportService:Teleport(placeId, player)
    end)

    if not success then
        -- Notify the player if teleport fails
        ReplicatedStorage.Remotes.Notification:FireClient(
            player, "Teleport failed. Please try again.", Color3.new(1, 0, 0)
        )
    end
end
```


- Teleport is wrapped in `pcall` for error handling.
- On failure, the player receives a red notification.
- The Place ID is read from `AFKWorldConfig.PlaceId` — no hardcoded values.


### 5.3 Client API


```lua
function AFKWorldService.Client:GetConfig(_player)
    return {
        NPCName = AFKWorldConfig.NPCName,
        PlaceId = AFKWorldConfig.PlaceId,
        GemRewardAmount = AFKWorldConfig.GemRewardAmount,
        RewardIntervalMinutes = AFKWorldConfig.RewardIntervalMinutes,
    }
end
```


Clients can call `AFKWorldService:GetConfig()` to retrieve current settings (useful for UI displays outside the NPC dialog).


### 5.4 Lifecycle


- **`KnitInit()`:** No-op.
- **`KnitStart()`:** If `AFKWorldConfig.Enabled` is `true`, creates the `AFKWorldTeleport` remote and connects the event handler. If `false`, returns immediately (NPC and remote are never set up).


## 6. NPC Dialog Script


The Goblin NPC's dialog script (`Workspace/AFKWorld/Goblin/dialogScript.server.luau`) is now fully data-driven from `AFKWorldConfig`.


### 6.1 Early Exit


```lua
if not AFKWorldConfig.Enabled then return end
```


If the feature is disabled in the config, the script returns immediately and the NPC becomes inert.


### 6.2 Dialog Setup


```lua
local dialogObject = DialogModule.new(AFKWorldConfig.NPCName, npc, prompt)
dialogObject:addDialog(AFKWorldConfig.DialogQuestion, AFKWorldConfig.DialogOptions)
```


- NPC name, question text, and response options all come from the config.
- Changing `AFKWorldConfig.NPCName` updates the dialog title.
- Changing `AFKWorldConfig.DialogOptions` updates the response buttons.


### 6.3 Response Handling


```lua
dialogObject.responded:Connect(function(responseNum, dialogNum)
    if dialogNum == 1 then
        if responseNum == 1 then
            -- Teleport
            dialogObject:hideGui(AFKWorldConfig.TeleportQuip)
            ReplicatedStorage.Remotes.AFKWorldTeleport:FireServer("Teleport")

        elseif responseNum == 2 then
            -- Reward info
            local rewardText = string.format(
                AFKWorldConfig.RewardInfoQuip,
                AFKWorldConfig.GemRewardAmount,
                AFKWorldConfig.RewardIntervalMinutes
            )
            dialogObject:hideGui(rewardText)

        elseif responseNum == 3 then
            -- Dismiss
            local quips = AFKWorldConfig.DismissQuips
            dialogObject:hideGui(quips[math.random(1, #quips)])
        end
    end
end)
```


| Response | Config Fields Used | Behavior |
| --- | --- | --- |
| `1` — Teleport | `TeleportQuip` | Shows exit quip, fires `AFKWorldTeleport` remote to server |
| `2` — Info | `RewardInfoQuip` , `GemRewardAmount` , `RewardIntervalMinutes` | Shows formatted reward description |
| `3` — Dismiss | `DismissQuips` | Shows random dismiss quip from config array |


> **⚠️ Important:** The teleport is now handled **server-side** via `AFKWorldService`. The client fires a remote event instead of calling `TeleportService` directly. This is more secure and follows the same pattern as [DirectTrade](DirectTradeScalingEvent).


## 7. NPC Look-At System


The Goblin NPC has a client-side head-tracking script that makes it look toward nearby players, adding visual life to the NPC.


### 7.1 Configuration


```lua
local LookBackOnNil = true          -- return to idle pose when no player nearby
local PartToLookAt = "Head"          -- which part of the player to track
local HeadHorFactor = 0.8           -- horizontal head rotation intensity
local HeadVertFactor = 0.5          -- vertical head rotation intensity
local BodyHorFactor = 0.4           -- horizontal body (waist) rotation intensity
local BodyVertFactor = 0.4          -- vertical body (waist) rotation intensity
local UpdateSpeed = 0.7             -- lerp alpha for smooth rotation
local UpdateDelay = 0.07            -- seconds between updates (~14.3 FPS)
```


### 7.2 How It Works


1. The script references the Goblin model at `workspace.AFKWorld.Goblin`.
2. It reads the NPC's **Neck** and **Waist** Motor6D joints (R15 rig) or just the **Neck** joint (R6 rig).
3. On every `RunService.Heartbeat` (throttled by `UpdateDelay`), it checks if the local player's character is **in front** of the NPC (`Z < 0` in the NPC's object space).
4. If the player is in front, it calculates look angles using `math.atan` and the cross product of the look vector, then **lerps** the Neck and Waist `C0` CFrame toward the target rotation.
5. If the player moves away or behind, the joints lerp back to their **original C0** values (idle pose).
6. A `LookingAt` ObjectValue on the NPC model tracks which player character is currently being looked at.


> **📝 Note:** The NPCLookAt folder (`StarterGui/NPCLookAt/`) contains similar look-at scripts for other NPCs: `Event.client.luau`, `GearShop.client.luau`, `SellShop.client.luau`, and `TaskShop.client.luau`. The `Goblin.client.luau` variant is the one specific to the AFK World Goblin.


## 8. Gem Currency System


Gems are the premium currency earned in the AFK World. They are also obtainable through other systems in the main game.


### 8.1 Data Storage


- Gem count is stored in `profile.Data.Gems` (defaults to `0` for new players).
- The `DataService` (in `Manager.luau`) exposes a client-callable `GetGems()` method that returns `profile.Data.Gems or 0`.
- On player join, `ChestServer.server.luau` sets a `Gems` attribute on the player object: `Player:SetAttribute("Gems", profile.Data.Gems or 0)`.


### 8.2 Client Display


The `GemDisplay/Manager.client.luau` script handles the Gem counter in the main UI:


```lua
game.ReplicatedStorage.Remotes.UpdateGems.OnClientEvent:Connect(function(Gems)
    if Gems == 0 then
        script.Parent.Gems.Visible = false
    else
        script.Parent.Gems.Visible = true
    end
    script.Parent.Gems.Text = FormatWithCommas(Gems) .. " $"
end)
```


- The Gem label is **hidden when the count is 0** and shown otherwise.
- Gems are displayed with comma formatting and a `$` suffix (e.g., `1,250 $`).
- On initialization, the script also fetches the current Gem count via `DataService:GetGems()` to set the display immediately.
- The **Profile frame** (`StarterGui/MainUI/Frames/Profile/LocalScript.client.luau`) also shows gems: `"Gems: " .. ShortenNumber(player:GetAttribute("Gems"))`.


### 8.3 Ways to Earn Gems


While the AFK World is the primary passive source, Gems can also be earned through several other systems in the main game:


| Source | Amount | File |
| --- | --- | --- |
| AFK World (passive) | Configurable ( `GemRewardAmount` ) | *Separate place (config: AFKWorldConfig.PlaceId)* |
| New pigeon unlock (first-time discovery) | 1 Gem | `InventoryService.luau` |
| Fuse Machine (pigeon value ≥ 25,580,000) | 1 Gem | `FuseMachine.server.luau` |
| Redeemable codes | Varies | `CodeServer.server.luau` |
| Event rewards (Aquatic, Activity Hub, etc.) | Varies | `AquaticEvent/init.server.luau` , `ActivityHubService.luau` |
| Achievements | Varies | `Achievements/init.server.luau` |


### 8.4 Ways to Spend Gems


| Purchase | Cost | File |
| --- | --- | --- |
| Seabeast Egg (Store #1) | 185 Gems | `StoreManager/init.server.luau` |
| Seabeast Egg (Store #2) | 60 Gems | `StoreManager/init.server.luau` |
| Season Pass Premium unlock | Configurable ( `PremiumGemCost` ) | `SeasonalUpdateService.luau` |


## 9. Remote Event Flow


The complete client ↔ server communication flow:


```lua
-- 1. Player interacts with Goblin NPC (client)
--    Dialog options shown via DialogModule

-- 2. Player selects "Teleport me to AFK world" (client)
ReplicatedStorage.Remotes.AFKWorldTeleport:FireServer("Teleport")

-- 3. AFKWorldService receives request (server)
--    Validates player, reads PlaceId from config
TeleportService:Teleport(AFKWorldConfig.PlaceId, player)

-- 4. Player is teleported to AFK World place
```


| Remote | Direction | Action | Data |
| --- | --- | --- | --- |
| `AFKWorldTeleport` | Client → Server | `"Teleport"` | *none* |


> **⚠️ Important:** The actual AFK World place (configured via `AFKWorldConfig.PlaceId`) is a separate Roblox experience. The gem reward logic runs inside that place's server, **not** in this repository's codebase. This repository only contains the teleport entry point via the Goblin NPC.


## 10. How to Update


To change AFK World settings, edit **only** `AFKWorldConfig.luau`:


| Change | Config Field |
| --- | --- |
| Change destination place | `PlaceId` |
| Rename NPC | `NPCName` |
| Update reward display | `GemRewardAmount` , `RewardIntervalMinutes` |
| Change dialog text | `DialogQuestion` , `DialogOptions` |
| Change teleport quip | `TeleportQuip` |
| Add dismiss responses | `DismissQuips` (array — random pick) |
| Disable feature entirely | `Enabled = false` |


## 11. Summary


| Aspect | Detail |
| --- | --- |
| Feature | AFK World — passive Gem income place |
| Architecture | Config → Service → NPC Script (same as [DirectTrade](DirectTradeScalingEvent)) |
| Config File | `ReplicatedStorage/AFKWorldConfig.luau` |
| Service | `ServerStorage/Services/AFKWorldService.luau` (Knit) |
| NPC Script | `Workspace/AFKWorld/Goblin/dialogScript.server.luau` |
| Entry Point | Goblin NPC at `workspace.AFKWorld.Goblin` |
| Remote Event | `AFKWorldTeleport` (client → server) |
| Destination | Configurable via `AFKWorldConfig.PlaceId` |
| Reward | Configurable via `GemRewardAmount` + `RewardIntervalMinutes` |
| Teleport Method | `TeleportService:Teleport()` (server-side via service) |
| NPC Visual | Client-side head/body tracking via `Goblin.client.luau` |
| Gem Storage | `profile.Data.Gems` in player profile DataStore |
| Gem Display | Comma-formatted with `$` suffix, hidden when 0 |
