# Seasonal Update System


Seasonal updates are XP-based tier progression events (e.g. Winter). Players trade mutated pigeons to an NPC to earn XP. As XP accumulates, tiers unlock and players claim rewards from a **Season Pass** UI with two tracks: **Free** (everyone) and **Premium** (unlocked with Gems or Robux).


## 1. Files Overview


| File | Location | Purpose |
| --- | --- | --- |
| `SeasonalUpdateConfig.luau` | ReplicatedStorage | All config: mutation, XP tiers, free & premium rewards, Season Pass settings |
| `SeasonalUpdateService.luau` | ServerStorage/Services | Knit service: pigeon validation, XP, tier-up, claiming, premium purchase |
| `dialogScript.server.luau` | .../SeasonalUpdateNPC | NPC dialogue: trade pigeon, open Season Pass, show accepted mutations |
| `GameUpdateEvent.client.luau` | StarterGui | Client: NPC BillboardGui progress bar + next-reward preview |
| `WinterPass.client.luau` | StarterGui | Client: Season Pass UI (free/premium tracks, claim buttons, purchase) |
| `SeasonPassUIHandler.luau` | ReplicatedStorage/Modules | Shared module: populates Season Pass ScrollingFrames, handles claims |


## 2. How It Works


1. Player equips a pigeon with the required mutation (e.g. `"Snow"`).
2. Player approaches the **SeasonalUpdateNPC** and selects *"I want to trade this."*
3. Server validates: pigeon ownership → mutation check → min beak value → computes XP.
4. Pigeon is consumed. XP is added to the player's cumulative total.
5. When cumulative XP passes a tier's `XPNeeded` threshold, that tier unlocks.
6. Player opens the **Season Pass UI** (*"Show me the Winter pass."*) to claim unlocked rewards.
7. Free track rewards are available to all players. Premium track rewards require unlocking the Season Pass.


> **📝 Note:** **XP is cumulative** — it never resets between tiers. Each tier has an absolute `XPNeeded` threshold. For example, Tier 3 requires 200 total XP, not 200 XP beyond Tier 2.


## 3. Config Fields (SeasonalUpdateConfig.luau)


This is the **only file** you edit per season. No code changes needed.


### 3.1 Core Settings


```lua
-- Master toggle. Must be true to activate.
SeasonalUpdateConfig.Enabled = true

-- Display name (used in UI, notifications, NPC dialogue)
SeasonalUpdateConfig.UpdateName = "Winter"

-- Required mutation on traded pigeons (e.g. "Snow", "Zen")
SeasonalUpdateConfig.MutationName = "Snow"

-- Min pigeon beak-value to accept (0 = accept any)
SeasonalUpdateConfig.MinBeakValue = 0

-- Workspace folder containing SeasonalUpdateNPC and Timer Part
-- NPC at: workspace[MainFolderName].SeasonalUpdateNPC
-- Timer at: workspace[MainFolderName].Timer
SeasonalUpdateConfig.MainFolderName = "WinterEvent"

-- Season Pass UI frame name in PlayerGui.MainUI.Frames
SeasonalUpdateConfig.ShopFrameName = "WinterEvent"

-- DataStore key for player progress
SeasonalUpdateConfig.DataStoreKey = "WinterEventV2"
```


### 3.2 Mutation Detection


```lua
-- "emitter" = checks for MutationEmitter_<MutationName> on Torso/Wings
-- "icecover" = checks for ExampleHandle.IceCover child
SeasonalUpdateConfig.MutationCheckMode = "emitter"
```


### 3.3 XP Scaling


```lua
-- XP per trade = floor(BeaksPerSecond * MutationMultiplier * XPScalingFactor)
SeasonalUpdateConfig.XPScalingFactor = 3.85

-- Fallback formula when TierRewards entries lack explicit XPNeeded:
-- XP required for tier N = BaseXP * (XPMultiplier ^ (N-1))
SeasonalUpdateConfig.BaseXP = 100
SeasonalUpdateConfig.XPMultiplier = 1.3
```


### 3.4 Free Track — TierRewards


```lua
-- [tierNumber] = { XPNeeded = number, Reward = { Item, Type, Amount, Icon } }
-- Type: "Beaks", "Tool", "Egg"
-- Icon: optional — falls back to IconInfo[Item] if omitted
SeasonalUpdateConfig.TierRewards = {
    [1]  = { XPNeeded = 50,    Reward = {Item = "Beaks",      Type = "Beaks", Amount = 500} },
    [2]  = { XPNeeded = 100,   Reward = {Item = "Luck Spray", Type = "Tool",  Amount = 1} },
    [3]  = { XPNeeded = 200,   Reward = {Item = "Beach Egg",  Type = "Egg",   Amount = 1} },
    -- ... up to 40 tiers
}
SeasonalUpdateConfig.MaxTier = 40
```


