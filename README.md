# Robbing Central Casino Bot

A minimal Discord bot for manually managing event tokens and displaying balances.

## Commands

### Everyone
- `/balance` — check your balance
- `/leaderboard` — show the top 25 balances

### Staff (Manage Server or Administrator)
- `/add user amount`
- `/deduct user amount`
- `/set user amount`
- `/table create game`
- `/table add table_id user`
- `/table remove table_id user`
- `/table view table_id`
- `/table close table_id`

A player's balance is created automatically the first time staff uses `/add`, `/deduct`, `/set`, or adds them to a table. New balances start at 0. Use `/add @user 50` to give the 50 starting tokens.

Table embeds refresh automatically when a table participant's balance changes.

## Run locally

1. Install Python 3.10 or newer.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a Discord application and bot in the Discord Developer Portal.
4. Copy the bot token.
5. Set `DISCORD_TOKEN` as an environment variable.
6. Run:
   ```bash
   python bot.py
   ```

Example Windows PowerShell:
```powershell
$env:DISCORD_TOKEN="YOUR_BOT_TOKEN"
python bot.py
```

## Railway

1. Create a Railway project and deploy this folder from GitHub.
2. Add the variable `DISCORD_TOKEN` with your bot token.
3. Add a Railway Volume mounted at `/data`.
4. Set `DATABASE_PATH=/data/casino.sqlite3`.
5. Deploy.

The bot needs the `applications.commands` and `bot` OAuth scopes. Give it permission to view channels, send messages, embed links, and read message history.

## Notes

- SQLite stores balances and tables across restarts, provided the database file is on persistent storage.
- Staff access is based on Discord's **Manage Server** or **Administrator** permission.
- `/deduct` will not allow a balance to go below zero.
- `/set` can set a balance to zero.
- This bot does not process bets, payments, or prize payouts. Staff manually updates balances.
