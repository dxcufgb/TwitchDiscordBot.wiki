# TwitchDiscordBot

A Discord bot that posts an alert, and pings a per-stream role, when the Twitch channels you track go live.

| | |
| --- | --- |
| **Runs on** | Linux (systemd service) or Windows (scheduled task) |
| **Needs** | a Discord application and a Twitch application |
| **Built on** | **discord.py 2.7** (slash commands) and **twitchAPI 4.5** (async Helix API) |
| **Python** | 3.10 or newer (the installers bring it if it is missing) |
| **Latest release** | [Releases](https://github.com/dxcufgb/TwitchDiscordBot/releases/latest) |

## Start here

1. [Discord and Twitch Setup](Discord-and-Twitch-Setup): create the two applications and copy their credentials.
2. [Installation](Installation): one command on Linux, a setup wizard on Windows.
3. In Discord, run `/setup channel` in the channel for live alerts, then `/stream add <twitch name>`.
4. [Commands](Commands): everything the bot can do, and who may use what.

## Keeping it running

- [Automatic Updates](Automatic-Updates): opt-in daily updates with checksum check and rollback.
- [Update Notifications](Update-Notifications): the DM server admins get after an update.
- [Files and Configuration](Files-and-Configuration): `.env`, the state file, the logs, and running from a source checkout.
- [Upgrading from 1.x](Upgrading-from-1.x)

## Help

See [Troubleshooting](Troubleshooting), then [open an issue](https://github.com/dxcufgb/TwitchDiscordBot/issues).
