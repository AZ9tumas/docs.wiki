# Time-Gated Trade Event — Setup Guide


A "Time-Gated Trade Event" is a two-step trade pattern:
**trade pigeon → earn currency → spend currency in trade menu → pick 1 of 3 rewards**.
Trades are rate-limited by a sliding window debounce.
Modeled after the DUOEvent (currently active in `ServerScriptService/DUOEvent/`).


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `TimeGatedTradeConfig.luau` | ReplicatedStorage | All configuration — edit this per event |
| `TimeGatedTradeService.luau` | ServerStorage/Services | Knit service — all server logic |
| `dialogScript.server.luau` | .../TimeGatedTradeNPC/ | NPC dialogue (client) |
| `TradeMenuHandler.luau` | ReplicatedStorage/Modules | Shared currency trade menu handler |
| `RewardUIHandler.luau` | ReplicatedStorage/Modules | Shared pick-1-of-3 reward UI handler |


## 2. How It Works


1. Player equips a pigeon and talks to the TimeGatedTradeNPC
2. NPC validates pigeon is worth ≥ `MinBeakValue` beaks
3. Client fires `TimeGatedTradePigeon` remote with pigeon ID
4. Server computes pigeon value, removes the pigeon, adds currency (`value × ConversionRate`)
5. Player opens the **Trade Menu** (via NPC dialogue) to select how much currency to spend
6. Client fires `TimeGatedTradeSpend` remote with the amount
7. Server checks **debounce** (sliding window) — if the player's Nth-oldest trade was too recent, trade is rejected
8. Server finds closest reward tier, sends 3 reward options to client
9. Player picks 1 of 3, server gives the reward


## 3. Debounce System


The rate limiter uses a **sliding window** of recent trade timestamps:


```lua
-- If player has completed DebounceWindowSize trades,
-- and the oldest of those happened < DebounceMinInterval seconds ago,
-- the trade is rejected.
--
-- Example: WindowSize=5, MinInterval=900
-- → at most 5 trades in any 15-minute window.
--
-- Timestamps are in-memory only — rejoin resets the window.
```


## 4. Configuration (TimeGatedTradeConfig.luau)


Open `ReplicatedStorage/TimeGatedTradeConfig.luau`.
This is the only file you edit per event.


```lua
-- ===== IDENTITY =====
TimeGatedTradeConfig.EventName = "DUO"
TimeGatedTradeConfig.CurrencyName = "Hearts"

-- Master toggle. Must be true to activate this event.
-- Set to false to disable without removing config.
TimeGatedTradeConfig.Enabled = false

-- ===== PIGEON REQUIREMENTS =====
TimeGatedTradeConfig.MinBeakValue = 3000
TimeGatedTradeConfig.ConversionRate = 0.07  -- 7% of beak value → currency

-- ===== DATA STORAGE =====
-- Where currency is stored in player profile
TimeGatedTradeConfig.ProfileKey = "PrehistoricEvent"
TimeGatedTradeConfig.CurrencyField = "Hearts"

-- ===== TRADE MENU =====
TimeGatedTradeConfig.TradeMenuFrameName = "DUOTradeMenu"
TimeGatedTradeConfig.TradeValuesFrameName = "DUOOffers"
TimeGatedTradeConfig.MinTradeAmount = 5

-- ===== DEBOUNCE =====
TimeGatedTradeConfig.DebounceWindowSize = 5   -- trades to track
TimeGatedTradeConfig.DebounceMinInterval = 900 -- seconds (15 min)

-- ===== REWARD UI =====
TimeGatedTradeConfig.HighlightItem = "DUO Egg"
TimeGatedTradeConfig.HighlightColor = Color3.new(1, 0.92, 0.04)

-- ===== REWARD TIERS =====
-- Same format as DirectTrade (see DirectTradeScalingEvent): { Cost, Reward1, Reward2, Reward3 }
-- Type: "Beaks", "Tool", "Egg", or CurrencyName (e.g. "Hearts")
-- Real events should have 20+ tiers.
TimeGatedTradeConfig.RewardTiers = {
    ["Choice1"] = {
        Cost = 5,
        Reward1 = { Item = "Epic Egg", Type = "Egg",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward2 = { Item = "Beach Egg", Type = "Egg",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward3 = { Item = "Beaks", Type = "Beaks",
                    Amount = 15000, Icon = "rbxassetid://..." },
    },
    -- ... add 20+ tiers
    -- See ReplicatedStorage/Info/PrehistoricInfo.luau for the full table
}
```


## 5. Dependencies & Studio Setup


### 5.1 Trade Menu Frame


A Frame named exactly `TradeMenuFrameName` (e.g. `"DUOTradeMenu"`) inside `PlayerGui.MainUI.Frames`. Selected from DUOTradeMenu (`StarterGui/MainUI/Frames/DUOTradeMenu`).


