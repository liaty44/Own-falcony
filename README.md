# Falcony Bot — Render Web Service

## Render settings
- Service type: Web Service
- Build command: `pip install -r requirements.txt`
- Start command: `python main.py`

## Environment variables
- `DISCORD_TOKEN`: Discord bot token
- `OWNER_IDS`: optional owner Discord user ID(s), if owner-only features are used

The app starts a small HTTP health endpoint on `$PORT` while the Discord bot connects.

The help dropdown keeps its existing category layout and order, except the “Premium utility” category is removed. Command entries use the supplied custom emoji. For that emoji to display in other servers, the bot needs access to the emoji's source server and the destination server must allow Use External Emojis.
