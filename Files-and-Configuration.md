# Files and Configuration

## Files

| Path | Contents |
| --- | --- |
| `.env` | Secrets and settings (see `.env.example`) |
| `data/state.json` | Alert channels, tracked streams, filters and roles per server, and the last bot version that ran (written atomically) |
| `data/update-notice.json` | Release notes left by the auto-updater for the update DM; deleted once read |
| `logs/bot.log` | Rotating log (5 × 2 MB) |
| `updater/github-token` | Optional, only with automatic updates: a GitHub token, not needed for this public repository (root / Administrators+SYSTEM only) |

## Settings in `.env`

| Setting | What |
| --- | --- |
| `DISCORD_TOKEN` | The Discord bot token ([setup](Discord-and-Twitch-Setup)) |
| `TWITCH_APP_ID` | The Twitch application's Client ID |
| `TWITCH_APP_SECRET` | The Twitch application's secret |
| `DEV_GUILD_ID` | Optional: register the slash commands in this one server, instantly, instead of globally (for testing) |
| `UPDATE_NOTIFY` | `admins` (default), `owner` or `off`; see [Update Notifications](Update-Notifications) |

`python Main.py --check` verifies the credentials without starting the bot.

## Running from a source checkout

1. Create the Discord and Twitch applications ([Discord and Twitch Setup](Discord-and-Twitch-Setup)).
2. Copy `.env.example` to `.env` and fill in `DISCORD_TOKEN`, `TWITCH_APP_ID` and `TWITCH_APP_SECRET`. `python Main.py --check` verifies them without starting the bot.
3. Start the bot. The start scripts create a `.venv` and install `requirements.txt` on first run:

   | OS | Run once | Keep restarting on crash |
   |---|---|---|
   | Linux / macOS | `./start-bot.sh` | `./start-bot.sh --watch` |
   | Windows | `start-bot.cmd` | `start-bot.cmd --watch` |

   You can call the scripts from any directory.
4. In Discord, run `/setup channel` in the alert channel, then `/stream add <twitch name>`.

Slash commands can take up to an hour to appear after the first global sync. For instant updates while testing, set `DEV_GUILD_ID` in `.env`.

### Start automatically at boot (source checkout)

**Linux (systemd)**

```bash
sudo ./scripts/install-service.sh            # install, enable and start
journalctl -u twitchdiscordbot -f            # follow logs
sudo ./scripts/install-service.sh --uninstall
```

**Windows (Task Scheduler)**, from an elevated PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-startup.ps1            # at boot
powershell -ExecutionPolicy Bypass -File .\scripts\install-startup.ps1 -AtLogon   # at logon (no admin needed)
powershell -ExecutionPolicy Bypass -File .\scripts\install-startup.ps1 -Uninstall
```
