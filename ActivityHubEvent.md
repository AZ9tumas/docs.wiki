# Activity Hub Event — Setup Guide


The Activity Hub Event is a **multi-track event** with three progression systems sharing a single currency, plus a shop. It is modeled after the Aquatic Event.


| Track | Pattern | Description |
| --- | --- | --- |
| **Track 1** | Trade NPC | Spend currency via trade menu → pick 1 of 3 rewards |
| **Track 2** | XP NPC | Trade pigeons → earn XP → tier up → direct reward + currency bonus |
| **Track 3** | Collectibles | Collect items scattered on map → earn currency |
| **Shop** | Currency Shop | Spend currency → buy items directly |
| **Portal** | Entry/Exit Teleport | Teleport players into event island with visual effects; portal cycles on/off automatically |
| **Quests** | Collection + Fetch | One-time quest chains: collect N pigeons, or find→deliver an item for rewards |


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `ActivityHubConfig.luau` | ReplicatedStorage | All configuration — edit this per event |
| `ActivityHubService.luau` | ServerStorage/Services | Knit service — all server logic |
| `dialogScript.server.luau` | .../ActivityHubTradeNPC/ | Trade NPC dialogue (client) |
| `dialogScript.server.luau` | .../ActivityHubXPNPC/ | XP NPC dialogue (client) |
| `dialogScript.server.luau` | .../ActivityHubShopNPC/ | Shop NPC dialogue (client) |
| `ActivityHub.client.luau` | StarterGui | XP billboard display + collectible touch handling |
| `dialogScript.server.luau` | .../ActivityHubCollectQuestNPC/ | Collection quest NPC (Pirate Pigeon) |
| `dialogScript.server.luau` | .../ActivityHubFetchGiveNPC/ | Fetch quest giver NPC (Fish Key) |
| `dialogScript.server.luau` | .../ActivityHubFetchReceiveNPC/ | Fetch quest receiver NPC (Seabeast) |
| `ShopUIHandler.luau` | ReplicatedStorage/Modules | Shared shop UI module (reusable for Zen Shop too) |


## 2. Configuration (ActivityHubConfig.luau)


```lua
local ActivityHubConfig = {}

-- General
ActivityHubConfig.Enabled = false
ActivityHubConfig.EventName = "Aquatic"
ActivityHubConfig.CurrencyName = "Starfish"
ActivityHubConfig.MainFolderName = "AquaticEvent"
ActivityHubConfig.ProfileKey = "AquaticEvent"
ActivityHubConfig.CurrencyField = "Starfish"

-- Track 1: Trade NPC
ActivityHubConfig.TradeMenuFrameName = "AquaticTradeMenu"
ActivityHubConfig.BalanceIntValue = "PlayerStarfish"    -- IntValue for currency balance
ActivityHubConfig.AddedIntValue = "StarfishAdded"      -- IntValue for selected spend
ActivityHubConfig.MinTradeAmount = 5
ActivityHubConfig.HighlightItem = "Aquatic Egg"
ActivityHubConfig.TradeRewardTiers = { ... }  -- 22 tiers from AquaticCrabInfo

-- Track 2: XP NPC
ActivityHubConfig.XPBaseXP = 100
ActivityHubConfig.XPMultiplier = 1.3
ActivityHubConfig.XPMaxTier = 40
ActivityHubConfig.StarfishPerTierBase = 5
ActivityHubConfig.XPTierRewards = { ... }  -- 40 tiers from AquaticOctoInfo

-- Track 3: Collectibles
ActivityHubConfig.CollectibleRewardMin = 1
ActivityHubConfig.CollectibleRewardMax = 5
ActivityHubConfig.CollectibleMaxPerReset = 90
ActivityHubConfig.CollectibleResetTime = 1260
ActivityHubConfig.CollectibleMaxPerSecond = 10

-- Shop
ActivityHubConfig.ShopFrameName = "AquaticShop"
ActivityHubConfig.ShopItems = { ["Size Spray"] = { Cost = 10, Type = "Tool" }, ... }

-- Portal
ActivityHubConfig.PortalEnabled = true
ActivityHubConfig.PortalDuration = 1200              -- seconds portal stays open
ActivityHubConfig.PortalCooldown = 600               -- seconds portal stays inactive before reactivating
ActivityHubConfig.PortalEntryPath = "Portal.Portal"
ActivityHubConfig.PortalExitPath = "PortalLeave.PortalMain"
ActivityHubConfig.PortalSpawnName = "SpawnLocation"
ActivityHubConfig.PortalAppearPath = "Appear"
ActivityHubConfig.PortalAttribute = "Underwater"
ActivityHubConfig.PortalFadeDuration = 1.1
ActivityHubConfig.PortalEffectsFolder = "Effects"

-- Quests
ActivityHubConfig.Quests = {
    PiratePigeon = { Type = "Collection", RequiredPigeonName = "Pirate Pigeon",
        RequiredCount = 10, Rewards = { ... }, ProfileField = "PiratePigeon" },
    FishKey = { Type = "Fetch", Rewards = { ... },
        FindProfileField = "ClaimedKey", DeliverProfileField = "SeabeastTask" },
}

-- Wealth-Tier Collectible Spawning (read by global event module)
ActivityHubConfig.CollectibleSpawnTiers = {
    { threshold = 1000000000, countMin = 78, countMax = 130, ... },
    ...
}
```