```
<TradeMenuFrame> (Frame)
├── Top (Frame)
│   └── DisplayPoints (Frame)
│       └── Title (TextLabel) — shows current currency balance
├── PlayerFossil (IntValue) — syncs available currency from server
├── FossilAdded (IntValue) — tracks how much the player wants to spend
├── Amount (TextLabel) — displays FossilAdded formatted with commas
├── Trade (TextButton) — submits spend request
├── More10 (TextButton) — increases FossilAdded by 10
├── More100 (TextButton) — increases FossilAdded by 100
├── More1000 (TextButton) — increases FossilAdded by 1000
├── MAX (TextButton) — sets FossilAdded to maximum
├── Less10 (TextButton) — decreases FossilAdded by 10
├── Less100 (TextButton) — decreases FossilAdded by 100
├── Less1000 (TextButton) — decreases FossilAdded by 1000
└── MIN (TextButton) — resets FossilAdded to 0
```


> **📝 Note:** `PlayerFossil` and `FossilAdded` are the **default IntValue names**. These can be overridden via `balanceIntValue` and `addedIntValue` options in TradeMenuHandler. The `TradeMenuHandler` module now connects increment/decrement buttons (More10, Less10, MAX, MIN, etc.) directly — individual LocalScripts inside buttons are optional.


### 5.2 Trade Values Frame


A Frame named exactly `TradeValuesFrameName` (e.g. `"DUOOffers"`) inside `PlayerGui.MainUI.Frames`. Shows all reward tiers and their costs. Build it however you like — the NPC just toggles it visible.


### 5.3 Reward Template


A `Reward` ScreenGui parented to `.../TimeGatedTradeNPC/dialogScript` (parent folders do not matter). This is cloned to display pick-1-of-3 options. Selected from GreedySmith (`ServerStorage/Old/GreedySmithOld/EventMan/`).


```
Reward (ScreenGui)
└── Holder (Frame)
    ├── First (Frame)
    │   ├── Title (TextLabel) — item name
    │   ├── Main (Frame)
    │   │   ├── Title (TextLabel) — amount (e.g. "50x")
    │   │   └── Icon (ImageLabel) — item icon
    │   └── Claim (TextButton) — pick this reward
    ├── Second (Frame) — same structure as First
    └── Third (Frame) — same structure as First
```


### 5.4 BeakEffect


(Optional) A `BeakEffect` LocalScript parented to `.../TimeGatedTradeNPC/dialogScript`. Clones `VFX.Beaks` particles for beak-type rewards.


### 5.5 TimeGatedTradeNPC Model


Can be at `Workspace/TimeGatedTradeNPC` or nested inside a folder (e.g. `Workspace/DUOEvent/TimeGatedTradeNPC`).


```
.../TimeGatedTradeNPC (Model)
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt) — triggers dialogue
└── dialogScript.server.luau (Script) — NPC dialogue logic (reads config at runtime, no edits needed)
    ├── Reward (ScreenGui) — pick-1-of-3 template (see above)
    └── BeakEffect (ParticleEmitter) — optional, for beak reward VFX
```


### 5.6 Remotes (auto-created)


All created at startup by `TimeGatedTradeService` in `ReplicatedStorage.Remotes`:


- `TimeGatedTradePigeon` — pigeon → currency trade (client fires with pigeon ID)
- `TimeGatedTradeUpdate` — data sync (server → client with updated currency/progress; client can also fire to request current state)
- `TimeGatedTradeSpend` — currency → rewards (client fires with amount to spend)
- `TimeGatedTradeShowOptions` — server → client, sends 3 reward options after successful spend
- `TimeGatedTradeClaimReward` — client → server, fires with reward index (1/2/3) to claim chosen reward


### 5.7 DataStore


```lua
profile.Data[ProfileKey] = {
    [CurrencyField] = 0,   -- e.g. profile.Data.PrehistoricEvent.Hearts
}
```


The service initializes the table/field at runtime if missing via ProfileService's `Reconcile()`.


### 5.8 Shared UI Modules


These shared modules in `ReplicatedStorage/Modules/` handle common UI logic across all event types. They are already wired up — no edits needed.


```
ReplicatedStorage/Modules/
├── RewardUIHandler.luau (ModuleScript) — shared pick-1-of-3 reward UI handler
└── TradeMenuHandler.luau (ModuleScript) — shared currency trade menu handler
```


- **RewardUIHandler** — manages the Reward ScreenGui: populates item names, amounts, icons across First/Second/Third frames, handles Claim button connections, and fires the appropriate remote with the player's choice.
- **TradeMenuHandler** — manages the Trade Menu Frame: syncs PlayerFossil/FossilAdded IntValues, formats the Amount label with commas, and connects the Trade button to the spend remote.


## 6. Files Involved — Quick Reference


```lua
-- Config (edit this)
ReplicatedStorage/TimeGatedTradeConfig.luau

-- Server logic (don't touch)
ServerStorage/Services/TimeGatedTradeService.luau

-- NPC dialog (don't touch, parent folders do not matter)
.../TimeGatedTradeNPC/dialogScript.server.luau

-- UI (build in Studio per event)
PlayerGui.MainUI.Frames[TradeMenuFrameName]
PlayerGui.MainUI.Frames[TradeValuesFrameName]
```
