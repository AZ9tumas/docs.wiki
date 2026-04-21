# MPP Wiki

Welcome to the **MPP** project wiki — the central reference for all game systems, events, and services.

---

## Core Systems

| System | Description |
| --- | --- |
| [Tutorial](Tutorial) | New-player onboarding — guides players through buying an egg, placing it, hatching a pigeon, and claiming their first quest. Beam-guided, typewriter text, progress-persisted. |
| [Conveyor Belt & Egg Spawning](ConveyorBelt) | The core gameplay loop — server spawns eggs on two parallel conveyor belts, players purchase and hatch them into pigeons. Covers rarity weights, pity timers, mutations, client-side movement, egg placement, and hatching. |
| [Egg Evolution](EggEvolution) | Multi-model egg evolution system — players place eggs into Evolution Machines for timed upgrades. Supports multiple concurrent evolutions per plot, offline persistence, Robux skip/protection, and purchasable extra machine slots. |
| [DistributerService](DistributerService) | General-purpose Knit service that clones template parts and scatters them at random positions inside a defined region. Used for collectible spawning (e.g. starfish on the aquatic map). |
| [AFK World](AFKWorld) | Teleports players to a separate Roblox place for passive Gem income. Config-driven NPC dialog and teleport service. |
| [How to add new brainrots and lucky blocks to the game](HowToAddNewBrainrotsAndLuckyBlocksToTheGame) | Step-by-step content authoring guide for adding a new block + brainrot pair (example: Skibidi Block → Skibidi Brainrot), including required config files and asset paths. |

---

## Event Systems

These are the reusable event frameworks. Each follows a **Config → Service → NPC Script** architecture — edit only the config file to set up a new event.

### Trade & Reward Events

| Event Type | Description |
| --- | --- |
| [Direct Trade Scaling Event](DirectTradeScalingEvent) | Simplest pattern — trade a pigeon, pick 1 of 3 tiered rewards. No currency, no season pass. (e.g. GreedySmith, Prehistoric, AquaticCrab) |
| [Event Update](EventUpdate) | Simplified event update system — trade pigeons to an NPC, pick 1 of 3 rewards. No mutation required, no currency step. |
| [Time-Gated Trade Event](TimeGatedTradeEvent) | Two-step trade — pigeon → currency → spend in trade menu → pick 1 of 3 rewards. Rate-limited by a sliding window debounce. (e.g. DUO Event) |

### Multi-Track & Progression Events

| Event Type | Description |
| --- | --- |
| [Dual Progress Event](DualProgressEvent) | Two parallel tracks: (1) currency trade menu with pick-1-of-3 rewards, and (2) a DNA Machine that accumulates progress toward a final reward egg. (e.g. Prehistoric Event) |
| [Seasonal Update](SeasonalUpdate) | XP-based tier progression with a Season Pass UI (Free + Premium tracks). Players trade mutated pigeons for XP to unlock tiered rewards. (e.g. Winter Event) |
| [Activity Hub Event](ActivityHubEvent) | Full-featured multi-track event with trade NPC, XP NPC, collectibles, currency shop, portal system, and quests. The most complex event type. (e.g. Aquatic Event) |

---

## Admin & Live Ops

| System | Description |
| --- | --- |
| [Admin Abuse](AdminAbuse) | Live-event command system — spawn eggs, trigger global events, broadcast messages, restock the gear shop, and grant items. Powered by Cmdr with cross-server MessagingService and Discord webhook notifications. Includes scheduled message support via webhook. |

---

## Shared Modules

Several UI and logic modules are shared across event systems:

| Module | Location | Used By |
| --- | --- | --- |
| **RewardUIHandler** | `ReplicatedStorage/Modules` | DirectTrade, TimeGatedTrade, DualProgress, EventUpdate, ActivityHub |
| **TradeMenuHandler** | `ReplicatedStorage/Modules` | TimeGatedTrade, DualProgress, ActivityHub |
| **ShopUIHandler** | `ReplicatedStorage/Modules` | ActivityHub (currency shop), Zen Shop |
| **SeasonPassUIHandler** | `ReplicatedStorage/Modules` | SeasonalUpdate |
| **DialogModule** | `ReplicatedStorage` | All NPC dialog scripts |

---

## Quick Reference — Event Comparison

| Feature | DirectTrade | EventUpdate | TimeGatedTrade | DualProgress | Seasonal | ActivityHub |
| --- | --- | --- | --- | --- | --- | --- |
| Currency system | — | — | Yes | Yes | — | Yes |
| Trade menu | — | — | Yes | Yes | — | Yes |
| Pick 1 of 3 rewards | Yes | Yes | Yes | Yes | — | Yes |
| XP / tier progression | — | — | — | — | Yes | Yes |
| Season Pass (Free + Premium) | — | — | — | — | Yes | — |
| DNA Machine / progress bar | — | — | — | Yes | — | — |
| Collectibles | — | — | — | — | — | Yes |
| Shop | — | — | — | — | — | Yes |
| Portal / island | — | — | — | — | — | Yes |
| Quests | — | — | — | — | — | Yes |
| Rate limiting / debounce | — | — | Yes | — | — | Yes |
| Mutation required | — | — | — | — | Yes | — |

---

## Project Structure

```
src/
├── ReplicatedFirst/          # Preloader, soft shutdown client
├── ReplicatedStorage/        # Configs, shared modules, controllers, game data
│   ├── Configs/
│   ├── Controllers/
│   ├── Modules/              # RewardUIHandler, TradeMenuHandler, ShopUIHandler, etc.
│   ├── Info/                 # EggInfo, EggSpawnInfo, MutationsInfo, etc.
│   └── Packages/
├── ServerScriptService/      # Server scripts, Knit bootstrap, event managers
│   ├── NewGlobalEventManager/
│   ├── Cmdr/                 # Admin commands
│   └── StoreManager/
├── ServerStorage/            # Knit services (not in source tree — live in .rbxl)
├── StarterGui/               # Client UI scripts
├── StarterPlayer/            # Client player scripts (egg movement, etc.)
└── Workspace/                # Map, plots, conveyor belts, event folders
```

---

## Getting Started

1. **Setting up a new event:** Pick the event type closest to your needs from the table above, then read its wiki page. Each guide walks through config fields, workspace layout, NPC model structure, and UI setup.
2. **Config-only changes:** All event systems are designed so you only edit the config file (e.g. `DirectTradeConfig.luau`) — no code changes needed in services or NPC scripts.
3. **Shared modules:** If your event uses a trade menu, reward picker, or shop, the shared modules handle the UI automatically. Just point your config at the correct frame name.