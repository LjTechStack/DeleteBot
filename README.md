# DeleteBot

A Discord bot for bulk-deleting messages from channels based on time and user filters.

## Features

- **Delete your own messages** — Remove your messages posted within a specified timeframe
- **Delete other users' messages** — Remove messages from tagged users (requires `manage_messages` permission)
- **Scheduled deletion** — Automatically delete messages on a recurring interval
- **Custom time format** — Flexible time specification for precise control

## Commands

| Command | Description |
|---------|-------------|
| `$delete @yourself {time}` | Delete your own messages from the specified time period |
| `$delete @user1 @user2 {time}` | Delete tagged users' messages (requires `manage_messages`) |
| `$delete timer {time}` | Start a scheduled deletion at the specified interval |
| `$delete timer stop` | Stop the running deletion scheduler |
| `$delete help` | Display the help menu |

## Time Format

Time is specified as `xdyhzm` where:

| Unit | Key | Range |
|------|-----|-------|
| Days | `d` | 0–14 |
| Hours | `h` | 0–24 |
| Minutes | `m` | 0–60 |
| Seconds | `s` | 0–60 |

**Examples:**
- `1d2h30m` — 1 day, 2 hours, 30 minutes
- `6h` — 6 hours
- `30m` — 30 minutes

## Setup

1. Create a Discord bot and obtain a bot token from the [Discord Developer Portal](https://discord.com/developers/applications)
2. Add your bot token to `helpers/main/keys/keys.py`:
   ```python
   CLIENT_KEY = 'your-bot-token'
   ```
3. Install dependencies:
   ```bash
   pip install discord.py
   ```
4. Run the bot:
   ```bash
   python main.py
   ```

## Permissions

- Any user can delete their own messages
- Deleting other users' messages requires the `manage_messages` Discord permission
- The scheduled deletion timer requires `manage_messages` permission