## 3. Dependencies


### 3.1 Trade NPC Model


Place under `workspace` or any workspace folder. The Trade NPC handles the "spend currency → pick 1 of 3 rewards" flow.


```
.../ActivityHubTradeNPC (Model)
├── Head (MeshPart)
│   └── gui (BillboardGui)
│       └── ProximityPrompt (ProximityPrompt)
├── dialogScript (LocalScript — .server.luau)
│   └── Reward (ScreenGui) — pick-1-of-3 template
│       └── Holder (Frame)
│           ├── First (Frame)
│           │   ├── Title (TextLabel)
│           │   ├── Main (Frame)
│           │   │   ├── Title (TextLabel)
│           │   │   └── Icon (ImageLabel)
│           │   └── Claim (TextButton)
│           ├── Second (Frame) — same as First
│           └── Third (Frame) — same as First
└── HumanoidRootPart, etc. (standard NPC parts)
```


### 3.2 XP NPC Model


Place under `workspace` or any workspace folder. The XP NPC handles the "trade pigeon → gain XP → tier up" flow. Must have a **BillboardGui** as a direct child of the model (NOT inside Head).


```
.../ActivityHubXPNPC (Model)
├── Head (MeshPart)
│   └── gui (BillboardGui)
│       └── ProximityPrompt (ProximityPrompt)
├── BillboardGui (BillboardGui) — progress display (direct child of model)
│   ├── RewardImage (Frame)
│   │   ├── IconImg (ImageLabel) — next tier reward icon
│   │   ├── NameLabel (TextLabel) — next reward name + amount
│   │   ├── RayOne (ImageLabel) — decorative ray (optional, rotating)
│   │   └── RayTwo (ImageLabel) — decorative ray (optional, rotating)
│   ├── RewardImage2 (Frame) — optional, shows currency bonus
│   │   └── NameLabel (TextLabel) — "+X Starfish" text
│   └── ProgressBar (Frame)
│       ├── Progress (Frame) — fill bar (Size.X.Scale = 0..1)
│       └── AmountLeft (TextLabel) — "XP / GoalXP"
├── dialogScript (LocalScript — .server.luau)
└── HumanoidRootPart, etc. (standard NPC parts)
```


### 3.3 Shop NPC Model


Place under `workspace` or any workspace folder. The Shop NPC opens the currency shop frame.


```
.../ActivityHubShopNPC (Model)
├── Head (MeshPart)
│   └── gui (BillboardGui)
│       └── ProximityPrompt (ProximityPrompt)
├── dialogScript (LocalScript — .server.luau)
└── HumanoidRootPart, etc. (standard NPC parts)
```


### 3.4 Trade Menu UI


Located in `PlayerGui.MainUI.Frames.<TradeMenuFrameName>` (e.g. `AquaticTradeMenu`). Same structure as DUO/Prehistoric trade menus. Uses the shared `TradeMenuHandler.luau` module.


```
PlayerGui.MainUI.Frames
└── AquaticTradeMenu (Frame)
    ├── Top (Frame)
    │   └── DisplayPoints (Frame)
    │       └── Title (TextLabel) — currency balance
    ├── PlayerStarfish (IntValue) — available currency (name set by BalanceIntValue config)
    ├── StarfishAdded (IntValue) — spend amount (name set by AddedIntValue config)
    ├── Amount (TextLabel) — formatted spend amount
    ├── Trade (TextButton) — submit spend
    ├── More10 / More100 / More1000 / MAX (TextButton) — increment buttons
    ├── Less10 / Less100 / Less1000 / MIN (TextButton) — decrement buttons
    └── Close (TextButton) — optional
```


> **📝 Note:** The IntValue names are **configurable** via `BalanceIntValue` and `AddedIntValue` in ActivityHubConfig (defaults: `"PlayerStarfish"` / `"StarfishAdded"` for Aquatic). The `TradeMenuHandler` module connects the increment/decrement buttons (More10, Less100, MAX, MIN, etc.) directly — individual LocalScripts inside buttons are optional but will still work if present.


### 3.5 Shop UI


Located in `PlayerGui.MainUI.Frames.<ShopFrameName>` (e.g. `AquaticShop`). Uses the shared `ShopUIHandler.luau` module.


```
PlayerGui.MainUI.Frames
└── AquaticShop (Frame)
    ├── Top (Frame)
    │   ├── DisplayPoints (Frame)
    │   │   └── Title (TextLabel) — currency balance
    │   └── Close (TextButton) — close shop (optional)
    └── ScrollingFrame (ScrollingFrame)
        ├── Size Spray (Frame) [Attribute: Buyable = true]
        │   ├── Buy (TextButton)
        │   ├── Title (TextLabel) — item name (optional)
        │   └── Icon (ImageLabel) — item icon (optional)
        ├── Aquatic Egg (Frame) [Attribute: Buyable = true]
        │   └── ...
        └── ... (one Frame per shop item)
```


