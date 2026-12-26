# courier1b

A Twitch chat bot I'm building for my own channel, [reshir0m](https://www.twitch.tv/reshir0m).
It moderates chat, handles messages held by AutoMod, and answers a few commands.
It's written in Python with [TwitchIO](https://twitchio.dev), and the blocklist lives in SQL Server.

AI/ML features are the long-term goal. Everything it does today is plain rules.

## What it does

**Moderation**
- Deletes a message and bans the sender if it contains a word from the blocklist
- Deletes links from anyone who isn't on the allowed list
- For messages held by AutoMod: denies them and bans the sender if they contain a blocked word, and leaves the rest for a human mod

**Commands**

| Command | Reply |
| --- | --- |
| `!comms` | Lists every command |
| `!youtube` | YouTube channel link |
| `!discord` | Discord invite |
| `!uptime` | How long the stream has been live (not connected to Twitch yet, so it always says offline) |

The bot skips the channel owner's messages, so test commands from another account.

## How it's organised

| File | Job |
| --- | --- |
| `bot/main.py` | Starts the bot |
| `bot/twitch.py` | Connects to Twitch and carries out decisions |
| `bot/rules.py` | Decides whether a message is allowed, deleted or banned |
| `bot/commands.py` | Chat commands and their replies |
| `bot/timers.py` | Logic for posting reminders in chat (not connected yet) |
| `bot/db.py` | Reads and adds blocked words |
| `sql/schema.sql` | Creates the blocklist table |

The rules only return a decision and never touch Twitch, so they can be tested without a live chat.

## Setup

You need Python 3, a SQL Server database, and a separate Twitch account for the bot.

1. Install the packages:

   ```
   git clone https://github.com/reshir0m/courier1b.git
   cd courier1b
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   On macOS or Linux, activate with `source .venv/bin/activate`.

2. Run `sql/schema.sql` in your database. It adds one test word, `badword1`.

3. Register an application in the [Twitch developer console](https://dev.twitch.tv/console) with the redirect URL `http://localhost:4343/oauth/callback`.

4. Create a file named `.env` in the project folder:

   ```
   TWITCH_CLIENT_ID=
   TWITCH_CLIENT_SECRET=
   BOT_ID=
   OWNER_ID=
   COURIER1B_DB=
   ```

   `BOT_ID` and `OWNER_ID` are the numeric Twitch user IDs of the bot and the channel owner.
   `COURIER1B_DB` is the SQL Server connection string.

5. In `bot/rules.py`, change `LINK_POSTERS` to the accounts allowed to post links. In `bot/commands.py`, change the YouTube and Discord links.

6. Make the bot account a moderator: type `/mod your_bot_name` in your chat.

7. Start the bot:

   ```
   python -m bot.main
   ```

8. The first time, authorize both accounts while the bot is running:
   - Signed in to Twitch as the **bot**, open
     `http://localhost:4343/oauth?scopes=user:read:chat%20user:write:chat%20user:bot%20moderator:manage:chat_messages%20moderator:manage:banned_users%20moderator:manage:automod`
   - Signed in as the **channel owner**, open
     `http://localhost:4343/oauth?scopes=channel:bot`

TwitchIO saves the sign-ins to `.tio.tokens.json` when the bot closes. Treat that file like a password and never commit it.

Bans are real. To try the bot without them, set `ENABLE_BANS = False` in `bot/twitch.py`; messages are still deleted.

## Tests

```
pytest
```

## Still to do

- Track when the stream goes live, so `!uptime` works
- Post the timed reminders
- AI/ML features

## License

[MIT](LICENSE)
