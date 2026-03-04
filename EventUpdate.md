# Event Update System


The simplified event update system. Players trade pigeons to an NPC — the better the pigeon, the better the reward options. The NPC gives 3 reward choices, the player picks 1. The pigeon is consumed. No mutation required. No season pass. No shop currency.


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `EventUpdateConfig.luau` | ReplicatedStorage | Config: rewards, min value, highlight items |
| `EventUpdateService.luau` | ServerStorage/Services | Knit service: trade validation + reward distribution |
| `dialogScript.server.luau` | Workspace/EventUpdateNPC | NPC dialog: trade flow + RewardUIHandler |
| `RewardUIHandler.luau` | ReplicatedStorage/Modules | Shared pick-1-of-3 reward UI |


## 2. How It Works


- Player trades a character (pigeon) to the NPC
- Better character = better reward options
- NPC gives 3 reward choices
- Player picks 1 of the 3 rewards
- The character is consumed on trade
- No mutation required
- No season pass
- No shop currency


## 3. Config Fields (EventUpdateConfig.luau)


Open `ReplicatedStorage/EventUpdateConfig.luau`. This is the only file you edit per event.


```lua
-- Display name for this event (used in NPC dialogue)
EventUpdateConfig.EventName = "MyEvent"

-- Master toggle. Must be true to activate.
EventUpdateConfig.Enabled = false

-- Min pigeon beak-value to accept (0 = accept any)
EventUpdateConfig.MinBeakValue = 3000

-- Name of the rewards viewer frame in PlayerGui.MainUI.Frames
EventUpdateConfig.RewardsFrameName = "EventUpdateRewards"

-- Items with special gold highlighting in reward UI
EventUpdateConfig.HighlightItems = {
    ["Rare Egg"] = Color3.new(1, 0.921569, 0.0431373),
}

-- ===== REWARD TIERS =====
-- Each entry: { Cost, Reward1, Reward2, Reward3 }
-- Reward format: { Item, Type, Amount, Icon }
-- Type: "Beaks", "Tool", "Egg"
EventUpdateConfig.RewardTiers = {
    ["Choice1"] = {
        Cost = 3000,
        Reward1 = { Item = "Event Egg", Type = "Egg",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward2 = { Item = "Shock Spray", Type = "Tool",
                    Amount = 1, Icon = "rbxassetid://..." },
        Reward3 = { Item = "Beaks", Type = "Beaks",
                    Amount = 15000, Icon = "rbxassetid://..." },
    },
    -- ... add more tiers as needed
}
```


## 4. Reward Tiers


Each tier in `RewardTiers` follows the `Cost / Reward1 / Reward2 / Reward3` format:


- **Cost** — minimum pigeon beak-value required to qualify for this tier. The server matches the pigeon's computed value to the closest tier by `Cost`.
- **Reward1 / Reward2 / Reward3** — the three reward options shown to the player. Each reward is a table with `Item` (name), `Type` ("Beaks", "Tool", or "Egg"), `Amount` (quantity), and `Icon` (rbxassetid).


> **📝 Note:** Higher `Cost` tiers should offer better rewards. The server picks the highest tier the pigeon qualifies for.


## 5. Dependencies & Studio Setup


### 5.1 EventUpdateNPC Model


Place at `Workspace/EventUpdateNPC` or nested inside a folder. Expected explorer tree:


```
.../EventUpdateNPC (Model)
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt) — triggers dialogue
└── dialogScript.server.luau (Script) — NPC dialog logic
    └── Reward (ScreenGui) — pick-1-of-3 template (see below)
```


### 5.2 Reward ScreenGui Template


A `Reward` ScreenGui parented to `dialogScript`. Cloned at runtime to display the 3 reward options. Expected explorer tree:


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


### 5.3 RewardsFrame (Optional)


A Frame named exactly `RewardsFrameName` inside `PlayerGui.MainUI.Frames`. The NPC opens this when the player asks to view available rewards. Build the display however you like — the NPC script just toggles it `Visible`.


## 6. Remote


- `EventUpdateReward` — handles both InitiateTrade (pigeon → 3 options) and reward selection (pick by index). Created automatically by `EventUpdateService` at startup in `ReplicatedStorage.Remotes`.


> **📝 Note:** No manual remote setup needed. The service auto-creates `EventUpdateReward` on init.


## 7. DataStore


None. Event updates have no persistent data — no save keys, no DataStore reads/writes. The pigeon is consumed and the reward is given in a single server call.


## 8. How to Set Up a New Event Update


1. Open `ReplicatedStorage/EventUpdateConfig.luau` and set `EventName`, `MinBeakValue`, `RewardsFrameName`, `HighlightItems`, and `RewardTiers` for your event.
2. Build your NPC model in Studio following the **EventUpdateNPC** tree structure (Head with BillboardGui, ProximityPrompt, dialogScript with Reward ScreenGui child).
3. Place the NPC model in `Workspace` (e.g. `Workspace/EventUpdateNPC`).
4. Ensure the `Reward` ScreenGui template is parented to `dialogScript` with the correct Holder → First/Second/Third structure.
5. (Optional) Create a RewardsFrame in `PlayerGui.MainUI.Frames` matching `RewardsFrameName` to let players preview rewards.
6. Set `EventUpdateConfig.Enabled = true` to activate.
7. Playtest — verify the NPC accepts pigeons, shows 3 rewards, and distributes the chosen reward.


> **⚠️ Important:** **Remember:** Set `Enabled = false` when the event ends. No cleanup needed — there is no persistent data to reset.