> **⚠️ Important:** Each shop item Frame must have the `Buyable` attribute set to `true`. The Frame's **Name** must exactly match the key in `ActivityHubConfig.ShopItems` (e.g. `"Size Spray"`, `"Aquatic Egg"`). Each Frame must contain a `Buy` TextButton.


### 3.6 Reward Template (Reward ScreenGui)


A "Reward" ScreenGui must be a child of the Trade NPC's `dialogScript`. This is the same structure used by all other event systems ([DirectTrade](DirectTradeScalingEvent), [TimeGated](TimeGatedTradeEvent), [DualProgress](DualProgressEvent), [EventUpdate](EventUpdate)).


See [DirectTradeScalingEvent](DirectTradeScalingEvent) for the full Reward template structure breakdown.


### 3.7 Collectibles Folder


A folder in workspace for spawned collectibles. The client script looks for `workspace[MainFolderName][CurrencyName]` (e.g. `workspace.AquaticEvent.Starfish`) or `workspace[MainFolderName].Collectibles`.


```
workspace
└── AquaticEvent (Folder)
    ├── Starfish (Folder) — collectibles spawn here
    │   ├── Star1 (BasePart) — spawned by global event
    │   └── Star2 (BasePart)
    ├── ActivityHubTradeNPC (Model) — optional, can be top-level
    ├── ActivityHubXPNPC (Model)
    └── ActivityHubShopNPC (Model)
```


### 3.8 Remotes (auto-created)


- `ActivityHubTrade` — Trade NPC: spend currency + claim rewards
- `ActivityHubXP` — XP NPC: pigeon → XP trade
- `ActivityHubXPUpdate` — Server → client XP/tier progress updates
- `ActivityHubCollect` — Collectible touch → server
- `ActivityHubShop` — Shop purchases + currency sync
- `ActivityHubCurrencyUpdate` — Server → client currency balance sync


### 3.9 DataStore


```lua
profile.Data[ProfileKey] = {
    [CurrencyField] = 0,   -- e.g. profile.Data.AquaticEvent.Starfish
    XP = 0,                  -- Current XP for current tier
    Tier = 1,               -- Current tier (1 to XPMaxTier)
}
```


## 4. Shared UI Modules


### 4.1 TradeMenuHandler (ReplicatedStorage/Modules/TradeMenuHandler.luau)


Handles the trade menu UI for Track 1. Same module used by [TimeGatedTrade](TimeGatedTradeEvent) and [DualProgressEvent](DualProgressEvent). See [TimeGatedTradeEvent](TimeGatedTradeEvent) for details.


### 4.2 ShopUIHandler (ReplicatedStorage/Modules/ShopUIHandler.luau)


Handles the shop UI for direct item purchases. **Reusable for any currency shop** — can also be used for the Zen Shop by pointing to a different frame name and remote.


Expected shop frame structure:


```
<ShopFrame> (Frame)
├── Top (Frame)
│   ├── DisplayPoints (Frame)
│   │   └── Title (TextLabel) — currency balance
│   └── Close (TextButton) — optional
└── ScrollingFrame (ScrollingFrame)
    ├── <ItemName> (Frame) [Attribute: Buyable = true]
    │   └── Buy (TextButton)
    └── ...
```


Usage:


```lua
local ShopUIHandler = require(ReplicatedStorage.Modules.ShopUIHandler)
ShopUIHandler.init({
    player = player,
    shopFrameName = "AquaticShop",     -- or "ZenShop"
    shopRemote = remotes.ActivityHubShop, -- or remotes.ZenShop
})
```


### 4.3 RewardUIHandler (ReplicatedStorage/Modules/RewardUIHandler.luau)


Handles the pick-1-of-3 reward UI for Track 1. Same module used by all other event systems. See [DirectTradeScalingEvent](DirectTradeScalingEvent) for details.


## 5. XP Formula


XP required per tier follows an exponential curve:


```lua
goalXP = floor(XPBaseXP × XPMultiplier ^ (tier - 1))

-- With defaults (BaseXP=100, Multiplier=1.3):
-- Tier 1: 100 XP
-- Tier 2: 130 XP
-- Tier 5: 285 XP
-- Tier 10: 1,060 XP
-- Tier 20: 14,563 XP
-- Tier 40: 2,744,789 XP
```


XP gained from pigeons:


```lua
XP = floor(GetBeaksPerSecond(weight, pigeonInfo) × mutationMultiplier)
```


On tier-up:


- XP resets to 0 (excess XP is lost)
- Player receives the tier's direct reward (from `XPTierRewards`)
- Player receives bonus currency: `StarfishPerTierBase × tier`


## 6. Collectible System — Setup & Rate Limiting


Collectibles are physical parts (e.g. Starfish) scattered in a workspace folder. When a player touches one, the client fires a remote and the server awards a random amount of currency (rate-limited).


### 6.1 Collectible Workspace Setup


