# Admin Abuse

**Admin Abuse** is the live-event command system that lets authorized admins spawn eggs, trigger global events, broadcast messages, restock the gear shop, and grant items to players — all from an in-game command bar powered by [Cmdr](https://github.com/evaera/Cmdr). Every command runs **cross-server** via `MessagingService` and posts a Discord webhook notification so the community knows something just happened.

---

## Table of Contents

- [How It Works](#how-it-works)
- [Permissions](#permissions)
- [Opening the Command Bar](#opening-the-command-bar)
- [Commands Reference](#commands-reference)
  - [SpawnEgg](#spawnegg)
  - [SpawnEvent](#spawnevent)
  - [GlobalNotification](#globalnotification)
  - [Inventory](#inventory)
  - [InventoryCC](#inventorycc)
  - [RestockItem](#restockitem)
- [Scheduled Messages (Discord Webhook)](#scheduled-messages-discord-webhook)
- [Notification Banner UI](#notification-banner-ui)
- [Countdown Timer](#countdown-timer)
- [Architecture Overview](#architecture-overview)

---

## How It Works

1. An authorized user opens the **Cmdr** command bar in-game (press <kbd>F2</kbd> by default).
2. They type a command (e.g. `SpawnEgg Diamond`).
3. The server-side hook checks the user's `UserId` against the allowed list.
4. If authorized, the command handler fires `MessagingService:PublishAsync` so **every active server** receives the action.
5. A Discord webhook simultaneously posts a notification so players in the Discord server are alerted.

---

## Permissions

Permissions are controlled by a whitelist of Roblox `UserId`s in `ReplicatedStorage/Configs/Cmdr.luau`.

| Role | Access | Commands |
| --- | --- | --- |
| **Admin** | Full access to all commands | `SpawnEgg`, `SpawnEvent`, `GlobalNotification`, `Inventory`, `RestockItem` |
| **CC** (Content Creator) | Limited access | `InventoryCC` |

If a non-authorized user attempts to run a command, they receive: *"You do not have permission to use this command!"*

The permission check runs in a `BeforeRun` hook (`ServerScriptService/Cmdr/Hooks/Permissions.luau`) that fires before every command execution.

---

## Opening the Command Bar

There are two ways to access the Admin Abuse panel:

- **Left sidebar** — click the **Admin Abuse** button under `MainUI > LeftSide > Buttons`.
- **Right sidebar** — click the **Admin Abuse** button under `MainUI > RightButtons`.

Both toggle the `AdminAbuse` frame visible/hidden and play a sound effect when opened.

To execute commands, open the **Cmdr** console (default keybind: <kbd>F2</kbd>).

---

## Commands Reference

### SpawnEgg

| Property | Value |
| --- | --- |
| **Name** | `SpawnEgg` |
| **Alias** | `SE` |
| **Group** | Admin |
| **Description** | Spawn a specific rarity egg across all game servers |

**Usage:**

```
SpawnEgg <Rarity>
```

**Available Rarities:**

| Rarity |
| --- |
| Gold |
| Emerald |
| Diamond |
| Rainbow |
| Thunder |
| Saiyan |
| Conqueror |
| Corrupted |
| Galaxy |
| Divine |
| Ancient |
| Mythic |
| Arcane |
| Secret |

**What happens:**
1. Calls `EggSpawnerService:SpawnEggEverywhere(rarity)` — spawns the egg on the conveyor belt in every server.
2. Posts to Discord: *"&lt;@&RoleID&gt; {Rarity} Block Has Been Spawned"* (role ID looked up from `ReplicatedStorage/Info/RoleIdInfo`).

**Example:**

```
SpawnEgg Diamond
```

---

### SpawnEvent

| Property | Value |
| --- | --- |
| **Name** | `SpawnEvent` |
| **Alias** | `SE` |
| **Group** | Admin |
| **Description** | Trigger a global event across all game servers |

**Usage:**

```
SpawnEvent <EventName>
```

**Available Events:**

| Event | Description |
| --- | --- |
| `Earthquake` | Earthquake event |
| `Volcano` | Volcano event |
| `Lightning` | Lightning event |
| `Spot` | Spot event |
| `Cash Rain` | Rains cash for players |
| `Blackhole` | Black hole event |
| `Acid Rain` | Acid rain event |
| `Luck4x` | 4× luck multiplier |
| `Luck8x` | 8× luck multiplier |
| `ZombieEvent` | Zombie invasion event |
| `Obby` | Obby challenge event |
| `Thunderic` | Thunderic event |
| `SkipAllTimers` | Skips all active timers |
| `AllEvents` | Triggers every event simultaneously |
| `Zen` | Zen event |

**What happens:**
1. Publishes `"GlobalEventTrigger"` to `MessagingService` — all servers start the event.
2. Posts to Discord: *"&lt;@&RoleID&gt; {Event} Event has started!"*

**Example:**

```
SpawnEvent Luck8x
```

---

### GlobalNotification

| Property | Value |
| --- | --- |
| **Name** | `GlobalNotification` |
| **Alias** | `GB` |
| **Group** | Admin |
| **Description** | Send a global banner message to all players in every server |

**Usage:**

```
GlobalNotification <Message>
```

**What happens:**
1. Publishes the message string to `MessagingService` topic `"GlobalMessage"`.
2. Every server fires the `GlobalMessageBanner` remote to all connected clients.
3. Each client's **NewAdminAbuseNotificationUI** banner slides in from the top, displays the message, then slides back out.

**Example:**

```
GlobalNotification "Double XP is now active for 1 hour!"
```

---

### Inventory

| Property | Value |
| --- | --- |
| **Name** | `Inventory` |
| **Alias** | `IN` |
| **Group** | Admin |
| **Description** | Add an item to a player's inventory |

**Usage:**

```
Inventory <PlayerName> <ItemName> <Amount>
```

**Arguments:**

| Arg | Type | Description |
| --- | --- | --- |
| `PlayerName` | player | Target player currently in the server |
| `ItemName` | gameItem | Name of the egg, pigeon, or tool to grant |
| `Amount` | number | How many to add (defaults to 1) |

The command auto-detects the item type:

- **Block** (Egg) — matched against `EggInfo` module
- **Pigeon** — matched against a hardcoded pigeon list (23 variants including Pigeon, Baker Pigeon, Messenger Pigeon, Astronaut Pigeon, Cyberpunk Pigeon, etc.)
- **Tool** — matched against a hardcoded tool list (20 variants including Bat, Luck Spray, Shock Spray, Speed Coil, Flying Carpet, OP Slap, etc.)

**Example:**

```
Inventory PlayerName "Speed Coil" 3
```

---

### InventoryCC

| Property | Value |
| --- | --- |
| **Name** | `InventoryCC` |
| **Alias** | `INCC` |
| **Group** | CC (Content Creator) |
| **Description** | Add an item to a player's inventory (content creator variant) |

Works identically to `Inventory` but is restricted to the **CC** permission group instead of Admin. This lets content creators give items during videos/streams without full admin access.

**Usage:**

```
InventoryCC <PlayerName> <ItemName> <Amount>
```

---

### RestockItem

| Property | Value |
| --- | --- |
| **Name** | `RestockItem` |
| **Alias** | `RI` |
| **Group** | Admin |
| **Description** | Restock an item in the gear shop across all servers |

**Usage:**

```
RestockItem <ItemName>
```

**Available Restock Items:**

| Item |
| --- |
| Slap |
| Speed Coil |
| Volcanic Spray |
| Shock Spray |
| Luck Spray |
| Size Spray |

**What happens:**
1. Publishes `"RestockItemGlobal"` to `MessagingService` — every server's tool shop updates.
2. Posts to Discord: *"&lt;@&RoleID&gt; {Item} Got restocked!"*

**Example:**

```
RestockItem "Speed Coil"
```

---

## Scheduled Messages (Discord Webhook)

Certain users can **schedule banner messages** that appear in-game by triggering a Discord webhook externally. This provides a way to push announcements into the game without being online in Roblox.

### How It Works

1. An authorized user sends a request to the **Discord webhook URL** with a message payload.
2. The webhook's integration is listened to by the server, which calls `MessagingService:PublishAsync("GlobalMessage", message)`.
3. Every active server receives the message and fires the `GlobalMessageBanner` remote event to all clients.
4. The **NewAdminAbuseNotificationUI** banner animates on-screen for every player.

### Webhook Payload Format

The webhook expects a JSON payload:

```json
{
  "content": "Your announcement message here",
  "username": "Event Notifier"
}
```

The `content` field is the message string that will be displayed in-game. The `username` field sets the bot name shown in Discord.

### Use Cases

- **Pre-scheduling event announcements** — e.g. *"Admin Abuse starts in 30 minutes! Get ready!"*
- **Announcing maintenance** — e.g. *"Server restart in 10 minutes."*
- **Promoting community events** — e.g. *"Join the Discord for a giveaway!"*

> **Note:** Webhook-triggered messages also post to the Discord channel, so the community sees the announcement in both Discord and in-game simultaneously.

---

## Notification Banner UI

The **NewAdminAbuseNotificationUI** (`StarterGui > NewAdminAbuseNotificationUI`) is the full-screen overlay that displays global messages to players.

### UI Structure

```
NewAdminAbuseNotificationUI (ScreenGui)
└── Container (Frame)
    ├── Description (TextLabel)    — The message text (RichText, Fredoka One font, white)
    ├── Egg (ImageLabel)           — Avatar headshot thumbnail on the left
    ├── Tile (ImageLabel)          — Tiled background pattern (ZIndex -2)
    ├── Streaks (ImageLabel)       — Decorative streak overlay (ZIndex -1)
    ├── Frame                      — Gradient backdrop with UIStroke
    ├── UICorner                   — Rounded corners
    ├── UIStroke                   — Border outline
    ├── UIGradient                 — Background colour gradient
    └── UIAspectRatioConstraint    — Keeps the banner proportional
```

### Animation Behaviour

The banner is controlled by `StarterGui/GlobalMessageBanner.client.luau`:

| Step | Duration | Easing |
| --- | --- | --- |
| **Slide in** from above the screen | 0.45 s | Quint Out |
| **Hold** on screen | 3.5–9 s (dynamic) | — |
| **Slide out** above the screen | 0.35 s | Quad In |

**Hold duration** scales with message length — longer messages stay on screen longer (calculated from text size measurement and character count, clamped between 3.5 and 9 seconds).

If multiple messages arrive while the banner is already playing, they are **queued** and play sequentially — no messages are lost.

### Position Attributes

The `Container` frame stores its on/off screen positions as attributes:

| Attribute | Value | Purpose |
| --- | --- | --- |
| `OnScreen` | `{0.5, 0}, {0.8, 0}` | Visible position (centered, near bottom) |
| `OffScreen` | `{0.5, 0}, {1.25, 0}` | Hidden position (below screen) |

---

## Countdown Timer

The Admin Abuse frame includes a **countdown timer** (`MainUI > Frames > AdminAbuse > Main > ScrollingFrame > Buff > Title > LocalScript`) that shows when the next Admin Abuse session starts.

### Display Formats

| Time Remaining | Format |
| --- | --- |
| ≥ 1 day | `Admin abuse starts in Xd:Xh` |
| ≥ 1 hour | `Admin abuse starts in Xh:XXm` |
| ≥ 1 minute | `Admin abuse starts in Xm:XXs` |
| < 1 minute | `Admin abuse starts in Xs` |
| Expired | The frame auto-hides and the button is removed |

The target date/time is hardcoded in the script as a UTC timestamp. The timer updates every second.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Admin (In-Game)                       │
│                  Opens Cmdr Console                     │
└──────────────────────┬──────────────────────────────────┘
                       │ types command
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Cmdr Permission Hook                       │
│       Checks UserId against Admins / CC list            │
└──────────────────────┬──────────────────────────────────┘
                       │ authorized
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Command Server Handler                     │
│   (EggSpawn / EventSpawn / GlobalNotification / etc.)   │
├─────────────────────────┬───────────────────────────────┤
│  MessagingService       │  Discord Webhook (HTTP POST)  │
│  PublishAsync(topic)    │  Posts notification to channel │
└────────┬────────────────┴───────────────┬───────────────┘
         │                                │
         ▼                                ▼
┌──────────────────────┐    ┌─────────────────────────────┐
│   All Game Servers   │    │   Discord Server Channel    │
│  Subscribe & execute │    │  "@Role — X has spawned!"   │
└────────┬─────────────┘    └─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────┐
│            NewAdminAbuseNotificationUI                   │
│   Slides in → holds (3.5-9s) → slides out for each msg  │
└──────────────────────────────────────────────────────────┘
```

### Key Files

| File | Purpose |
| --- | --- |
| `ReplicatedStorage/Configs/Cmdr.luau` | Admin & CC UserId whitelist |
| `ServerScriptService/Cmdr/Hooks/Permissions.luau` | Permission check before every command |
| `ServerScriptService/Cmdr/Commands/EggSpawn.luau` | SpawnEgg command definition |
| `ServerScriptService/Cmdr/Commands/EggSpawnServer.luau` | SpawnEgg server handler |
| `ServerScriptService/Cmdr/Commands/EventSpawn.luau` | SpawnEvent command definition |
| `ServerScriptService/Cmdr/Commands/EventSpawnServer.luau` | SpawnEvent server handler |
| `ServerScriptService/Cmdr/Commands/GlobalNotification.luau` | GlobalNotification command definition |
| `ServerScriptService/Cmdr/Commands/GlobalNotificationServer.luau` | GlobalNotification server handler |
| `ServerScriptService/Cmdr/Commands/InventoryAdd.luau` | Inventory command definition |
| `ServerScriptService/Cmdr/Commands/InventoryAdd_2.luau` | InventoryCC command definition |
| `ServerScriptService/Cmdr/Commands/InventoryAddServer.luau` | Inventory server handler |
| `ServerScriptService/Cmdr/Commands/RestockItem.luau` | RestockItem command definition |
| `ServerScriptService/Cmdr/Commands/RestockItemServer.luau` | RestockItem server handler |
| `ServerScriptService/Cmdr/Types/Rarity.luau` | Rarity enum values |
| `ServerScriptService/Cmdr/Types/Events.luau` | Event enum values |
| `ServerScriptService/Cmdr/Types/RestockItem.luau` | Restock item enum values |
| `ServerScriptService/Cmdr/Types/GameItem.luau` | Combined egg + tool item list |
| `StarterGui/GlobalMessageBanner.client.luau` | Banner animation & queue logic |
| `StarterGui/NewAdminAbuseNotificationUI` | Notification banner ScreenGui |
