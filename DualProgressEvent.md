# Dual Progress Event — Setup Guide


A "Dual Progress Event" has **two parallel progression tracks**:


- **Track 1 (Currency):** Pigeon → NPC trade → earn currency → spend in trade menu → pick 1 of 3 rewards
- **Track 2 (Machine):** Pigeon → DNA Machine → accumulate progress % → at 100% auto-receive a final reward egg


Modeled after the Prehistoric Event (`ServerStorage/Old6/PrehistoricEvent/`) which had Fossils + DNA Machine.


| Track | Pattern | Description |
| --- | --- | --- |
| **Track 1** | Currency Trade | Pigeon → currency → spend in trade menu → pick 1 of 3 rewards |
| **Track 2** | DNA Machine | Pigeon → machine progress % → at 100% auto-receive final reward egg |


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `DualProgressEventConfig.luau` | ReplicatedStorage | All configuration — edit this per event |
| `DualProgressEventService.luau` | ServerStorage/Services | Knit service — all server logic |
| `dialogScript.server.luau` | .../DualProgressEventNPC/ | NPC dialogue (client) |
| `DualProgressEvent.client.luau` | StarterGui | Machine progress + trade menu sync |
| `RewardUIHandler.luau` | ReplicatedStorage/Modules | Shared pick-1-of-3 reward UI handler |
| `TradeMenuHandler.luau` | ReplicatedStorage/Modules | Shared currency trade menu handler |


## 2. How It Works


### Track 1: Currency → Trade Menu


1. Player equips a pigeon and talks to the DualProgressEventNPC
2. NPC validates pigeon is worth ≥ `MinBeakValue` beaks
3. Client fires `DualProgressTradeCurrency` remote
4. Server computes pigeon value, removes pigeon, adds currency (`value × CurrencyConversionRate`)
5. Player opens the Trade Menu to select how much currency to spend (minimum `MinSpendAmount`)
6. Server finds closest reward tier, sends 3 reward options
7. Player picks 1 of 3 — server gives that reward


### Track 2: Machine → Final Egg


1. Player equips a pigeon and walks to the DNA Machine in the workspace
2. Player triggers ProximityPrompt on the machine
3. Client fires `DualProgressUseMachine` remote
4. Server computes pigeon value, removes pigeon, adds progress % (`value × MachineProgressRate`)
5. Machine billboard label updates (e.g. "47%")
6. Visual progress stages appear in the workspace at configured thresholds (25%, 50%, 75%, 100%)
7. At 100% → server auto-gives the configurable final reward egg, resets progress to 0


## 3. Configuration (DualProgressEventConfig.luau)


Open `ReplicatedStorage/DualProgressEventConfig.luau`.
This is the only file you edit per event.


### General Settings


```lua
-- Display name (used in notifications, DataStore key)
DualProgressEventConfig.EventName = "Prehistoric"

-- Master toggle. Must be true to activate this event.
-- Set to false to disable without removing config.
DualProgressEventConfig.Enabled = false

-- DataStore key: profile.Data[ProfileKey]
-- Sub-fields: .Currency (number), .MachineProgress (number 0–100)
DualProgressEventConfig.ProfileKey = "PrehistoricEvent"
```


### Currency Track Config


```lua
DualProgressEventConfig.CurrencyName = "Fossils"
DualProgressEventConfig.CurrencyConversionRate = 0.05  -- 5% of beak value
DualProgressEventConfig.MinBeakValue = 3000
DualProgressEventConfig.MinSpendAmount = 5
DualProgressEventConfig.TradeMenuFrameName = "PrehistoricTradeMenu"
```


### Reward Tiers (Currency Track)


```lua
-- Same format as other events
DualProgressEventConfig.RewardTiers = {
    ["Choice1"] = {
        Cost = 5,
        Reward1 = { Item = "Epic Egg", Type = "Egg",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward2 = { ... },
        Reward3 = { ... },
    },
    -- ... add more tiers
}

-- Items with special gold highlighting
DualProgressEventConfig.HighlightItems = {
    ["Dinosaur Egg"] = Color3.new(1, 0.92, 0.04),
}
```


### Machine Track Config


```lua
-- Progress rate: beakValue × MachineProgressRate = % increase
-- 10,000-beak pigeon × 0.0001 = 1.0% progress
DualProgressEventConfig.MachineProgressRate = 0.0001

-- Target percentage (always 100)
DualProgressEventConfig.MachineTargetPercent = 100

-- Reward egg given at 100% (then resets to 0)
DualProgressEventConfig.MachineRewardEgg = {
    Item = "Dinosaur Egg",
    Type = "Egg",
}

-- Billboard label text format
DualProgressEventConfig.MachineLabelFormat = "%d%%"

-- Visual progress stages in workspace
DualProgressEventConfig.MachineProgressStages = {
    { Name = "1",   Threshold = 25 },
    { Name = "2",   Threshold = 50 },
    { Name = "3",   Threshold = 75 },
    { Name = "100", Threshold = 100 },
}

-- Workspace folder name containing the machine
DualProgressEventConfig.EventFolderName = "PrehistoricEvent"
```


## 4. Dependencies & Studio Setup


### 4.1 Trade Menu Frame


A Frame named exactly `TradeMenuFrameName` (e.g. `"PrehistoricTradeMenu"`) inside `PlayerGui.MainUI.Frames`. Selected from DUOTradeMenu (`StarterGui/MainUI/Frames/DUOTradeMenu`).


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


### 4.2 Reward Template


A `Reward` ScreenGui parented to `.../DualProgressEventNPC/dialogScript` (parent folders do not matter). Cloned to display pick-1-of-3 options **for the NPC trade track only** (Track 1: currency → spend → pick reward). Selected from GreedySmith (`ServerStorage/Old/GreedySmithOld/EventMan/`).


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