1. **Create the folder:** Inside `workspace[MainFolderName]`, create a Folder named after your `CurrencyName` (e.g. `"Starfish"`). Alternatively, name it `"Collectibles"` — the client checks for both.
2. **Add collectible parts:** Place `BasePart` instances (Part, MeshPart, etc.) inside the folder. Each part is one collectible. The original Aquatic event used MeshParts with:
  - Floating animation: Y position oscillates with a 1.2s TweenService loop
  - Spinning: 360° Y rotation every 2.5s with TweenService
  - Touch effect: Fades Transparency to 1 then Destroys
  - Sound: Each part had a child `Sound` that plays on touch
3. **How touch works:** The client (`ActivityHub.client.luau`) connects `Touched` on every BasePart in the folder. When the local player's character touches one, it fires `ActivityHubCollect:FireServer()` and destroys the part locally. The server validates rate limits and awards currency.
4. **Auto-connect new parts:** The client also listens for `ChildAdded` on the folder, so parts spawned at runtime (e.g. by the global event spawn logic) are automatically connected.


```
workspace[MainFolderName] (Folder)
├── Starfish (Folder) — or whatever CurrencyName is (also accepts "Collectibles")
│   ├── Star1 (MeshPart or Part) — any BasePart
│   │   └── Sound (Sound) — optional, plays on touch
│   ├── Star2 (MeshPart or Part)
│   └── ... more collectible parts
```


### 6.2 Rate Limiting Config


| Setting | Default | Description |
| --- | --- | --- |
| `CollectibleRewardMin` | 1 | Min currency per collection |
| `CollectibleRewardMax` | 5 | Max currency per collection |
| `CollectibleMaxPerReset` | 90 | Max collections per reset window |
| `CollectibleResetTime` | 1260s (21 min) | Reset window duration |
| `CollectibleMaxPerSecond` | 10 | Anti-spam: max fires per second |


> **📝 Note:** **Respawning:** The service does NOT auto-respawn collectibles — that is handled by the global event module (`Events/Aquatic.luau`) which spawns collectibles per-player based on wealth tiers (see §10). If you want static collectibles that respawn, add respawn logic in the event module or use a separate server script that clones parts back into the folder after a delay.


## 7. Shop Items


Each item in `ShopItems` maps an item name to a table with `Cost` and `Type` fields. The item name must match the Frame name in the shop ScrollingFrame. The `Type` field determines how the item is added to inventory: `"Egg"` items get Weight/Mutation properties, `"Tool"` items are added directly.


| Item | Cost (Starfish) | Type |
| --- | --- | --- |
| Size Spray | 10 | Tool |
| Luck Spray | 10 | Tool |
| Giant Size Spray | 20 | Tool |
| Giant Luck Spray | 20 | Tool |
| Zombie Egg | 80 | Egg |
| Aquatic Egg | 90 | Egg |
| Space Egg | 135 | Egg |
| Secret Egg | 175 | Egg |
| Creature Egg | 235 | Egg |
| Ancient Egg | 600 | Egg |


## 8. Portal System


The portal teleports players into an event island. It **cycles automatically**: the portal opens for `PortalDuration` seconds, then closes and kicks everyone out, stays inactive for `PortalCooldown` seconds, then reactivates — repeating indefinitely. Entry/exit use ProximityPrompts with fade→teleport→effect flow.


### 8.1 Portal Workspace Structure


All portal parts must be inside the `workspace[MainFolderName]` folder. The path fields in config use **dot-separated paths relative to that folder**:


```
workspace[MainFolderName] (Folder)
├── Portal (Model or Folder)
│   ├── Portal (Part) — the actual entry portal part (PortalEntryPath = "Portal.Portal")
│   │   └── ProximityPrompt (ProximityPrompt) — "Enter" prompt, Enabled toggled by service
│   ├── Beam(s) (Beam) — visual beams, enabled on event start, disabled on end
│   └── ParticleEmitter(s) (ParticleEmitter) — portal particle effects
├── PortalLeave (Model or Folder)
│   └── PortalMain (Part) — the exit portal part (PortalExitPath = "PortalLeave.PortalMain")
│       └── ProximityPrompt (ProximityPrompt) — "Leave" prompt, always available inside island
├── SpawnLocation (SpawnLocation or Part) — where players land after entering portal
├── Appear (Folder) — effects that play when portal opens/closes
│   ├── Sound (Sound) — plays on open and close
│   └── ParticleEmitter(s) (ParticleEmitter) — set EmitCount attribute to control burst count
├── Effects (Folder) — client effect LocalScripts cloned on teleport
│   ├── FadeEffect (LocalScript) — screen fade overlay
│   ├── EnterEffect (LocalScript) — environment changes on entering island
│   └── LeaveEffect (LocalScript) — environment restoration on leaving island
└── Map (Model) — the island/area geometry (just place your map model here)
```


### 8.2 Step-by-Step Portal Setup


