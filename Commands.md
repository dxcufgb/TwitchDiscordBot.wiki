# Commands

| Who | Command | What it does |
| --- | --- | --- |
| Everyone | `/notify list` | Streams tracked in this server (🔔 = you get pinged) |
| Everyone | `/notify subscribe <channel>` / `/notify unsubscribe <channel>` | Turn pings for a stream on or off |
| Everyone | `/help` | Command overview |
| Managers | `/setup channel [channel]` · `/setup show` · `/setup clear` | Where live alerts are posted |
| Managers | `/stream add <channel>` · `/stream remove <channel> [delete_role]` · `/stream list` | Track Twitch channels. `add` creates a `TW-<name>-Role` role |
| Managers | `/filter add <channel> <text>` · `/filter clear <channel>` · `/filter list` | Only alert when the title contains the text (case-insensitive) |
| Bot owner | `/restart` | Exit so the service manager (or `--watch`) restarts the bot |

## Who counts as a manager

"Managers" means members with **Manage Server** by default. A server admin can change who may use each command under *Server Settings → Integrations → TwitchBot*.

## Pings

Each tracked stream has its own role, `TW-<name>-Role`, created by `/stream add`; the bot pings that role when the stream goes live. `/notify subscribe` and `/notify unsubscribe` turn those pings on or off for you, and `/notify list` marks the streams you get pinged for with 🔔.

## When commands appear

Slash commands can take up to an hour to appear after the first global sync. For instant updates while testing, set `DEV_GUILD_ID` in `.env` (see [Files and Configuration](Files-and-Configuration)). If they do not show up at all, see [Troubleshooting](Troubleshooting).
