# CLAUDE.md

## Project Overview

DeleteBot is a Discord bot built with Python and discord.py that allows users to delete messages in Discord channels. It supports deleting your own messages, other users' messages (with permissions), and scheduled/timer-based deletion.

## Tech Stack

- **Language**: Python 3.6+
- **Framework**: discord.py
- **Architecture**: Async event-driven (asyncio)

## Project Structure

```
main.py                        # Entry point - initializes Discord client
discordBotFunctions.py         # Discord event handlers (on_ready, on_message)
command_handler/
  command_handler.py           # Command parsing and routing
help_menu/
  help.py                      # Help menu output
helpers/main/
  keys/keys.py                 # API keys / bot token config
  utils/
    delete_process.py          # Core message deletion logic
    utils.py                   # Utility functions (time parsing)
    Time.py                    # Time model with validation
    messages.py                # Message constants
    Scheduler.py               # Scheduler placeholder
```

## Running the Bot

1. Set your Discord bot token in `helpers/main/keys/keys.py` (`CLIENT_KEY`)
2. Install dependencies: `pip install discord.py`
3. Run: `python main.py`

## Bot Commands

- `$delete {@yourself} {time}` - Delete your own messages from the past X time
- `$delete {@tag} {time}` - Delete tagged users' messages (requires manage_messages permission)
- `$delete timer {time}` - Start scheduled deletion at intervals
- `$delete timer stop` - Stop the scheduler
- `$delete help` - Show help menu
- Time format: `xdyhzm` (e.g., `1d2h30m` = 1 day, 2 hours, 30 minutes)

## Code Conventions

- snake_case for functions and variables, PascalCase for classes
- Async/await for all Discord API interactions
- Python `logging` module for application logging
- Modular organization: command handling, utilities, and helpers are separated