1. **Create the main folder:** In workspace, create a Folder named to match your `MainFolderName` config (e.g. `"AquaticEvent"`).
2. **Create entry portal:** Inside the folder, create a Model named `Portal`. Inside it, create a Part named `Portal` (this is the touchable entry). Add a `ProximityPrompt` as a child of that Part (set `ActionText` to something like "Enter Island"). Add Beams and ParticleEmitters to the Portal model for visual effects.
3. **Create exit portal:** Inside the main folder, create a Model named `PortalLeave`. Inside it, create a Part named `PortalMain`. Add a `ProximityPrompt` as child (ActionText = "Leave Island").
4. **Place SpawnLocation:** Inside the main folder, add a `SpawnLocation` (or a Part) where players will teleport to when entering. Position it inside your map/island area.
5. **Create Appear folder:** Inside the main folder, create a Folder named `Appear`. Add a `Sound` (plays when portal opens/closes) and one or more `ParticleEmitter`s with an `EmitCount` integer attribute (controls burst count).
6. **Create Effects folder:** Inside the main folder, create a Folder named `Effects` containing three `LocalScript`s:


**FadeEffect** — Creates a blue ScreenGui overlay and tweens it from transparent to opaque (1 second). Example from Aquatic:

```lua
local UI = Instance.new("Frame")
UI.Size = UDim2.new(1,0,1,0)
UI.BackgroundColor3 = Color3.fromRGB(132, 185, 250)
UI.Transparency = 1
UI.Visible = true
-- Parent to ScreenGui in PlayerGui, then tween Transparency to 0
game.TweenService:Create(UI, TweenInfo.new(1), {Transparency = 0}):Play()
game.TweenService:Create(game.Workspace.CurrentCamera, TweenInfo.new(1), {FieldOfView = 90}):Play()
```

**EnterEffect** — Sets underwater environment (low gravity, blue fog). Example:

```lua
game.Workspace.Gravity = 10
game.Lighting.FogEnd = 750
game.Lighting.FogColor = Color3.fromRGB(132, 185, 250)
```

**LeaveEffect** — Restores normal environment. Example:

```lua
game.Workspace.Gravity = 196.2
game.Lighting.FogEnd = 1000000
game.Lighting.FogColor = Color3.fromRGB(200, 170, 250)
```
7. **Place your Map:** Create a Model named `Map` inside the main folder containing all your island/area geometry.
8. **Configure:** In `ActivityHubConfig.luau`, set `PortalEnabled = true` and adjust paths if your naming differs from defaults.


> **📝 Note:** **How paths resolve:** `PortalEntryPath = "Portal.Portal"` resolves to `workspace[MainFolderName].Portal.Portal`. The service walks the dot-separated path starting from the main folder. If you rename the container Model to `"Gateway"` and the Part to `"Pad"`, set `PortalEntryPath = "Gateway.Pad"`.


### 8.3 Portal Config Fields


| Field | Default | Description |
| --- | --- | --- |
| `PortalEnabled` | true | Whether portal system is active |
| `PortalDuration` | 1200 | Seconds portal stays open (20 min) |
| `PortalCooldown` | 600 | Seconds portal stays inactive before reactivating (10 min) |
| `PortalEntryPath` | "Portal.Portal" | Dot-path from MainFolderName to entry Part |
| `PortalExitPath` | "PortalLeave.PortalMain" | Dot-path from MainFolderName to exit Part |
| `PortalSpawnName` | "SpawnLocation" | Name of SpawnLocation inside MainFolderName |
| `PortalAppearPath` | "Appear" | Name of appear effects folder |
| `PortalAttribute` | "Underwater" | Character attribute set while inside island |
| `PortalFadeDuration` | 1.1 | Seconds to wait during fade before teleport |
| `PortalEffectsFolder` | "Effects" | Folder containing FadeEffect/EnterEffect/LeaveEffect |


### 8.4 Portal Behavior (Flow)


The portal runs in a **continuous cycle** managed by a `task.spawn` loop in `KnitStart`:

1. **Portal activates:** Appear particles emit, sound plays, portal beams/particles enable, entry ProximityPrompt enables. `PortalEventOn = true`.
2. **Player enters (while active):** Cooldown check → clone FadeEffect to character → wait `PortalFadeDuration` (1.1s) → set `PortalAttribute` on character → teleport to SpawnLocation CFrame → clone EnterEffect
3. **Player exits voluntarily:** Clone FadeEffect → wait → clear attribute → teleport to player's plot SpawnLocation (fallback: `workspace.SellPart`) → clone LeaveEffect
4. **Duration expires (`PortalDuration` seconds):** Portal deactivates — all players auto-kicked out (same exit flow applied to each), portal visual effects disabled, entry prompt disabled, Appear effects play again. `PortalEventOn = false`.
5. **Cooldown period (`PortalCooldown` seconds):** Portal is inactive. Entry prompt is disabled; players cannot enter. The exit prompt remains connected so any remaining players can leave.
6. **Cooldown ends:** Loop returns to step 1 — portal reactivates.

