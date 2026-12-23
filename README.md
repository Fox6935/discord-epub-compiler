# Discord EPUB Compiler

A single-guild Discord bot that archives EPUB attachments into SQLite, then lets users compile selected archived EPUBs into one clean, readable EPUB.

The bot imports EPUBs as messages arrive and during watched-channel backfills. Compile-time reads come from SQLite, not from Discord history or live attachment downloads.

## Features

- SQLite-backed archive for watched channels, watched categories, EPUB records, EPUB components, and import failures
- Single-guild operation configured by environment variable
- `/scan` commands for enabling or disabling channel/category watching
- Historical backfill with resumable scan cursors
- Startup catch-up for watched channels
- Live ingestion for new EPUB attachments in watched channels
- Interactive `/compile` selector with pagination and page jump buttons
- Compiles selected archived EPUBs in chronological reading order
- Automatically skips covers, TOCs, title pages, and non-chapter content
- Preserves referenced inline images, with an option to remove all images
- Administrator/configured-role delete and reorder flows
- Administrator settings modal for compile-action roles and archive-failure alert roles
- Batched in-channel archive-failure alerts with a 15-second per-channel debounce
- Verified SHA-256 checksums for retained EPUB components and archives
- Recovery of missing `.epub.bin` attachments and confirmation-gated channel rebuilds
- Soft delete support, including restore from the delete menu
- Reorder support using neighbor placement

## Requirements

- Python 3.11 or newer recommended
- A Discord bot token
- A Discord application invited to exactly the guild configured for this bot
- Bot permissions for watched channels:
  - View Channel
  - Read Message History
  - Send Messages
  - Attach Files
- Privileged Gateway Intents enabled in the Discord Developer Portal:
  - Message Content Intent
- Application command scope:
  - `applications.commands`

## Setup

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Create a `.env` file:

```env
DISCORD_TOKEN=your_token_here
DISCORD_GUILD_ID=your_discord_server_id
```

Optional environment variables:

```env
EPUB_ARCHIVE_DB=/compileSQL/epub_archive.sqlite3
```

Delete/reorder roles and archive-failure alert roles are configured with
`/compile action:settings`.

3. Run the bot:

```bash
python bot.py
```

## Commands

### `/scan`

Requires Discord Administrator.

- `channel_enable`: watch the current channel, retry its recorded archive failures,
  and start or resume historical backfill. Running it again while already enabled
  deliberately retries those failures again.
- `channel_disable`: stop watching the current channel
- `category_enable`: watch eligible text/news channels in the current category
- `category_disable`: stop category reconciliation; existing watched channels remain watched

### `/compile`

Available to regular users in archived channels.

- `/compile` No action: select archived EPUBs and compile them
- `/compile action:delete`: soft-delete active EPUBs or restore already deleted EPUBs
- `/compile action:reorder`: move one EPUB between adjacent neighbors
- `/compile action:settings`: open an Administrator-only modal for compile-action roles and
  archive-failure alert roles
Saved entries are preselected; deselecting them removes access or notifications.
Delete and reorder require Discord Administrator or one configured role.

### `/rescan`

Requires Discord Administrator. Choose an action in a text or announcement channel.

To recover missing `.epub.bin` files, select **This channel**, **This category**,
or **All watched channels**. Recovery reads the full history of watched channels
in that scope. Recovered files take their original positions by Discord message
and attachment order. Existing books keep their relative order, including manual
reordering. Recovery preserves soft deletions and scan positions. Only one
recovery runs at a time. The bot logs the totals and updates the private reply
if it is still available.

**Delete and rebuild this channel's archive** requires a watched channel and
a separate confirmation. Confirming permanently deletes that channel's archived
EPUBs, history, custom ordering, scan cursors, and import failures from SQLite,
then queues a full scan of Discord history. Discord messages and attachments
stay intact. Files no longer present in Discord cannot be recovered.

A rebuild cancels and restarts the current channel's historical scan. If another
channel is scanning, the rebuild waits in the queue.

### Archive failure notifications

After an EPUB fails to archive, the configured roles are mentioned in that channel
after 15 seconds of quiet time. Additional failures reset the delay. Finishing a
channel scan flushes its pending failures immediately. Messages are formatted as:

```text
@FirstRole @SecondRole 
Archive Failed: https://discord.com/channels/GuildId/ChannelId/MessageId
  • Filename1.epub
  • Filename2.epub
```

Failures are grouped by their source Discord message, so the jump link appears once followed by every failed EPUB attachment from that message.

Long batches are split to respect Discord's 2,000-character message limit, with the
role mentions repeated in each message. An unresolved failure is marked notified
only after its channel message is sent successfully.

Recorded failures are not automatically retried at bot startup. Use
`/scan action:channel_enable` in a channel to retry them deliberately. Failure rows
are removed when Discord reports that their source message was deleted. A manual
retry also removes rows whose message or EPUB attachment no longer exists.

## Archive Files

By default the archive database is `/compileSQL/epub_archive.sqlite3`.

SQLite may also create:

- `epub_archive.sqlite3-wal`: write-ahead log for recent changes
- `epub_archive.sqlite3-shm`: shared-memory coordination file for WAL mode

Keep all three files together while the bot is running. They are normal SQLite sidecar files.

## Notes

- The bot is single-guild only. Set `DISCORD_GUILD_ID`.
- Compile-time source retrieval is DB-backed.
- Live ingestion depends on Message Content Intent so Discord includes attachment metadata in message events.
- Deleted EPUBs are soft-deleted and can be restored from `/compile action:delete`.
- Reorder is blocked until a channel's historical scan is complete.
- View Channel and Read Message History are required to archive a watched channel.
- Missing Send Messages or Attach Files is reported when watching/rescanning and at
  startup. Archiving may continue, but compilation delivery remains blocked.
- Stored EPUB content is verified using per-component SHA-256 hashes and an aggregate
  checksum over the retained archive components.

## License

MIT (c) 2026
