# Update Notifications

When the bot starts a newer version than before (after an automatic or a manual upgrade), it sends one DM to each server owner and administrator, listing the servers it applies to, with the release notes.

## Where the release notes come from

- From GitHub, when the [auto-updater](Automatic-Updates) installed it (left in `data/update-notice.json`).
- Otherwise from `CHANGES.md` in the release archive.
- Just the version and a link if neither is available.

## When it is sent

- Once per version. The bot records the last version that ran in `data/state.json`.
- The first start after installing only records the version.
- People with DMs closed are skipped.

## Who gets it

Set `UPDATE_NOTIFY` in `.env`:

| Value | Who gets the DM |
| --- | --- |
| `admins` (default) | server owners and administrators |
| `owner` | server owners only |
| `off` | nobody |

Finding administrators needs the *Server Members Intent*. When it is turned off in the Developer Portal, `admins` works like `owner` and the log says so once per start. See [Discord and Twitch Setup](Discord-and-Twitch-Setup).
