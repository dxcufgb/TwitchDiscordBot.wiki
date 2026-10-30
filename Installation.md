# Installation

You need the credentials from [Discord and Twitch Setup](Discord-and-Twitch-Setup) first. Installing from a release is recommended; to run the bot from a source checkout instead, see [Files and Configuration](Files-and-Configuration#running-from-a-source-checkout).

## Linux

```bash
curl -fsSL https://raw.githubusercontent.com/dxcufgb/install/main/install.sh | sudo bash -s twitchdiscordbot
```

Or download `twitchdiscordbot-linux.tar.gz` from the [latest release](https://github.com/dxcufgb/TwitchDiscordBot/releases/latest), then:

```bash
tar xzf twitchdiscordbot-linux.tar.gz
cd twitchdiscordbot-X.Y.Z
sudo ./install.sh
```

### Installer options

| Option | Meaning |
| --- | --- |
| (none) | install or upgrade in place, interactive (asks for what it needs) |
| `--yes`, `-y` | non-interactive: no questions; missing required settings → clear error |
| `--auto-update` / `--no-auto-update` | turn automatic updates on / off as part of this install (see [Automatic Updates](Automatic-Updates)) |
| `--enable-auto-update` / `--disable-auto-update` | turn them on / off on an existing install, nothing else |
| `--check-update` | only check: exit 0 = up to date, 10 = newer release available, other = error |
| `--update-now` | install the latest release now (same path as the daily updater) |
| `--uninstall` [`--purge`] | remove (keep / also delete settings and data) |
| `--help` | usage: these options first, then the ones specific to this repository |

Options for this bot: `--reconfigure` (enter new credentials), `--prefix DIR`, `--user NAME`, `--no-service`, `--skip-check`.

Unattended:

```bash
sudo DISCORD_TOKEN=… TWITCH_APP_ID=… TWITCH_APP_SECRET=… ./install.sh --yes
```

## Windows

Run `twitchdiscordbot-X.Y.Z-setup.exe` (or `twitchdiscordbot-setup.exe`, the same file) from the [Releases page](https://github.com/dxcufgb/TwitchDiscordBot/releases), a setup wizard that also adds an entry to *Apps & features* for uninstalling.

For scripted installs, use `twitchdiscordbot-X.Y.Z-windows.zip` and run `install.cmd`.

## What the installers do

The installer:

- installs Python 3.10+ if it's missing;
- installs the bot with its own virtual environment, under `/opt/twitchdiscordbot` or `C:\ProgramData\TwitchDiscordBot`;
- asks for the Discord and Twitch credentials and verifies them;
- registers the slash commands with Discord (`Main.py --sync-commands`), so an upgrade's new or changed commands show up right away, even with `--no-service` / `-NoService`;
- starts the bot as a boot-time service: a hardened systemd unit running as a `twitchbot` user, or a scheduled task running as *LOCAL SERVICE*.

Running a newer release's installer upgrades in place and keeps your settings and data. The `README.md` inside the archive covers reconfiguring and uninstalling.

The installers can also set up [automatic updates](Automatic-Updates).

## After installing

In Discord, run `/setup channel` in the channel for live alerts, then `/stream add <twitch name>`. See [Commands](Commands).
