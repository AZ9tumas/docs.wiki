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

## Scheduled Messages (Discord Webhook & Open Cloud API)

Authorized users can **broadcast messages to Discord** when commands run and **push banner messages into the game** from outside Roblox. These are two separate systems:

- **Discord webhook** — one-way, **Game → Discord only**. Posts notifications to a Discord channel when an admin runs a command. Cannot send data back to Roblox.
- **Roblox Open Cloud Messaging Service API** — one-way, **External → Game only**. Publishes to a MessagingService topic so all game servers display a banner. This is the mechanism for scheduled/remote messages.

> **Important:** Discord webhooks **cannot** send messages into Roblox. To push a message into the game from outside, you must use the Roblox Open Cloud API (not the Discord webhook).

### How It Works

There are two webhook directions in the Admin Abuse system:

| Direction | Purpose | Technology |
| --- | --- | --- |
| **Game → Discord** (outgoing) | Notify the Discord community when an admin runs a command | `HttpService:PostAsync` to a Discord webhook URL |
| **External → Game** (incoming) | Push a scheduled message into all game servers from outside Roblox | Roblox **Open Cloud Messaging Service API** publishing to the `"GlobalMessage"` topic |

#### Outgoing flow (Game → Discord)

When an admin runs a command like `SpawnEgg` or `SpawnEvent`, the server handler posts to a Discord webhook so the community sees the notification:

```
Admin runs command in-game
  → Command server handler executes
  → HttpService:PostAsync(webhookURL, payload)
  → Discord channel receives "@Role — X has spawned!"
```

#### Incoming flow (External → Game)

When an authorized user triggers the webhook from Discord (or any external tool), the message is delivered to every game server:

```
External HTTP request hits Open Cloud API
  → Publishes to MessagingService topic "GlobalMessage"
  → NewEggSpawner subscribes and fires globalMessageRemote:FireAllClients(message)
  → GlobalMessageBanner.client.luau receives the remote
  → NewAdminAbuseNotificationUI banner animates on-screen
```

---

### Setting Up the Outgoing Webhook (Game → Discord)

This is already configured in the codebase. If you need to change the webhook or set up a new one:

#### 1. Create a Discord Webhook

1. Open your Discord server and go to **Server Settings → Integrations → Webhooks**.
2. Click **New Webhook**.
3. Name it (e.g. `Event Notifier`), select the target channel, and click **Copy Webhook URL**.
4. The URL will look like: `https://discord.com/api/webhooks/<ID>/<TOKEN>`

#### 2. Use a Webhook Proxy (Required)

Roblox blocks direct HTTP requests to `discord.com`. The codebase uses a **webhook proxy** to relay requests. Replace the `discord.com` domain with a proxy:

```
Original:  https://discord.com/api/webhooks/<ID>/<TOKEN>
Proxied:   https://webhook.lewisakura.moe/api/webhooks/<ID>/<TOKEN>
```

