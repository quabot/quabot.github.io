# Logs

Logs record what happens in your server, from deleted messages to role and channel changes, including **who did it**. Each event can go to its own channel.

QuaBot reads Discord's audit log to see who did something, so give it the **View Audit Log** permission.

## What can be logged

| Group | Events |
| --- | --- |
| Messages | Deleted, edited and bulk-deleted messages |
| Members | Joins, leaves, nickname changes, role changes, bans and unbans |
| Channels | Created, changed and deleted channels |
| Threads | Created, changed and deleted threads |
| Roles | Created, changed and deleted roles |
| Emojis and stickers | Created, changed and deleted |
| Voice | Joining, leaving and moving between voice channels |
| Invites | Created and deleted invites |

Punishments, case changes and [auto moderation](./automod.md) actions are in the **Moderation** tab of the same page. They work separately: they keep working when server logs are off, and ignored roles and channel filters don't apply to them. The **Other modules** tab shows where the invite tracker, join guards, suggestions, tickets and verification log to, with a link to change it.

## Server log settings

### General

- **Verbosity**: **compact** logs show the essentials; **detailed** logs include everything (before and after values, IDs).
- **Ignored roles**: actions by members with these roles aren't logged.

### Channels and categories

Only log events that happen in certain channels and categories, or exclude some, for example your staff channels.

### Events

Switch each event on or off, and pick the channel it's logged in.