```
┌─────────────┐     PortalDuration      ┌──────────────┐     PortalCooldown     ┌─────────────┐
│   ACTIVE    │ ──────────────────────► │   INACTIVE   │ ──────────────────────► │   ACTIVE    │ ...
│ prompt ON   │  (kick all at expiry)   │  prompt OFF  │  (wait, then reopen)   │ prompt ON   │
└─────────────┘                         └──────────────┘                         └─────────────┘
```


> **⚠️ Important:** **Effect scripts are cloned to `player.Character`** and auto-destroyed after 10 seconds via `Debris`. They run immediately upon being parented. Portal connections are stored and disconnected if the service restarts. `PlayersInIsland` and `PortalCD` per-player state is cleaned up on `PlayerRemoving`.


## 9. Quest System


Two quest types are supported, both one-time per player:


### 9.1 Collection Quest (Pirate Pigeon pattern)


Player collects N specific pigeons and trades them to an NPC one at a time. When all N are traded, rewards are given.


| Field | Description |
| --- | --- |
| `Type` | `"Collection"` |
| `RequiredPigeonName` | Pigeon name that must match (e.g. "Pirate Pigeon") |
| `RequiredCount` | Number of pigeons needed (e.g. 10) |
| `Rewards` | Array of `{ Type, Amount }` — given when quest completes |
| `ProfileField` | DataStore field tracking count (e.g. "PiratePigeon") |


**Server validation:** Verifies pigeon ownership by ID, checks pigeon name matches `RequiredPigeonName`, removes from inventory + character/backpack, increments count. If count < required, shows progress notification (e.g. "3/10 Pirate Pigeons"). At required count, gives all rewards.


### 9.2 Fetch Quest (Fish Key pattern)


Two-step quest: player finds an item from one NPC, then delivers it to another NPC.


| Field | Description |
| --- | --- |
| `Type` | `"Fetch"` |
| `FindProfileField` | Bool flag set when item is found (e.g. "ClaimedKey") |
| `DeliverProfileField` | Bool flag set when item is delivered (e.g. "SeabeastTask") |
| `Rewards` | Array of `{ Type, Amount }` — given on delivery |


**Two NPCs required:**


- **Give NPC** (ActivityHubFetchGiveNPC): fires `"Find"` action → sets FindProfileField = true
- **Receive NPC** (ActivityHubFetchReceiveNPC): fires `"Deliver"` action → checks FindProfileField, gives rewards, sets DeliverProfileField = true


### 9.3 Quest NPC Models


```
ActivityHubCollectQuestNPC (Model)
├── Head (Part)
│   └── gui (BillboardGui) — NPC name/dialog display
├── HumanoidRootPart (Part)
├── ProximityPrompt (ProximityPrompt)
└── dialogScript.server.luau (LocalScript)

ActivityHubFetchGiveNPC (Model)
├── Head (Part)
│   └── gui (BillboardGui)
├── HumanoidRootPart (Part)
├── ProximityPrompt (ProximityPrompt)
└── dialogScript.server.luau (LocalScript)

ActivityHubFetchReceiveNPC (Model)
├── Head (Part)
│   └── gui (BillboardGui)
├── HumanoidRootPart (Part)
├── ProximityPrompt (ProximityPrompt)
└── dialogScript.server.luau (LocalScript)
```


> **📝 Note:** **Quest reward types:** `"Gems"` adds to profile.Data.Gems, `"Currency"` adds to event currency (Starfish). Both types are supported in quest reward arrays.


### 9.4 Quest Remotes


| Remote | Direction | Purpose |
| --- | --- | --- |
| `ActivityHubQuestCollect` | Client → Server | Trade a pigeon for collection quest (sends pigeonId) |
| `ActivityHubQuestFetch` | Client → Server | Find or deliver for fetch quest (sends "Find" or "Deliver") |


## 10. Wealth-Tier Collectible Spawning


The global event module (`Events/Aquatic.luau`) spawns different numbers of collectibles based on each player's total beaks (wealth). Higher wealth → more spawns with shorter delays. This is **separate from the rate-limiting in ActivityHubService** — the spawn tiers control how many collectibles appear per player per event trigger, while the service rate-limits how many the player can actually collect.


| Beaks Threshold | Spawn Count | Delay (seconds) |
| --- | --- | --- |
| > 1,000,000,000 | 78–130 | 11.1–12 |
| > 100,000,000 | 65–78 | 15 |
| > 1,000,000 | 52–65 | 16.5 |
| > 100,000 | 46–65 | 16.5 |
| 0+ | 39–52 | 16.5 |


> **⚠️ Important:** **CollectibleSpawnTiers is read by the global event module** (in `Events/Aquatic.luau`), NOT by ActivityHubService. The service only handles the rate-limiting and reward logic when a player touches a collectible.


## 11. Aquatic Event — Original NPC Characters


The original Aquatic Event used these NPC model names and character roles. All were placed inside `workspace.AquaticEvent`:


