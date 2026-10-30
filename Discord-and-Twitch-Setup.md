# Discord and Twitch Setup

The bot needs a Discord application and a Twitch application. Make both before you install.

## 1. Discord application

1. Open the [Developer Portal](https://discord.com/developers/applications), create an application with a bot, and copy the bot's token.
2. Recommended: on the same *Bot* page turn on **Server Members Intent** (under *Privileged Gateway Intents*).

With `UPDATE_NOTIFY=admins` (the default) the bot asks for the Server Members Intent to find server admins for [update notifications](Update-Notifications). If it is off, Discord refuses that connection; the bot then logs one warning and starts again without it, sending update notices to server owners only (`python Main.py --check` warns about it too). Set `UPDATE_NOTIFY=owner` to silence the warning.

### Invite the bot

Invite it with the `bot` and `applications.commands` scopes and these permissions:

- *View Channels*
- *Send Messages*
- *Embed Links*
- *Mention @everyone/@here/All Roles*
- *Manage Roles*

Without the `applications.commands` scope the slash commands do not show up; see [Troubleshooting](Troubleshooting) for the re-authorize link.

## 2. Twitch application

Register an app in the [Twitch dev console](https://dev.twitch.tv/console/apps) and copy its Client ID and secret.

## 3. Where the credentials go

| Credential | Setting |
| --- | --- |
| Discord bot token | `DISCORD_TOKEN` |
| Twitch Client ID | `TWITCH_APP_ID` |
| Twitch secret | `TWITCH_APP_SECRET` |

The [installers](Installation) ask for them and verify them. In a source checkout you put them in `.env` yourself (see [Files and Configuration](Files-and-Configuration#running-from-a-source-checkout)). `python Main.py --check` verifies them without starting the bot.

Next: [Installation](Installation).
