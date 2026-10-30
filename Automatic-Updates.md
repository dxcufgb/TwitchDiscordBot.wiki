# Automatic Updates

**Automatic updates (opt-in).** The installers can set up a daily job that installs newer releases through the same upgrade path:

| System | Job |
| --- | --- |
| Linux | systemd timer, runs as root |
| Windows | scheduled task, runs as SYSTEM |

It verifies them against `SHA256SUMS.txt` and rolls back if the new version doesn't start.

## Turning it on

- Linux: `install.sh --auto-update` (while installing) or `--enable-auto-update` (on an existing install). `--no-auto-update` / `--disable-auto-update` turn it off.
- Windows: `install.cmd -AutoUpdate` / `-EnableAutoUpdate`, or the setup wizard's checkbox.

On Linux, `--check-update` only checks (exit 0 = up to date, 10 = newer release available, other = error) and `--update-now` installs the latest release now. See the [installer options](Installation#installer-options).

More detail is in [packaging/README.md](https://github.com/dxcufgb/TwitchDiscordBot/blob/main/packaging/README.md#automatic-updates).

## GitHub token

No GitHub token is needed: the repository is public. A token is optional, for a private fork; it is stored separately from `.env`, in `updater/github-token` (root / Administrators+SYSTEM only).

## After an update

The updater leaves the release notes in `data/update-notice.json` for the [update notification](Update-Notifications) DM; the bot deletes the file once read. The updater also registers the slash commands right after installing.

## Where the logic lives

The logic lives in `twitchbot/updater.py` (standard library only) with thin wrappers in `packaging/linux/auto-update.sh` and `packaging/windows/auto-update.ps1`.

You still need a Discord application and a Twitch application first; see [Discord and Twitch Setup](Discord-and-Twitch-Setup).