| Model Name | Dialog ID | Role | Track | Character Theme |
| --- | --- | --- | --- | --- |
| `Pigeon6` / `Pigeon6Dia` | "Showcase NPC2" | **Trade NPC (Crab)** | Track 1 — Trade Menu | Crab — opens `AquaticTradeMenu` , "Show me the trade menu." |
| `Pigeon3` / `Pigeon3Dia` | "Showcase NPC event" | **XP NPC (Octopus)** | Track 2 — XP Tiers | Octopus — "Give me pigeons for rewards! i'll be leaving soon." Offers Gold Sprays, Creature/Ancient Eggs. |
| `Pigeon1` / `Pigeon1Dia` | "Showcase NPC1" | **Shop NPC** | Shop | Generic shopkeeper — "Show me the Aquatic Shop" / "How do i get starfish?" Opens `AquaticShop` frame. |
| `Pigeon2` / `Pigeon2Dia` | "Showcase NPC1" | **Pirate Pigeon Quest NPC** | Quest: Collection | Pirate-themed — "Take this Pirate Pigeon" / "Bring me 10 'Pirate Pigeons' for a reward." Responses: "i would chase you but i dont have a leg.." |
| `Pigeon4Dia` | "Showcase NPC3" | **Fish Key NPC (Give)** | Quest: Fetch (Find) | Fish — "Bulp bulp bulp" / "Give me something." → gives fish key 🔑. No separate visual model. |
| `Pigeon5` / `Pigeon5Dia` | "Showcase NPC1" | **Seabeast NPC (Receive)** | Quest: Fetch (Deliver) | Seabeast — "I have the key" / "Bring me the fish key." Responses: "Dont waste my time or i will drown you.." |


> **📝 Note:** **Model pairs:** Each NPC has a visual model (`PigeonX`) and a dialogue holder (`PigeonXDia`) as separate objects in workspace. The dialogue script + ProximityPrompt are on the `Dia` model. Exception: `Pigeon4Dia` has no matching `Pigeon4` visual model (dialogue-only). Also present in the folder: `Map` (the underwater island geometry) and `BeakEffect.client.luau` (VFX script cloned on beak rewards).


### 11.1 Original Workspace Layout


```
workspace.AquaticEvent (Folder)
├── Pigeon1 (Model) — Shop NPC visual model
├── Pigeon1Dia (Model) — Shop NPC dialogue + ProximityPrompt
├── Pigeon2 (Model) — Pirate Pigeon Quest NPC visual
├── Pigeon2Dia (Model) — Pirate Quest dialogue
├── Pigeon3 (Model) — Octopus XP NPC visual
├── Pigeon3Dia (Model) — Octopus XP dialogue + BillboardGui
├── Pigeon4Dia (Model) — Fish Key NPC (dialogue only, no visual pair)
├── Pigeon5 (Model) — Seabeast NPC visual
├── Pigeon5Dia (Model) — Seabeast dialogue
├── Pigeon6 (Model) — Crab Trade NPC visual
├── Pigeon6Dia (Model) — Crab Trade dialogue
├── Map (Model) — underwater island geometry
├── Portal (Model) — entry portal with beams/particles
│   └── Portal (Part) + ProximityPrompt
├── PortalLeave (Model) — exit portal
│   └── PortalMain (Part) + ProximityPrompt
├── SpawnLocation (SpawnLocation) — teleport target inside island
├── Appear (Folder) — portal appear/disappear effects
└── Starfish (Folder) — collectible parts
```


## 12. Recreating the Aquatic Event — Full Steps


Follow these steps to recreate the exact Aquatic Event using the Activity Hub system:


### Step 1: Config


Set in `ActivityHubConfig.luau`:


- `Enabled = true`
- `EventName = "Aquatic"`, `CurrencyName = "Starfish"`
- `MainFolderName = "AquaticEvent"`
- `ProfileKey = "AquaticEvent"`, `CurrencyField = "Starfish"`


### Step 2: Create Main Folder


In Workspace, create a **Folder** named `"AquaticEvent"`. Everything goes inside this folder.


### Step 3: Trade NPC (Crab — Pigeon6/Pigeon6Dia)


1. Create NPC Model with `Head > gui` (BillboardGui) + `ProximityPrompt` + `HumanoidRootPart`
2. Add `ActivityHubTradeNPC/dialogScript.server.luau` as child
3. Add `Reward` ScreenGui template as child of the dialogScript (Holder > First/Second/Third with Title, Main > Icon + Title, Claim)
4. Create `"AquaticTradeMenu"` Frame in `PlayerGui.MainUI.Frames` with trade menu structure (Top > DisplayPoints > Title, PlayerStarfish/StarfishAdded IntValues, Amount, Trade button, increment/decrement buttons)


### Step 4: XP NPC (Octopus — Pigeon3/Pigeon3Dia)


1. Create NPC Model with `Head > gui` (BillboardGui) + `ProximityPrompt`
2. Add `ActivityHubXPNPC/dialogScript.server.luau` as child
3. Add a separate **BillboardGui** as direct child of Model (NOT inside Head) with progress display: `RewardImage > IconImg + NameLabel`, `ProgressBar > Progress + AmountLeft`
4. Config: `XPBaseXP = 100`, `XPMultiplier = 1.3`, `XPMaxTier = 40`, populate `XPTierRewards` with 40 tiers from AquaticOctoInfo


