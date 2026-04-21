# How to add new brainrots and lucky blocks to the game

This guide shows the exact flow to add a new brainrot and its egg using this example:

- Brainrot: `Skibidi Brainrot`
- Egg: `Skibidi Block`

---

## 1) Create the Roblox assets (Studio)

### 1.1 Add the egg model
In **ReplicatedStorage.Game.Eggs**, create:

- Folder: `Skibidi` (this is the egg rarity key)
- Model inside that folder: `Block`

Your final path must be:

`ReplicatedStorage.Game.Eggs.Skibidi.Block`

### 1.2 Add the brainrot model
In **ReplicatedStorage.Game.Pigeons**, create:

- Model: `Skibidi Brainrot`

Your final path must be:

`ReplicatedStorage.Game.Pigeons.Skibidi Brainrot`

> The model name must exactly match the name used in `PigeonInfo.luau` and in the `Pigeons` list of `EggInfo.luau`.

---

## 2) Register the egg in `EggInfo`

Edit:

`src/ReplicatedStorage/Info/EggInfo.luau`

Add a new entry in the same format as existing blocks:

- Key: `["Skibidi Block"]`
- `DisplayName = "Skibidi Block"`
- `Rarity = "Skibidi"`
- `Cost = ...`
- `HoldDuration = ...`
- `HatchTime = ...`
- `Pigeons = { ... }` including `Skibidi Brainrot`

For this case, add `Skibidi Brainrot` to the `Pigeons` list with `Weight` and `Chance`.

Important naming rule:

- `Skibidi Block` must be exactly two words (`<Rarity> <ModelName>`), because server placement validates and splits egg names in that format.

---

## 3) Register the brainrot stats in `PigeonInfo`

Edit:

`src/ReplicatedStorage/Info/PigeonInfo.luau`

Add:

- Key: `["Skibidi Brainrot"]`
- Fields: `Multiplier`, `Price`, `stealTier`, `Weight = { Min = ..., Max = ... }`
- Optional: `CustomSound`

If this entry is missing, hatching logic cannot apply final stats correctly.

---

## 4) Make the rarity spawn naturally on conveyor

Edit:

`src/ReplicatedStorage/Info/EggSpawnInfo.luau`

Add `Skibidi` in:

- `RarityRates` (spawn weight)
- `PityTimes` (optional but recommended)

If you skip this, `Skibidi Block` can still exist/inventory-place/hatch, but it will not be selected by normal random conveyor spawning.

---

## 5) (If needed) Add timer board UI for the new rarity

If you added `Skibidi` to `PityTimes`, also add a matching label in:

`workspace.Map.Unsorted.EggTimerBoard.SurfaceGui.Holder`

Create child:

- Frame/Text object named `Skibidi`
- Inside it, a `Timer` TextLabel

This is required so the pity countdown display can find and update the timer.

---

## 6) Sync/save the place

If you are using Rojo flow:

1. Save/sync Studio changes for `ReplicatedStorage.Game.Eggs` and `ReplicatedStorage.Game.Pigeons`.
2. Ensure your source tree reflects expected assets/config edits.

---

## 7) Verification checklist (must pass)

1. Buy/spawn a `Skibidi Block`.
2. Place it on your plot (no placement reject).
3. Wait for hatch completion.
4. Confirm spawned brainrot is `Skibidi Brainrot`.
5. Confirm earnings/weight use the new `PigeonInfo` values.
6. Confirm index UI shows unlock path from `Skibidi Block`.
7. If `RarityRates` was updated, confirm `Skibidi` eggs appear on conveyor over time.
8. If `PityTimes` was updated, confirm timer board shows and updates `Skibidi`.

---

## 8) Quick file checklist

- `src/ReplicatedStorage/Info/EggInfo.luau`
- `src/ReplicatedStorage/Info/PigeonInfo.luau`
- `src/ReplicatedStorage/Info/EggSpawnInfo.luau` (if natural spawning is desired)
- Studio assets:
  - `ReplicatedStorage.Game.Eggs.Skibidi.Block`
  - `ReplicatedStorage.Game.Pigeons.Skibidi Brainrot`