> **⚠️ Important:** The DNA machine (Track 2) does **NOT** use this Reward template. Pigeons offered to the machine increase progress % directly — there is no pick-1-of-3 step. The final reward egg is auto-given at 100%.


- **BeakEffect:** (Optional) `BeakEffect` LocalScript as child of dialogScript. Clones `VFX.Beaks` particles for beak-type rewards.


### 4.3 DNA Machine (Workspace)


A folder at `Workspace/[EventFolderName]` (e.g. `Workspace/PrehistoricEvent`). The NPC model can be placed inside this same folder. Selected from Prehistoric (`ServerStorage/Old6/PrehistoricEvent/`).


```
Workspace/<EventFolderName>/ (Folder)
├── EggProgress (Folder)
│   ├── "1" (Part, Transparency=1) — visible at 25%
│   ├── "2" (Part, Transparency=1) — visible at 50%
│   ├── "3" (Part, Transparency=1) — visible at 75%
│   └── "100" (Part, Transparency=1) — visible at 100%
├── DNAmachine (Model)
│   └── Main (Model/Part)
│       ├── ProximityPrompt (ProximityPrompt) — triggers pigeon-to-machine trade
│       └── BillboardGui (BillboardGui)
│           └── DnaMachineLabel (TextLabel) — shows "0%"
└── DualProgressEventNPC (Model) — optional: NPC can be here or anywhere in Workspace
```


- Part names in `EggProgress` must match the `Name` field in `MachineProgressStages`
- All stage Parts should start with `Transparency = 1` (invisible). The client sets `Transparency = 0` when progress ≥ the threshold.


### 4.4 NPC Model


**DualProgressEventNPC model** — can be at `Workspace/DualProgressEventNPC` or inside a folder (e.g. `Workspace/PrehistoricEvent/DualProgressEventNPC`).


```
.../DualProgressEventNPC (Model)
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt) — triggers dialogue
└── dialogScript.server.luau (Script) — NPC dialogue logic (reads config at runtime, no edits needed)
    ├── Reward (ScreenGui) — pick-1-of-3 template (Track 1 only, NOT used by machine)
    └── BeakEffect (ParticleEmitter) — optional, for beak reward VFX
```


### 4.5 Client Script


`StarterGui/DualProgressEvent.client.luau` — handles DNA machine ProximityPrompt interaction (logs pigeon value to console before trading), progress data syncing (updates currency in trade menu + machine visual stages), and billboard label updates. **Do not edit** — it reads from config at runtime.


### 4.6 Python Notebook


`docs/dna_vs_pigeon_value.ipynb` — plots the relationship between pigeon beak value and resulting DNA machine progress %. Shows the formula `floor(beakValue * 0.0001 * 10) / 10` and a table of key reference values (how many pigeons of each value tier are needed to reach 100%).


### 4.7 Remotes (auto-created)


All created at startup by `DualProgressEventService` in `ReplicatedStorage.Remotes`:


- `DualProgressTradeCurrency` — pigeon → currency (NPC trade)
- `DualProgressUseMachine` — pigeon → machine progress (DNA machine)
- `DualProgressSpendCurrency` — currency → pick-1-of-3 rewards (trade menu)
- `DualProgressUpdate` — server → client data sync (fires after each trade with `{Currency, MachineProgress}`)


### 4.8 DataStore


```lua
profile.Data[ProfileKey] = {
    Currency = 0,           -- e.g. profile.Data.PrehistoricEvent.Currency
    MachineProgress = 0,    -- number 0–100
}
```


Initialized at runtime if missing via ProfileService's `Reconcile()`.


## 5. Full Explorer Structure


```
-- Workspace
Workspace/
├── DualProgressEventNPC/
│   ├── Head/
│   │   └── gui (BillboardGui)
│   ├── ProximityPrompt
│   └── dialogScript.server.luau
│       ├── Reward (ScreenGui template)
│       └── BeakEffect (optional ParticleEmitter)
├── PrehistoricEvent/ — [EventFolderName]
│   ├── EggProgress/
│   │   ├── "1" (Part)
│   │   ├── "2" (Part)
│   │   ├── "3" (Part)
│   │   └── "100" (Part)
│   └── DNAmachine/
│       └── Main
│           ├── ProximityPrompt
│           └── BillboardGui/
│               └── DnaMachineLabel (TextLabel)

-- PlayerGui
PlayerGui/MainUI/Frames/
└── PrehistoricTradeMenu/ — [TradeMenuFrameName]
    ├── Top/DisplayPoints/Title (TextLabel)
    ├── PlayerFossil (IntValue) — exact name required
    ├── FossilAdded (IntValue) — exact name required
    ├── Amount (TextLabel)
    ├── Trade (TextButton)
    ├── More10 (TextButton)
    ├── More100 (TextButton)
    ├── More1000 (TextButton)
    ├── MAX (TextButton)
    ├── Less10 (TextButton)
    ├── Less100 (TextButton)
    ├── Less1000 (TextButton)
    └── MIN (TextButton)
```


### Shared UI Modules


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
ReplicatedStorage/DualProgressEventConfig.luau

-- Server logic (don't touch)
ServerStorage/Services/DualProgressEventService.luau

-- NPC dialog (don't touch, parent folders do not matter)
.../DualProgressEventNPC/dialogScript.server.luau

-- Client handler (don't touch)
StarterGui/DualProgressEvent.client.luau

-- UI (build in Studio per event)
PlayerGui.MainUI.Frames[TradeMenuFrameName]

-- Workspace (build in Studio per event)
Workspace/[EventFolderName]/EggProgress/ + DNAmachine/
```
