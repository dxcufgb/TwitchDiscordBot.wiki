# Upgrading from 1.x

On first start without `data/state.json`, the bot imports:

- the old `Streams.json`/`streams.json` files;
- the `<server id>-Stream.json` files;
- the `STREAMS-CHANNEL-<server id>` entries in `.env`.

It reuses the existing `TW-…-Role` roles. The old files are left untouched.

To redo the import, delete `data/state.json`.

If an alert channel is missing after the upgrade (the 1.x bot could corrupt `.env`), run `/setup channel` again.

The old `!` commands are gone; use the [slash commands](Commands).