> **Tip:** Other proxy services like [hooks.hyra.io](https://hooks.hyra.io) or self-hosted solutions also work. The proxy simply forwards the POST request to Discord.

#### 3. Update the Webhook URL in Scripts

The webhook URL is defined at the top of each command server handler. Update it in all four files:

| File | Variable |
| --- | --- |
| `ServerScriptService/Cmdr/Commands/EggSpawnServer.luau` | `local webhook = "..."` |
| `ServerScriptService/Cmdr/Commands/EventSpawnServer.luau` | `local webhook = "..."` |
| `ServerScriptService/Cmdr/Commands/RestockItemServer.luau` | `local webhook = "..."` |
| `ServerScriptService/OldGlobalEventManager/init.server.luau` | `local webhook = "..."` |

#### 4. Configure Role Mentions

Each command looks up a Discord role ID from `ReplicatedStorage/Info/RoleIdInfo` to ping the correct role. The module maps item/event names to Discord role mention strings (e.g. `<@&123456789>`). Add entries to `RoleIdInfo` for any new rarities or events you want to ping.

---

### Setting Up Scheduled Messages (External → Game)

This is how you push banner messages into the game **without being online in Roblox**. It uses the **Roblox Open Cloud Messaging Service API**.

#### 1. Create an Open Cloud API Key

1. Go to [Roblox Creator Hub → Credentials](https://create.roblox.com/credentials).
2. Click **Create API Key**.
3. Name it (e.g. `ScheduledMessages`).
4. Under **Access Permissions**, add the **Messaging Service API**:
   - Select your experience (game).
   - Add the `universe-messaging-service:publish` permission.
5. Under **Security**, add the IP addresses or CIDR ranges of the machine(s) that will call the API (or use `0.0.0.0/0` for development — **not recommended for production**).
6. Click **Save** and copy the API key.

#### 2. Find Your Universe ID

1. Go to your game's page on the Roblox Creator Dashboard.
2. The **Universe ID** is shown on the overview page, or in the URL: `https://create.roblox.com/dashboard/creations/experiences/<UniverseID>/overview`.

#### 3. Send a Scheduled Message

Use any HTTP client (cURL, Postman, a Discord bot, a scheduled script, etc.) to publish to the `"GlobalMessage"` topic.

**API Endpoint:**

```
POST https://apis.roblox.com/messaging-service/v1/universes/{universeId}/topics/GlobalMessage
```

**Headers:**

| Header | Value |
| --- | --- |
| `x-api-key` | Your Open Cloud API key |
| `Content-Type` | `application/json` |

**Body:**

```json
{
  "message": "Your announcement text here"
}
```

**cURL Example:**

```bash
curl -X POST \
  "https://apis.roblox.com/messaging-service/v1/universes/YOUR_UNIVERSE_ID/topics/GlobalMessage" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Admin Abuse starts in 30 minutes! Get ready!"}'
```

**Python Example:**

```python
import requests

UNIVERSE_ID = "YOUR_UNIVERSE_ID"
API_KEY = "YOUR_API_KEY"

url = f"https://apis.roblox.com/messaging-service/v1/universes/{UNIVERSE_ID}/topics/GlobalMessage"
headers = {
    "x-api-key": API_KEY,
    "Content-Type": "application/json"
}
payload = {"message": "Double XP is now active for 1 hour!"}

response = requests.post(url, json=payload, headers=headers)
print(response.status_code)  # 200 = success
```

#### 4. Automate with a Discord Bot (Optional)

To let authorized users schedule messages directly from Discord:

1. Create a Discord bot (or use an existing one).
2. Add a slash command (e.g. `/announce <message>`).
3. When the command is triggered, the bot calls the Open Cloud API above with the message.
4. The message appears in-game via `NewAdminAbuseNotificationUI` **and** can optionally be echoed to a Discord channel.

#### 5. Schedule with Cron / Task Scheduler (Optional)

For timed announcements without manual intervention:

- **Linux/macOS:** Use `cron` to run the cURL command at a specific time.
- **Windows:** Use **Task Scheduler** to run a PowerShell script at a specific time.
- **Cloud:** Use AWS Lambda + EventBridge, GitHub Actions scheduled workflows, or any cron service.

**Example (cron — 5 minutes before an event at 8:25 PM UTC):**

```
25 20 * * 6 curl -X POST "https://apis.roblox.com/messaging-service/v1/universes/YOUR_UNIVERSE_ID/topics/GlobalMessage" -H "x-api-key: YOUR_API_KEY" -H "Content-Type: application/json" -d '{"message": "Admin Abuse starts in 5 minutes!"}'
```

### Outgoing Webhook Payload Format

Commands that post to Discord use this payload structure:

```json
{
  "content": "<@&ROLE_ID> Diamond Block Has Been Spawned",
  "username": "Event Notifier"
}
```

| Field | Description |
| --- | --- |
| `content` | The message body. Includes a Discord role mention (`<@&ID>`) looked up from `RoleIdInfo`. |
| `username` | Overrides the webhook's display name in Discord. Always set to `"Event Notifier"`. |

### Use Cases

- **Pre-scheduling event announcements** — e.g. *"Admin Abuse starts in 30 minutes! Get ready!"*
- **Announcing maintenance** — e.g. *"Server restart in 10 minutes."*
- **Promoting community events** — e.g. *"Join the Discord for a giveaway!"*
- **Automated weekly reminders** — cron job that fires every Saturday before the event.

> **Note:** Outgoing webhook messages from commands post to the Discord channel automatically. Incoming scheduled messages (via Open Cloud API) only appear in-game unless your bot explicitly echoes them to Discord as well.

---

### Usage Examples (End-to-End Walkthroughs)

Once both the outgoing Discord webhook and the incoming Open Cloud API key are set up, here is how you use them in practice.

---

#### Example 1 — Spawning an egg in-game (triggers Discord notification automatically)

You're in the game and want to spawn a Diamond egg for all servers.

1. Press <kbd>F2</kbd> to open the Cmdr console.
2. Type:
   ```
   SpawnEgg Diamond
   ```
3. Press <kbd>Enter</kbd>.

**What players see:**
- Every server spawns a Diamond egg on the conveyor belt.
- A notification remote fires, showing *"Diamond Egg Was spawned by an admin!"* in-game.

**What Discord sees (automatic — no extra steps):**
- The `#events` channel (or whichever channel the webhook targets) receives:
  > **Event Notifier:** @Diamond Block Diamond Block Has Been Spawned

You don't need to do anything extra for the Discord side — the server handler in `EggSpawnServer.luau` posts the webhook for you.

---

#### Example 2 — Sending a custom banner message from inside the game

You want to tell all players across every server that a giveaway is starting.

1. Press <kbd>F2</kbd> to open the Cmdr console.
2. Type:
   ```
   GlobalNotification "Giveaway starting in the Discord server! Join now for free eggs!"
   ```
3. Press <kbd>Enter</kbd>.

**What players see:**
- The `NewAdminAbuseNotificationUI` banner slides down from the top of the screen, shows the message for ~5 seconds (auto-scaled to message length), then slides back up.
- This happens on **every active server** simultaneously.

---

#### Example 3 — Pushing a banner message into the game from your desktop (not logged into Roblox)

It's Saturday afternoon and the Admin Abuse event starts at 8:30 PM UTC. You want to send a reminder at 8:00 PM without opening Roblox.

**Option A — cURL from terminal:**

```bash
curl -X POST \
  "https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage" \
  -H "x-api-key: abc123-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"message": "Admin Abuse starts in 30 minutes! Get ready!"}'
```

If you get `200 OK`, the message was delivered to all servers.

**Option B — PowerShell (Windows):**

```powershell
$headers = @{
    "x-api-key"    = "abc123-your-api-key"
    "Content-Type" = "application/json"
}
$body = @{ message = "Admin Abuse starts in 30 minutes! Get ready!" } | ConvertTo-Json

Invoke-RestMethod `
    -Uri "https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage" `
    -Method Post `
    -Headers $headers `
    -Body $body
```

**What players see:**
- The exact same banner animation as if an admin had typed `GlobalNotification` in Cmdr — the client can't tell the difference.

---

#### Example 4 — Scheduling a series of countdown messages automatically

You want three automated messages before Saturday's Admin Abuse event: 30 min, 10 min, and 1 min before start.

**Linux/macOS cron (crontab -e):**

```cron
# 30 minutes before (8:00 PM UTC every Saturday)
0 20 * * 6 curl -s -X POST "https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage" -H "x-api-key: abc123-your-api-key" -H "Content-Type: application/json" -d '{"message": "Admin Abuse starts in 30 minutes!"}'

# 10 minutes before (8:20 PM UTC every Saturday)
20 20 * * 6 curl -s -X POST "https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage" -H "x-api-key: abc123-your-api-key" -H "Content-Type: application/json" -d '{"message": "Admin Abuse starts in 10 minutes!"}'

# 1 minute before (8:29 PM UTC every Saturday)
29 20 * * 6 curl -s -X POST "https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage" -H "x-api-key: abc123-your-api-key" -H "Content-Type: application/json" -d '{"message": "Admin Abuse starts in 1 minute! Get to your plots!"}'
```

**Windows Task Scheduler:**

1. Open **Task Scheduler** → **Create Basic Task**.
2. Set the trigger to **Weekly**, every **Saturday** at **8:00 PM** (adjust to your timezone).
3. Set the action to **Start a Program**: `powershell.exe`
4. Add arguments:
   ```
   -Command "Invoke-RestMethod -Uri 'https://apis.roblox.com/messaging-service/v1/universes/123456789/topics/GlobalMessage' -Method Post -Headers @{'x-api-key'='abc123-your-api-key';'Content-Type'='application/json'} -Body '{\"message\":\"Admin Abuse starts in 30 minutes!\"}'"
   ```
5. Repeat for each countdown interval.

---

#### Example 5 — Discord bot slash command for on-demand messages

If you have a Discord bot running (e.g. with discord.js or discord.py), you can add a slash command so any authorized moderator can push messages from Discord to the game.

**discord.py example:**

```python
import discord
from discord import app_commands
import requests

UNIVERSE_ID = "123456789"
API_KEY = "abc123-your-api-key"
ALLOWED_ROLE_ID = 987654321  # Discord role that can use this command

bot = discord.Client(intents=discord.Intents.default())
tree = app_commands.CommandTree(bot)

@tree.command(name="announce", description="Send a banner message to all game servers")
@app_commands.describe(message="The message to display in-game")
async def announce(interaction: discord.Interaction, message: str):
    # Check permissions
    if not any(role.id == ALLOWED_ROLE_ID for role in interaction.user.roles):
        await interaction.response.send_message("You don't have permission.", ephemeral=True)
        return

    # Send to Roblox
    url = f"https://apis.roblox.com/messaging-service/v1/universes/{UNIVERSE_ID}/topics/GlobalMessage"
    headers = {"x-api-key": API_KEY, "Content-Type": "application/json"}
    resp = requests.post(url, json={"message": message}, headers=headers)

    if resp.status_code == 200:
        await interaction.response.send_message(f"Sent to all servers: **{message}**")
    else:
        await interaction.response.send_message(f"Failed ({resp.status_code}): {resp.text}", ephemeral=True)
```

**How a moderator uses it in Discord:**

```
/announce message: Admin Abuse starts in 5 minutes!
```

The bot replies: *"Sent to all servers: **Admin Abuse starts in 5 minutes!**"* — and the banner appears in-game instantly.

---

#### Example 6 — GitHub Actions scheduled workflow (fully hands-free)

If you want zero manual intervention, use a GitHub Actions workflow that runs on a cron schedule:

```yaml
# .github/workflows/admin-abuse-reminders.yml
name: Admin Abuse Reminders

on:
  schedule:
    # Every Saturday at 8:00 PM UTC (30 min before event)
    - cron: "0 20 * * 6"

jobs:
  send-reminder:
    runs-on: ubuntu-latest
    steps:
      - name: Send 30-min reminder
        run: |
          curl -s -X POST \
            "https://apis.roblox.com/messaging-service/v1/universes/${{ secrets.UNIVERSE_ID }}/topics/GlobalMessage" \
            -H "x-api-key: ${{ secrets.ROBLOX_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{"message": "Admin Abuse starts in 30 minutes! Get ready!"}'
```

Store `UNIVERSE_ID` and `ROBLOX_API_KEY` in your repository's **Settings → Secrets and variables → Actions**.

---

### Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Discord webhook returns `403` | Roblox blocks `discord.com` directly | Use a webhook proxy (see [Use a Webhook Proxy](#2-use-a-webhook-proxy-required)) |
| Open Cloud API returns `401` | Invalid or expired API key | Regenerate the key at [Creator Hub → Credentials](https://create.roblox.com/credentials) |
| Open Cloud API returns `403` | API key missing `universe-messaging-service:publish` permission, or IP not whitelisted | Edit API key permissions and security settings |
| Open Cloud API returns `404` | Wrong Universe ID or topic name typo | Double-check the Universe ID and ensure the topic is exactly `GlobalMessage` (case-sensitive) |
| Message sent successfully but nothing appears in-game | No active servers running, or `NewEggSpawner` hasn't initialized yet | Ensure at least one server is live; the subscriber in `NewEggSpawner` must have called `SubscribeAsync` before the message arrives |
| Banner shows but is cut off or too fast | Message is very short (< 10 chars) | Hold duration is clamped at a minimum of 3.5 seconds — this is expected for short messages |
| Multiple banners overlap | Multiple messages sent in rapid succession | Messages are queued and play sequentially — they won't overlap, but the last one may take a while to appear |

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
