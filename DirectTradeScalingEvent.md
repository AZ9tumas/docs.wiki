# Direct Trade Scaling Event


A "Direct Trade Scaling Event" is the simplest trade pattern:
**trade pigeon → get 3 reward options → pick 1 → pigeon consumed**.
No mutation required, no currency step, no season pass.
Modeled after GreedySmith / Prehistoric / AquaticCrab.


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `DirectTradeConfig.luau` | ReplicatedStorage | All configuration — edit this per event |
| `DirectTradeService.luau` | ServerStorage/Services | Knit service — all server logic |
| `dialogScript.server.luau` | .../DirectTradeNPC/ | NPC dialogue logic (reads config at runtime) |
| `RewardUIHandler.luau` | ReplicatedStorage/Modules | Shared pick-1-of-3 reward UI handler |
| `TradeMenuHandler.luau` | ReplicatedStorage/Modules | Shared currency trade menu handler |


## 2. How It Works


1. Player equips a pigeon and talks to the DirectTradeNPC
2. NPC validates pigeon is worth ≥ `MinBeakValue` beaks
3. Client fires `DirectTradeReward` remote with pigeon ID
4. Server computes pigeon value via `GetBeaksPerSecond * 20 * mutationMultiplier`
5. Server matches value to the closest reward tier by `Cost`
6. Server removes the pigeon and sends 3 reward options to the client
7. Client displays `Reward1 / Reward2 / Reward3` in a UI template
8. Player picks 1 of 3 — server gives that reward


Mutations are **not gated** — any pigeon above the value threshold qualifies.
Mutations only affect the pigeon's *value* (via the multiplier), which determines
which reward *tier* you get.


## 3. Configuration (DirectTradeConfig.luau)


Open `ReplicatedStorage/DirectTradeConfig.luau`.
This is the only file you edit per event.


```lua
-- Display name for this event (used in NPC dialogue)
DirectTradeConfig.EventName = "Wealth"

-- Master toggle. Must be true to activate this event.
-- Set to false to disable without removing config.
DirectTradeConfig.Enabled = false

-- Min pigeon beak-value to accept (0 = accept any)
DirectTradeConfig.MinBeakValue = 3000

-- Name of the rewards viewer frame in PlayerGui.MainUI.Frames
-- NPC opens this when player selects "Show me your items."
DirectTradeConfig.RewardsFrameName = "DirectTradeRewards"

-- Items with special gold highlighting in reward UI
DirectTradeConfig.HighlightItems = {
    ["Wealth Egg"] = Color3.new(1, 0.921569, 0.0431373),
}

-- ===== REWARD TIERS =====
-- Each entry: { Cost, Reward1, Reward2, Reward3 }
-- Reward format: { Item, Type, Amount, Icon }
-- Type: "Beaks", "Tool", "Egg"
-- Real events should have 20+ tiers.
DirectTradeConfig.RewardTiers = {
    ["Choice1"] = {
        Cost = 3000,
        Reward1 = { Item = "Beach Egg", Type = "Egg",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward2 = { Item = "Shock Spray", Type = "Tool",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward3 = { Item = "Beaks", Type = "Beaks",
                    Amount = 15000, Icon = "rbxassetid://..." },
    },
    -- ... add 20+ tiers
    -- See ServerStorage/Old/Other/WealthInfo.luau for a full example
}
```


## 4. Dependencies & Studio Setup


### 4.1 Rewards Viewer Frame


A Frame named exactly `RewardsFrameName` inside `PlayerGui.MainUI.Frames`. The NPC opens this when the player asks "Show me your items." Build the reward display however you like — the NPC script just toggles it `Visible`.


### 4.2 Reward Template


A `Reward` ScreenGui parented to `.../DirectTradeNPC/dialogScript` (parent folders do not matter). This is cloned to display pick-1-of-3 options. Selected from GreedySmith (`ServerStorage/Old/GreedySmithOld/EventMan/`). Expected explorer tree:


```
Reward (ScreenGui)
└── Holder (Frame)
    ├── First (Frame)
    │   ├── Title (TextLabel) — item name
    │   ├── Main (Frame)
    │   │   ├── Title (TextLabel) — amount (e.g. "2x")
    │   │   └── Icon (ImageLabel) — item icon
    │   └── Claim (TextButton) — pick this reward
    ├── Second (Frame) — same structure as First
    └── Third (Frame) — same structure as First
```


### 4.3 BeakEffect


(Optional) A `BeakEffect` LocalScript parented to `.../DirectTradeNPC/dialogScript`. Clones `VFX.Beaks` particles for beak-type rewards.


### 4.4 DirectTradeNPC Model


Can be at `Workspace/DirectTradeNPC` or nested inside a folder (e.g. `Workspace/WealthEvent/DirectTradeNPC`). Expected explorer tree:


```
.../DirectTradeNPC (Model)
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt) — triggers dialogue
└── dialogScript.server.luau (Script) — NPC dialogue logic (reads config at runtime, no edits needed)
    ├── Reward (ScreenGui) — pick-1-of-3 template (see above)
    └── BeakEffect (ParticleEmitter) — optional, for beak reward VFX
```


### 4.5 Remotes (auto-created)


- `DirectTradeReward` — handles both InitiateTrade (pigeon → 3 options) and TradePigeon (pick reward by index). Created automatically by `DirectTradeService` at startup in `ReplicatedStorage.Remotes`.


### 4.6 Server Files (don't touch)


- `ServerStorage/Services/DirectTradeService.luau` — Knit service handling ownership validation, value calculation, tier matching, pigeon removal, and reward distribution.


### 4.7 Shared UI Modules


These shared modules in `ReplicatedStorage/Modules/` handle common UI logic across all event types. They are already wired up — no edits needed.


```
ReplicatedStorage/Modules/
├── RewardUIHandler.luau (ModuleScript) — shared pick-1-of-3 reward UI handler
└── TradeMenuHandler.luau (ModuleScript) — shared currency trade menu handler
```


- **RewardUIHandler** — manages the Reward ScreenGui: populates item names, amounts, icons across First/Second/Third frames, handles Claim button connections, and fires the appropriate remote with the player's choice.
- **TradeMenuHandler** — manages the Trade Menu Frame: syncs PlayerFossil/FossilAdded IntValues, formats the Amount label with commas, and connects the Trade button to the spend remote.


## 5. Files Involved — Quick Reference


```lua
-- Config (edit this)
ReplicatedStorage/DirectTradeConfig.luau

-- Server logic (don't touch)
ServerStorage/Services/DirectTradeService.luau

-- NPC dialog (don't touch, parent folders do not matter)
.../DirectTradeNPC/dialogScript.server.luau

-- UI (build in Studio per event)
PlayerGui.MainUI.Frames[RewardsFrameName]
```
