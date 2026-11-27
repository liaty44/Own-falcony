# Falcony Discord Bot

## Render deployment
1. Upload these files to a GitHub repository.
2. In Render, create a **Background Worker** from that repository (the included `render.yaml` configures this).
3. Add `DISCORD_TOKEN` as your bot token. Add `OWNER_IDS` as comma-separated Discord user IDs for bot owners.
4. Enable the required privileged intents (Message Content, Server Members, Presence) in the Discord Developer Portal.
5. Keep the bot in the server that contains the two custom emojis and grant **Use External Emojis** in other servers. The emoji source server must remain accessible to the bot.

This is a worker, so it does not need a web port. Do not deploy it as a web service just to expose a dummy port.

Bot activity is set to `Playing V.R`.
