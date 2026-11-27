# Falcony Discord Bot — Render Web Service

## GitHub upload
Upload all files in this folder to the ROOT of your GitHub repository. Do not upload an old Falcon database.

## Render
Create a **Web Service** connected to this repository. The included `render.yaml` configures a Web Service and the built-in HTTP health endpoint uses Render's `$PORT`.

Build command: `pip install -r requirements.txt`

Start command: `python main.py`

Health check path: `/health`

## Environment variables
- `DISCORD_TOKEN`: your bot token
- `OWNER_IDS`: your Discord user ID (multiple IDs can be comma-separated)

Never commit your bot token. Enable the required Discord Developer Portal intents for Message Content, Server Members, and Presence if the bot features require them. Invite the bot with the permissions it needs.

The help dropdown options are text-only. The bot activity is **Playing V.R**. The previous bot support invite URL and hard-coded owner ID have been removed.