### Step 5: Shop NPC (Pigeon1/Pigeon1Dia)


1. Create NPC Model with `Head > gui` + `ProximityPrompt`
2. Add `ActivityHubShopNPC/dialogScript.server.luau` as child
3. Create `"AquaticShop"` Frame in `PlayerGui.MainUI.Frames` with shop structure (Top > DisplayPoints > Title, ScrollingFrame with item Frames having `Buyable = true` attribute and Buy TextButton)
4. Set `ShopFrameName = "AquaticShop"` in config, populate `ShopItems` with 10 items


### Step 6: Portal


1. Inside `workspace.AquaticEvent`, create **Portal** (Model) containing a Part named `"Portal"` with a `ProximityPrompt`. Add `Beam`s and `ParticleEmitter`s for visual effects.
2. Create **PortalLeave** (Model) containing a Part named `"PortalMain"` with a `ProximityPrompt`. Place this inside your underwater island area.
3. Create a **SpawnLocation** inside the main folder, positioned where players should appear after entering.
4. Create an **Appear** (Folder) containing a `Sound` and `ParticleEmitter`s (set `EmitCount` attribute on each emitter).
5. Create an **Effects** (Folder) containing 3 `LocalScript`s:
  - `FadeEffect` — creates blue screen overlay, tweens Transparency 1→0 over 1s, adjusts camera FOV to 90
  - `EnterEffect` — sets `Workspace.Gravity = 10`, `Lighting.FogEnd = 750`, `Lighting.FogColor = Color3.fromRGB(132, 185, 250)`
  - `LeaveEffect` — restores `Workspace.Gravity = 196.2`, `Lighting.FogEnd = 1000000`, `Lighting.FogColor = Color3.fromRGB(200, 170, 250)`
6. Set `PortalEnabled = true`, `PortalDuration = 1200`, `PortalCooldown = 600` in config


### Step 7: Map


Place your island/underwater map geometry as a **Model** named `"Map"` inside `workspace.AquaticEvent`. Position the PortalLeave exit and SpawnLocation within the map area.


### Step 8: Collectibles


1. Create a **Folder** named `"Starfish"` inside `workspace.AquaticEvent`
2. Place `MeshPart` or `Part` instances inside (each is one collectible)
3. Optional: add a `Sound` child to each part for touch feedback, add animation scripts for floating/spinning
4. The global event module (`Events/Aquatic.luau`) will spawn additional collectibles per-player based on wealth tiers at runtime — the folder just needs to exist
5. Configure rate limits in config: `CollectibleRewardMin = 1`, `CollectibleRewardMax = 5`, etc.


### Step 9: Quests


1. **Pirate Pigeon Quest (Pigeon2/Pigeon2Dia):** Create NPC with `ActivityHubCollectQuestNPC/dialogScript.server.luau`. Config: `RequiredPigeonName = "Pirate Pigeon"`, `RequiredCount = 10`, rewards = 15 Gems + 50 Starfish
2. **Fish Key Quest — Give NPC (Pigeon4Dia):** Create NPC with `ActivityHubFetchGiveNPC/dialogScript.server.luau`
3. **Fish Key Quest — Receive NPC (Pigeon5/Pigeon5Dia):** Create NPC with `ActivityHubFetchReceiveNPC/dialogScript.server.luau`. Config: rewards = 10 Gems + 45 Starfish


### Step 10: DataStore


The service auto-initializes profile data under `profile.Data.AquaticEvent` with fields: `Starfish`, `XP`, `Tier`, `PiratePigeon`, `ClaimedKey`, `SeabeastTask`. No manual setup required.


### Step 11: Final


1. Ensure `ActivityHub.client.luau` is in StarterGui
2. Set `Enabled = true` in `ActivityHubConfig.luau`
3. Test: portal entry/exit, all 3 NPC interactions, collectible touch, shop purchases, quest completion


## 13. Quick Setup Checklist


1. Edit `ActivityHubConfig.luau` — set event name, currency, rewards, shop items, portal paths, quests
2. Create 3 core NPC models in Workspace (Trade, XP, Shop) with proper structure
3. Create quest NPC models: CollectQuestNPC, FetchGiveNPC, FetchReceiveNPC (if quests enabled)
4. Add "Reward" ScreenGui template as child of Trade NPC's dialogScript
5. Create trade menu frame in `PlayerGui.MainUI.Frames` (matching TradeMenuFrameName)
6. Create shop frame in `PlayerGui.MainUI.Frames` (matching ShopFrameName)
7. Create collectibles folder in `workspace[MainFolderName][CurrencyName]`
8. Add BillboardGui to XP NPC model (direct child, NOT inside Head)
9. Create Portal + PortalLeave parts with ProximityPrompts (if portal enabled)
10. Create Effects folder with FadeEffect/EnterEffect/LeaveEffect LocalScripts
11. Create Appear folder with ParticleEmitters + Sound
12. Set `Enabled = true` in config
13. Test all tracks, portal, quests, and shop
