# Statistic Channels

Statistic channels show live numbers in your channel list, like the member count, and update automatically. QuaBot creates the channels for you.

## Adding a channel

Add a channel and set:

- **Name**: only shown on the dashboard;
- **Channel type**: text, voice or category. Voice channels are the most common: they show at the top and nobody can type in them;
- **Channel name**: the text with variables, for example `👥 Members: {members.total}`. Pick a **preset** to start quickly;
- **Update frequency**: every 10, 20 or 30 minutes, or every 1, 3, 6, 12 or 24 hours.

Free servers can have 5 statistic channels, updated at most every 30 minutes. [Premium](../premium.md) allows 15 channels and updates every 10 minutes.

Discord only lets bots rename a channel twice every 10 minutes, so numbers are never fully live.

## Variables

| Variable | Shows |
| --- | --- |
| `{server.name}` | The server's name |
| `{members.total}` | All members |
| `{members.humans}` | Human members |
| `{members.bots}` | Bots |
| `{channels.total}` | All channels |
| `{channels.text}`, `{channels.voice}`, `{channels.thread}`, `{channels.category}` | Channels of that type |
| `{roles.total}` | All roles |
| `{roles.hoisted}`, `{roles.mentionable}` | Hoisted and mentionable roles |
| `{24h.messages}`, `{24h.deleted}`, `{24h.edited}` | Messages sent, deleted and edited in the last 24 hours |
| `{24h.joins}`, `{24h.leaves}`, `{24h.mentions}` | Joins, leaves and mentions in the last 24 hours |
| `{7d.…}`, `{30d.…}` | The same for the last 7 or 30 days (`{7d.banned}` counts bans in the last 7 days) |

## Permissions

QuaBot needs **Manage Channels** to create and rename the channels.
