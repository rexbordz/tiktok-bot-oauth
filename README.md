# Local TikTok OAuth

1. Create an OAuth client in the Euler Stream dashboard and register `http://localhost:8765/oauth/callback` as its redirect URI.
2. Put the client ID and secret in the root `.env` as `EULERSTREAM_OAUTH_CLIENT_ID` and `EULERSTREAM_OAUTH_CLIENT_SECRET`. Keep `eulerstream.oauth.redirectUri` set to `http://localhost:8765/oauth/callback` in local `config.json`. The `.env` file is ignored by Git.
3. Start the bot, then open `http://localhost:8765/login` in a browser. A Streamer.bot action can open that URL with its Open URL action; no C# code is needed.
4. After successful authorization, restart the bot. The local service saves the access and refresh tokens in `config.json`.

The access token is refreshed when it is within five minutes of expiry. Refresh failure leaves OAuth credentials selected and requires a new login; the cookie session is not used as a fallback once OAuth tokens have been saved. Before the first successful OAuth login, the existing cookie settings remain available as the secondary method.

The local service binds to `127.0.0.1`. The browser must be on the same computer as the bot.