### 3.5 Premium Track — PremiumTierRewards


```lua
-- Same tier numbers as TierRewards. Not every tier needs a premium reward.
-- Players with Premium unlocked get BOTH free + premium rewards.
SeasonalUpdateConfig.PremiumTierRewards = {
    [1]  = { Reward = {Item = "Beaks",        Type = "Beaks", Amount = 1500} },
    [5]  = { Reward = {Item = "Kingdom Egg",  Type = "Egg",   Amount = 2} },
    [10] = { Reward = {Item = "Volcano Egg",  Type = "Egg",   Amount = 2} },
    -- ... premium rewards on select tiers
}
```


### 3.6 Season Pass Purchase


```lua
-- Whether the Season Pass system is active
SeasonalUpdateConfig.SeasonPassEnabled = true

-- Robux developer product ID (0 = not yet configured)
SeasonalUpdateConfig.PremiumProductId = 0

-- Alternative in-game gem cost
SeasonalUpdateConfig.PremiumGemCost = 500
```


> **⚠️ Important:** **⚠️ PremiumProductId** must be set to a valid Roblox developer product ID before enabling Robux purchases in production. Set to `0` during development.


## 4. Season Pass UI


The Season Pass UI is a battle-pass-style interface in `PlayerGui.MainUI.Frames`. It shows all tiers with their free and premium rewards, claim buttons, and purchase options.


### 4.1 Season Pass Frame Structure


The frame is named exactly `ShopFrameName` (e.g. `"WinterEvent"`) inside `PlayerGui.MainUI.Frames`:


```
WinterEvent (Frame)
├── Top (Frame)
│   └── PremiumPurchase (Frame)
│       ├── Gems (TextButton) — buy with gems
│       └── Robux (TextButton) — buy with Robux
└── Contents (Frame)
    ├── FreeTrack (Frame)
    │   └── ScrollingFrame (ScrollingFrame)
    │       └── Storage (Frame)
    │           └── Template (Frame) — cloned per tier
    │               └── Frame (Frame)
    │                   ├── ObjectImage (ImageLabel) — reward icon
    │                   ├── ObjectName (TextLabel) — "Frost Egg x1"
    │                   └── Frame (Frame)
    │                       └── Claim (TextButton) — claim button
    │                           └── Frame (Frame)
    │                               └── TextLabel (TextLabel) — button text
    └── PremiumTrack (Frame)
        └── ScrollingFrame (ScrollingFrame)
            └── Storage (Frame)
                └── Template (Frame) — same structure as free track
```


### 4.2 Claim Button States


| State | Text | Meaning |
| --- | --- | --- |
| Locked | "Locked" | Player has not reached this tier yet |
| Claimable | "Claim" | Tier unlocked, reward not yet claimed |
| Claimed | "Claimed" | Reward already collected |


> **📝 Note:** **Premium track claim buttons** show "Locked" for all tiers until the player purchases the Season Pass, even if the tier XP threshold has been reached.


### 4.3 Premium Unlock Flow


1. Player clicks the **Gems** or **Robux** button in the Season Pass UI.
2. Server deducts gems (or processes Robux purchase via `MarketplaceService`).
3. Server sets `profile.Data[DataStoreKey].Premium = true`.
4. All previously reached premium tier rewards become claimable retroactively.
5. Future tier-ups automatically unlock both tracks simultaneously.


## 5. NPC Billboard Progress


The NPC has a **BillboardGui** (direct child of the NPC model, *not* under Head) that shows the player's current XP progress toward the next tier.


### 5.1 NPC BillboardGui Structure


```
SeasonalUpdateNPC (Model)
├── BillboardGui (BillboardGui)
│   ├── RewardImage (Frame)
│   │   ├── IconImg (ImageLabel) — next reward icon
│   │   ├── NameLabel (TextLabel) — "Frost Egg (1x)"
│   │   ├── RayOne (ImageLabel) — rotating decoration
│   │   │   └── RayOneScript (LocalScript)
│   │   └── RayTwo (ImageLabel) — rotating decoration
│   │       └── RayTwoScript (LocalScript)
│   └── ProgressBar (Frame)
│       ├── Progress (Frame) — fill bar (X-size tweened 0→1)
│       └── AmountLeft (TextLabel) — "1,200 / 4,500"
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt)
└── dialogScript.server.luau (Script)
```


The client script `GameUpdateEvent.client.luau` finds the NPC at `workspace[MainFolderName].SeasonalUpdateNPC`, listens for `SeasonalUpdateProgress` remote events, and tweens the progress bar + updates the next-reward preview.


