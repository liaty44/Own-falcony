# Falcony Discord Bot

## Render Web Service
- Build command: `pip install -r requirements.txt`
- Start command: `python main.py`
- Health check path: `/health`

## Environment variables
- `DISCORD_TOKEN`: Discord bot token.
- `OWNER_IDS`: Your Discord user ID(s), comma-separated.

The bot starts a small HTTP health endpoint on `0.0.0.0:$PORT` for Render and connects to Discord in the same process.

## Custom emojis in other servers
The bot must remain in the server that owns these custom emojis. In every server where you want them to render, give the bot role the **Use External Emojis** permission. If this permission or source-server access is missing, Discord may show the emoji markup as text.

Enable **Message Content Intent**, **Server Members Intent**, and **Presence Intent** in the Discord Developer Portal for the bot application. Invite the bot with the permissions needed by the moderation, invite tracking, and other modules you plan to use.

No database file or bot token is included. The SQLite database is created automatically on first start.
