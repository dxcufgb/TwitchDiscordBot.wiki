# Troubleshooting

## Typing `/` shows no TwitchBot commands, and `/setup channel` is sent as plain text.

The bot wasn't authorized for slash commands in that server. This happens when it was invited with only the `bot` scope, for example by an old invite link. Re-authorize it; the bot stays in the server and keeps its settings:

1. Open `https://discord.com/oauth2/authorize?client_id=<APPLICATION ID>&scope=bot+applications.commands&permissions=268585984`. Your *Application ID* is under *General Information* in the Developer Portal. The bot also logs this exact link at startup, and `python Main.py --check` prints it.
2. Pick the server and click *Authorize*.
3. Restart Discord, or press Ctrl+R, so it reloads the command list.

The bot checks this at startup. When a server is missing the permission, it posts the link in that server once and logs a warning.

## After an update, Discord still shows the old commands.

The bot registers its commands at every start and retries after 10, 30 and 90 seconds when Discord can't be reached; the installers and the automatic updates also register them right after installing. Check `logs/bot.log` for "Registered N slash command(s)". Then:

- Restart Discord, or press Ctrl+R: the client keeps its command list until it reloads.
- Global commands can take up to an hour to reach every server. `DEV_GUILD_ID` registers them in one server instantly.
- When `DEV_GUILD_ID` is added, changed or removed, the bot empties the set it registered in the previous scope, so old commands don't show up next to the new ones.
- To register them by hand: `sudo -u twitchbot /opt/twitchdiscordbot/.venv/bin/python /opt/twitchdiscordbot/Main.py --sync-commands`, or `.venv\Scripts\python.exe Main.py --sync-commands` on Windows.

## Commands show up but say "This interaction failed".

The bot isn't running. Check the service and `logs/bot.log`.

## Update DMs only go to server owners

Finding administrators needs the **Server Members Intent**. When it is off, the bot logs a warning and sends update notices to server owners only. Turn it on in the Developer Portal, or set `UPDATE_NOTIFY=owner` to silence the warning. See [Update Notifications](Update-Notifications).

## An alert channel is missing after upgrading from 1.x

The 1.x bot could corrupt `.env`. Run `/setup channel` again. See [Upgrading from 1.x](Upgrading-from-1.x).