## 6. Timer Part


A `Timer` Part with a BillboardGui sits alongside the NPC in the workspace folder. The service initializes its TextLabel with the `UpdateName` at startup.


```
workspace[MainFolderName] (Folder)
├── SeasonalUpdateNPC (Model) — the NPC (see §5.1)
└── Timer (Part)
    └── BillboardGui (BillboardGui)
        └── TextLabel (TextLabel) — set to UpdateName on init
```


## 7. Dependencies & Studio Setup


### 7.1 SeasonalUpdateNPC Model


Place at `workspace[MainFolderName].SeasonalUpdateNPC`. Expected explorer tree:


```
.../SeasonalUpdateNPC (Model)
├── BillboardGui (BillboardGui) — progress display (see §5.1)
├── Head (MeshPart/Part)
│   └── gui (BillboardGui) — NPC name display
├── ProximityPrompt (ProximityPrompt) — triggers dialogue
└── dialogScript.server.luau (Script) — NPC dialog logic
```


> **📝 Note:** The NPC can be nested inside any folder — the `MainFolderName` config field tells the system where to find it.


### 7.2 Season Pass Frame


A Frame named exactly `ShopFrameName` inside `PlayerGui.MainUI.Frames` with the structure shown in §4.1. Must exist in Studio before the event is enabled.


### 7.3 Timer Part


A Part named `"Timer"` in the same workspace folder as the NPC, with a `BillboardGui > TextLabel` child.


## 8. Remotes


All remotes are auto-created by `SeasonalUpdateService` in `ReplicatedStorage.Remotes`:


| Remote | Direction | Purpose |
| --- | --- | --- |
| `SeasonalUpdateReward` | Client → Server | Pigeon trade: sends pigeon ID, server validates & adds XP |
| `SeasonalUpdateProgress` | Server → Client | Progress update: sends (XP, Tier, Claimed, Premium) |
| `SeasonalUpdateClaim` | Client → Server | Claim reward: sends (tierNumber, "Free"/"Premium") |
| `SeasonalUpdatePremium` | Client → Server | Purchase Season Pass: sends "Gems" or "Robux" |


> **📝 Note:** No manual remote setup needed. The service auto-creates all four remotes on init.


## 9. DataStore


Player progress is stored at `profile.Data[DataStoreKey]` (e.g. `profile.Data.WinterEventV2`):


```lua
{
    XP = 0,          -- cumulative XP earned
    Tier = 1,        -- current tier level
    Claimed = {},    -- { [tierNumber] = true } for claimed free rewards
    Premium = false  -- whether Season Pass is purchased
}
```


## 10. NPC Dialogue Options


The SeasonalUpdateNPC offers four dialogue responses:


| # | Response | Action |
| --- | --- | --- |
| 1 | "I want to trade this." | Validates equipped pigeon → fires `SeasonalUpdateReward` → XP added |
| 2 | "Show me the [UpdateName] pass." | Opens the Season Pass UI frame ( `ShopFrameName` ) |
| 3 | "What do you accept?" | Shows accepted mutation info in dialogue |
| 4 | "Nevermind." | Closes dialogue |


## 11. How to Set Up a New Seasonal Update


1. Open `ReplicatedStorage/SeasonalUpdateConfig.luau`.
2. Set `UpdateName`, `MutationName`, `MinBeakValue`, `MainFolderName`, `ShopFrameName`, and `DataStoreKey`.
3. Fill `TierRewards` with your free track tiers (up to 40). Each entry needs `XPNeeded` and `Reward = { Item, Type, Amount }`. Set `MaxTier` to match.
4. Fill `PremiumTierRewards` with premium-only rewards on select tiers. Use the same tier numbers as `TierRewards`.
5. Set `PremiumGemCost` and (if applicable) `PremiumProductId` for Robux.
6. Create a workspace folder named `MainFolderName` containing:
  - **SeasonalUpdateNPC** — Model with BillboardGui, Head/gui, ProximityPrompt, dialogScript (see §7.1)
  - **Timer** — Part with BillboardGui > TextLabel (see §6)
7. Create the Season Pass UI frame in `PlayerGui.MainUI.Frames` with the exact structure from §4.1, named `ShopFrameName`.
8. Set `SeasonalUpdateConfig.Enabled = true`.
9. Playtest — verify NPC accepts mutated pigeons, XP accumulates, billboard updates, Season Pass shows tiers, claim buttons work, and premium purchase unlocks the premium track.


> **⚠️ Important:** **When the season ends:** Set `Enabled = false`. Player data persists in DataStore under `DataStoreKey`. To start a new season, change `DataStoreKey` to a fresh key so progress resets.
