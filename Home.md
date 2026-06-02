# UNDER MAINTENANCE!!! (this wiki is for v2.0.0)
# InvitesRewards — Wiki

Welcome to the **InvitesRewards** plugin wiki. This plugin links Discord invite tracking to in-game Minecraft rewards — when someone joins your Discord server via an invite, the inviter receives a reward code via DM, which they can redeem in-game for items, economy, or any console command.

- **Author:** [NotNawfas](https://notnawfas.qzz.io)
- **Modrinth:** [modrinth.com/plugin/invitesrewards](https://modrinth.com/plugin/invitesrewards)
- **GitHub:** [github.com/notnawfas/InvitesRewards](https://github.com/notnawfas/InvitesRewards)
- **Discord:** [discord.notnawfas.qzz.io](https://discord.notnawfas.qzz.io)

> ⚠️ **Only download this plugin from the official sources listed above.** Modified copies may steal your bot token or harm your server.

---

## Table of Contents

1. [Installation](#installation)
2. [Discord Bot Setup](#discord-bot-setup)
3. [Configuration Guide](#configuration-guide)
4. [Commands](#commands)
5. [Permissions](#permissions)
6. [PlaceholderAPI Placeholders](#placeholderapi-placeholders)
7. [DiscordSRV Integration](#discordsrv-integration)
8. [Account Linking](#account-linking)
9. [Reward Groups](#reward-groups)
10. [Database Configuration](#database-configuration)
11. [How Invite Tracking Works](#how-invite-tracking-works)
12. [Rate Limiting & Security](#rate-limiting--security)
13. [Message Formatting](#message-formatting)

---

## Installation

1. Download the plugin from [Modrinth](https://modrinth.com/plugin/invitesrewards).
2. Place the JAR file in your server's `plugins` folder.
3. Restart the server.
4. Configure the `config.yml` and `rewards.yml` files in `plugins/InvitesRewards/`.
5. Run `/ir reload` to apply changes.

> **Note:** Do not use **PlugManX** or similar plugins to force load/unload — the plugin may not work properly. Always restart the server for full initialization.

---

## Discord Bot Setup

The most important step is setting up the Discord bot.

### Step 1: Create a Discord Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **"New Application"** and give it a name.
3. Customize the bot's profile picture and username as desired.

### Step 2: Configure the Bot

1. Go to the **Bot** tab in your application.
2. Make your bot **private** (important — prevents others from adding it to their servers).
3. Enable these **Privileged Gateway Intents**:
   - ✅ Presence Intent
   - ✅ Server Members Intent
   - ✅ Message Content Intent
4. Click **"Reset Token"** and **copy the bot token** (you may need to verify with your password).

### Step 3: Add the Bot to Your Server

1. Go to the **General Information** tab.
2. Copy the **Application ID**.
3. Replace `APP_ID` in the following URL with your actual Application ID:

```
https://discord.com/oauth2/authorize?client_id=APP_ID&permissions=32&redirect_uri=https%3A%2F%2Fdiscord.gg%2FfSrNm8RbZ&integration_type=0&scope=bot
```

4. Open the URL in your browser and add the bot to your server.

### Step 4: Configure the Plugin

1. Paste your bot token into the `bot-token` field in `config.yml`.
2. Make sure there are no extra spaces or characters in the token.
3. Run `/ir reload` in-game.

> **Note:** You may see a warning about Java's default logger when starting the bot. This is normal and can be safely ignored.

---

## Configuration Guide

All settings are in `plugins/InvitesRewards/config.yml`. Each option has an inline comment explaining what it does.

| Setting | Default | Description |
|---|---|---|
| `bot-token` | `""` | Your Discord bot token. Get it from [discord.com/developers/applications](https://discord.com/developers/applications) |
| `min-account-age-days` | `7` | Minimum Discord account age (in days) for invites to count as valid. Set to `0` to disable. |
| `code-length` | `8` | Length of generated reward codes. Minimum: 4. |
| `mixed-case-codes` | `true` | Use mixed-case alphanumeric codes (A-Z, a-z, 0-9). More secure than uppercase-only. |
| `code-expire-seconds` | `0` | Seconds before unclaimed codes expire. `0` = never expires. |
| `max-claim-attempts` | `3` | Max failed claim attempts before cooldown. |
| `claim-cooldown-seconds` | `60` | Cooldown in seconds after too many failed attempts. |
| `database-type` | `sqlite` | Storage backend: `"sqlite"` or `"mysql"`. |
| `sqlite-file-name` | `"invitesrewards.db"` | SQLite database file name (in plugin data folder). |
| `discordsrv-hook` | `true` | Whether to hook into DiscordSRV for account linking. |
| `show-link-prompt` | `true` | Whether to prompt players to link Discord on first claim. |
| `leaderboard-page-size` | `10` | Number of entries per leaderboard page. |

---

## Commands

All commands are under `/invitesrewards` (alias: `/ir`).

| Command | Description | Permission |
|---|---|---|
| `/ir generate` | Generate a new reward code. | `invitesrewards.command.generate` |
| `/ir claim <code>` | Claim a reward code. | `invitesrewards.command.claim` |
| `/ir top [page] [type]` | View the invite leaderboard. Types: `valid`, `fake`, `unclaimed`. | `invitesrewards.command.top` |
| `/ir ban <player>` | Ban a player from claiming rewards. They appear at the bottom of the leaderboard with a **[BANNED]** tag. | `invitesrewards.command.ban` |
| `/ir unban <player>` | Unban a player. | `invitesrewards.command.unban` |
| `/ir link [confirm\|deny]` | Link your Minecraft account to your Discord account. | `invitesrewards.command.link` |
| `/ir reload` | Reload the plugin configuration. | `invitesrewards.command.reload` |
| `/ir help` | Show the help message. | `invitesrewards.command.help` |

### Command Examples

```
/ir claim ABC12345         - Claim a reward code
/ir top                    - View page 1 of the valid invites leaderboard
/ir top 2                  - View page 2 of the valid invites leaderboard
/ir top fake               - View page 1 of the fake invites leaderboard
/ir top 3 unclaimed        - View page 3 of the unclaimed invites leaderboard
/ir ban Steve              - Ban Steve from claiming rewards
/ir unban Steve            - Unban Steve
/ir link confirm           - Confirm a pending Discord account link
/ir link deny              - Deny a pending Discord account link
/ir reload                 - Reload config after making changes
```

---

## Permissions

| Permission | Description | Default |
|---|---|---|
| `invitesrewards.admin` | Grants all admin permissions (parent node) | OP |
| `invitesrewards.command.generate` | Generate reward codes | OP |
| `invitesrewards.command.claim` | Claim reward codes | Everyone |
| `invitesrewards.command.top` | View the invite leaderboard | Everyone |
| `invitesrewards.command.ban` | Ban players from claiming rewards | OP |
| `invitesrewards.command.unban` | Unban players from claiming rewards | OP |
| `invitesrewards.command.link` | Link Discord account | Everyone |
| `invitesrewards.command.reload` | Reload plugin configuration | OP |
| `invitesrewards.command.help` | View help message | Everyone |
| `invitesrewards.group.default` | Receive default group rewards on code claim | Everyone |

> **Note:** The `invitesrewards.admin` permission automatically grants `generate`, `reload`, `ban`, and `unban`.

---

## PlaceholderAPI Placeholders

If [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) is installed, the following placeholders are available. They work in any plugin that supports PAPI (scoreboards, chat formats, tab lists, etc.).

### Player Placeholders

| Placeholder | Description | Example Output |
|---|---|---|
| `%invitesrewards_invites%` | Player's valid (claimed) invite count | `5` |
| `%invitesrewards_invites_fake%` | Player's fake invite count (rejoins / age check rejected) | `2` |
| `%invitesrewards_invites_unclaimed%` | Player's unclaimed invite count (codes not yet redeemed) | `1` |
| `%invitesrewards_is_banned%` | Whether the player is banned from claiming | `true` / `false` |
| `%invitesrewards_is_linked%` | Whether the player has a Discord account linked | `true` / `false` |
| `%invitesrewards_discord_name%` | Player's linked Discord username | `CoolDiscordUser` |

### Leaderboard Placeholders

Replace `<rank>` with any number ≥ 1 (e.g., `1`, `2`, `10`, `25`). If the rank doesn't exist, the placeholder returns `---`.

**Valid Invites (default):**

| Placeholder | Description | Example |
|---|---|---|
| `%invitesrewards_invites_top_<rank>%` | Player name at rank | `PlayerA` |
| `%invitesrewards_invites_top_<rank>_name%` | Player name at rank (explicit) | `PlayerA` |
| `%invitesrewards_invites_top_<rank>_count%` | Invite count at rank | `30` |
| `%invitesrewards_invites_top_<rank>_discord%` | Discord name at rank | `PlayerADC` |

**Fake Invites:**

| Placeholder | Description | Example |
|---|---|---|
| `%invitesrewards_invites_top_fake_<rank>%` | Player name at rank (fake sort) | `PlayerB` |
| `%invitesrewards_invites_top_fake_<rank>_name%` | Player name at rank (explicit) | `PlayerB` |
| `%invitesrewards_invites_top_fake_<rank>_count%` | Fake invite count at rank | `12` |
| `%invitesrewards_invites_top_fake_<rank>_discord%` | Discord name at rank (fake sort) | `PlayerBDC` |

**Unclaimed Invites:**

| Placeholder | Description | Example |
|---|---|---|
| `%invitesrewards_invites_top_unclaimed_<rank>%` | Player name at rank (unclaimed sort) | `PlayerC` |
| `%invitesrewards_invites_top_unclaimed_<rank>_name%` | Player name at rank (explicit) | `PlayerC` |
| `%invitesrewards_invites_top_unclaimed_<rank>_count%` | Unclaimed invite count at rank | `4` |
| `%invitesrewards_invites_top_unclaimed_<rank>_discord%` | Discord name at rank (unclaimed sort) | `PlayerCDC` |

### PAPI Usage Examples

```yaml
# Scoreboard — show player's invite count
Invites: %invitesrewards_invites%

# Top 3 leaderboard in chat/tab
#1: %invitesrewards_invites_top_1% - %invitesrewards_invites_top_1_count% invites
#2: %invitesrewards_invites_top_2% - %invitesrewards_invites_top_2_count% invites
#3: %invitesrewards_invites_top_3% - %invitesrewards_invites_top_3_count% invites

# With Discord name
#1: %invitesrewards_invites_top_1% (%invitesrewards_invites_top_1_discord%)

# Fake invites leaderboard
Top Faker: %invitesrewards_invites_top_fake_1% with %invitesrewards_invites_top_fake_1_count% fake invites

# Player info
Banned: %invitesrewards_is_banned%
Linked: %invitesrewards_is_linked%
Discord: %invitesrewards_discord_name%
```

---

## DiscordSRV Integration

If [DiscordSRV](https://modrinth.com/plugin/discordsrv) is installed, InvitesRewards can automatically use DiscordSRV's account linking data.

- Set `discordsrv-hook: true` in `config.yml` (enabled by default).
- Players who linked via DiscordSRV's `/link` command will be automatically recognized — they will **not** see the manual link prompt from InvitesRewards.
- If DiscordSRV is not installed, the plugin works independently with its own linking system.

---

## Account Linking

Since invites happen on Discord but rewards are claimed in Minecraft, the plugin needs to know which Discord user corresponds to which Minecraft player.

### How Linking Works

1. **Automatic (DiscordSRV):** If DiscordSRV is installed and `discordsrv-hook` is enabled, linking happens automatically through DiscordSRV's `/link` command.

2. **Manual (Claim Prompt):** When a player claims a reward code from an unlinked Discord user, the plugin shows a clickable prompt:
   - Click **[YES]** to link your Minecraft account to the Discord user who invited the person.
   - Click **[NO]** to decline. You can still claim the code — linking is optional.
   - Pending links expire after **5 minutes**.

3. **Command:** Use `/ir link confirm` or `/ir link deny` to respond to a pending link.

### Benefits of Linking

- Your invite count is tracked under your Minecraft username.
- You appear on the leaderboard with both your MC name and Discord name.
- PlaceholderAPI placeholders (like `%invitesrewards_invites%`) return your actual invite count.

---

## Reward Groups

Rewards are configured in `plugins/InvitesRewards/rewards.yml`. Each group has a **permission** and a list of **commands** that execute as console when a player claims a code.

```yaml
groups:
  default:
    permission: "invitesrewards.group.default"
    commands: ["give %player_name% diamond 8"]

  vip:
    permission: "invitesrewards.group.vip"
    commands: ["give %player_name% epic_crate_key 1"]

  multiple-commands:
    permission: "invitesrewards.group.multiple-commands"
    commands:
      - "give %player_name% diamond 8"
      - "eco give %player_name% 1000"
      - "broadcast %player_name% just claimed a reward for inviting their friend!"
```

### Important Notes

- Groups are checked **in order** — the first group the player has permission for wins.
- Commands execute as **console** with the highest privileges.
- The `%player_name%` placeholder is replaced with the claiming player's Minecraft username.
- Groups with **empty or missing permissions are skipped** for security.

---

## Database Configuration

### SQLite (Default)

Works out-of-the-box with zero configuration. The database file is stored in `plugins/InvitesRewards/invitesrewards.db`.

```yaml
database-type: sqlite
sqlite-file-name: "invitesrewards.db"
```

### MySQL

For multi-server setups or shared databases, switch to MySQL:

```yaml
database-type: mysql
mysql:
  host: "localhost"
  port: 3306
  database: "invitesrewards"
  username: "root"
  password: ""
```

### Custom Table Names

You can customize all table names to avoid conflicts with other plugins:

```yaml
invites-count-table-name: "ir_invites_count"     # Invite counts per Discord user
reward-codes-table-name: "ir_reward_codes"         # Reward codes
counted-users-table-name: "ir_counted_users"       # Already-counted Discord users
banned-players-table-name: "ir_banned_players"     # Banned players
account-links-table-name: "ir_account_links"       # Discord↔Minecraft account links
```

### Database Tables

| Table | Purpose |
|---|---|
| `ir_invites_count` | Tracks invite counts (valid, fake, unclaimed) per Discord user, linked MC UUID, and ban status |
| `ir_reward_codes` | Stores all reward codes with their status (`active`, `claimed`, `expired`), inviter/invitee Discord IDs, and timestamps |
| `ir_counted_users` | Tracks which Discord users have already been counted to prevent duplicate invite rewards |
| `ir_banned_players` | Stores banned players by MC UUID with reason and timestamp |
| `ir_account_links` | Stores Discord↔Minecraft account links with link source (`discordsrv`, `claim_prompt`, `manual`) |

---

## How Invite Tracking Works

### Invite Attribution

When a member joins your Discord server, the plugin:

1. Checks if the joined user has been counted before (**rejoin detection**).
2. Checks if the user's Discord account meets the minimum age requirement (`min-account-age-days`).
3. Compares current invite use counts with cached counts to determine which invite was used.
4. Only the **single most likely invite** is attributed (the one with the highest use-count increase).

### Invite Categories

| Category | Description |
|---|---|
| **Valid** | The invitee met the age check, wasn't a rejoin, and a reward code was generated. When the code is claimed, it counts as a valid invite for the inviter. |
| **Fake** | The invitee was below the minimum account age, or was already counted before (rejoin). No reward code is generated. The inviter is DM'd about the rejected invite. |
| **Unclaimed** | A valid invite code was generated but hasn't been claimed in-game yet. |

### Invite Count Logic

- **Valid invites** = number of reward codes from your Discord invites that have been **claimed** in-game.
- **Fake invites** = number of invites from your Discord invites that were **rejected** (age check / rejoin).
- **Unclaimed invites** = number of reward codes from your Discord invites that are **pending claim**.

---

## Rate Limiting & Security

### Code Brute-Force Protection

- Codes are **8 characters** by default (mixed-case = 62^8 = **218 trillion** combinations).
- After `max-claim-attempts` (default: 3) failed claims, the player is put on cooldown for `claim-cooldown-seconds` (default: 60 seconds).

### Code Expiry

- Set `code-expire-seconds` to automatically expire old unclaimed codes.
- Default is `0` (never expires).

### Invite Abuse Prevention

- **Minimum account age:** Discord accounts younger than `min-account-age-days` are rejected as fake invites.
- **Rejoin detection:** Users who have already been counted are rejected if they rejoin.
- **Bot privacy:** Keep your Discord bot **private** to prevent others from adding it to their servers and farming invite rewards.

---

## Message Formatting

### MiniMessage (Recommended)

The plugin uses Paper's **MiniMessage** format for all in-game messages:

```yaml
no-permission: "<red>[InvitesRewards]</red> <white>You do not have permission.</white>"
```

Supported tags: `<red>`, `<green>`, `<blue>`, `<yellow>`, `<white>`, `<gray>`, `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`, `<click:run_command:/cmd>`, `<hover:show_text:'text'>`, `<newline>`, and more.

See the [MiniMessage documentation](https://docs.adventure.kyori.net/minimessage/format.html) for the full reference.

### Legacy Color Codes (Backward Compatible)

The plugin also supports legacy `&`-color codes — these are auto-detected and converted:

```yaml
no-permission: "&c[InvitesRewards] &fYou do not have permission."
```

### Discord Messages

Discord DM messages use **Markdown** formatting (not MiniMessage):

```yaml
discord:
  success-invite: "🎉 **Invite Reward Earned!**\nThanks for inviting **<user>**!\n\nYour reward code: ` <code> `"
```

> **Note:** Do not use MiniMessage tags (`<green>`, etc.) in Discord messages — they will appear as raw text. Use Markdown instead (`**bold**`, `*italic*`, `` `code` `).

---

## Support

- **Bug Reports:** [GitHub Issues](https://github.com/notnawfas/InvitesRewards/issues)
- **Discord:** [discord.notnawfas.qzz.io](https://discord.notnawfas.qzz.io)

---

© Copyright 2026 NotNawfas. All rights reserved. Redistribution is strictly prohibited.
