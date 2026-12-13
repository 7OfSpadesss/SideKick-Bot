# SideKick-Bot
A discord utility bot, that can perform multiple commands without needing to be installed everywhere. (More commands will be added in future updates)

## Requirements
- Python 3.11+
- Discord Application, Bot Token & Owner User ID

## Setup
1. Clone the repo
2. Create and activate a venv
3. `pip install -r requirements.txt`
4. Copy `.env.example` to `.env` (your own file) and fill the contents
5. Run `python main.py`

## Configuration
- `TOKEN` - your bot token
- `OWNER_ID` - your discord user id (needed for `/reload`)
- `LOG_LEVEL` - logging level (`INFO` by default)
- `SYNC_ON_START` - sync the slash commands on startup (`true`/`false`)

## Install
The bot is user install only, so you don't need to add it to every server. Install it once on your account and use it in any server or dm.

## Commands
- `/ping` - gives the bot latency and uptime
- `/info [user]` - provides information about user (id, bot, creation date)
- `/avatar [user]` - shows the avatar of a user
- `/stats` - shows the bot cpu and ram usage
- `/zalgo <text> <intensity>` - makes text look glitchy and cursed (intensity 1-10)
- `/toss` - tosses a coin
- `/roll` - rolls a dice
- `/timestamp <style>` - gives the current time in discord timestamp format (`t`, `T`, `d`, `D`, `f`, `F`, `R`)
- `/base64 <value> <mode>` - encodes or decodes base64 (sends a txt file, only you can see it)
- `/reload <cog>` - reload the desired cog (owner only)

## Context Menu
- Right click any message -> Apps -> **Message Info** - shows the message id, sent/edited time, jump link, attachments and embed count

## Troubleshooting
- If any error don't hesitate to add it in `issues` section
