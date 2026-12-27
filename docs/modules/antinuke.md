# Antinuke and server backups

Raids come from outside. A nuke comes from inside: a hacked admin, an angry moderator or a bot that deletes channels, bans everyone or makes hundreds of new ones. Antinuke stops them after a few actions, and brings back what they broke.

**QuaBot never kicks or bans members because of a limit.** It takes away their roles, and staff can give them back with one button.

## Setup

1. Drag QuaBot's role to the **top** of your roles. It can only stop people below it.
2. Turn on **Antinuke** on the dashboard. Only the server owner can do this.
3. Pick an **alert channel** that only staff can see.
4. Add bots that change a lot at once to **Without limits**, like bots with server templates.
5. It starts in **test mode**: you only get reports of what would have happened. After a few days without reports about normal work, pick **Protect**.

`/antinuke status` shows if something is missing. QuaBot needs **View Audit Log**, **Manage Roles**, **Manage Channels**, **Manage Webhooks**, **Ban Members** and **Kick Members**, and **Timeout Members** if you use timeouts.

## Limits

Every person and bot has their own count per minute and per hour. You can change all of them, or pick **Strict**, **Normal** or **Relaxed**.

| What counts | Per minute | Per hour |
| --- | --- | --- |
| Deleted channels and roles | 5 | 15 |
| Bans and kicks, with every member of a prune | 10 | 40 |
| Webhooks made, changed or deleted | 5 | 15 |
| New channels and roles | 10 | 40 |
| Renamed channels and roles | 10 | 40 |
| Deleted emojis and stickers | 15 | 50 |

- Deleting a few channels is fine. In **Protect** mode, someone gets a warning a bit before the limit per minute, at the third deleted channel.
- Deleting channels you made yourself in the last hour doesn't count, so ticket bots keep working.
- `/ban`, `/kick`, `/channel` and `/role` count for the person who used them, not for QuaBot.
- The owner never has limits. Up to 5 other members and bots can be left out too, 25 with [Premium](../premium.md). Keep this list short: if one of them is hacked, nothing stops it.
- With Premium you can give roles their own limits, like 50% for moderators.

Doing a big clean-up? Use `/antinuke pause` first.

## When someone reaches a limit

QuaBot takes away every role with a dangerous permission, and your staff roles. If they still go on, it takes away the rest too. A bot's own role can't be taken away, so QuaBot removes the dangerous permissions from it. You can also let it give a timeout.

Dangerous permissions are Administrator, Manage Server, Manage Roles, Manage Channels, Manage Webhooks, Manage Expressions, Ban Members and Kick Members.

The report in your alert channel shows what they did, and has two buttons:

- **Give roles back**: it was a mistake. They get everything back.
- **Undo**: bring back what they deleted and remove what they made.

With Premium, QuaBot can undo everything by itself.

### What can be undone

| What they did | Undo |
| --- | --- |
| Deleted a channel or category | Made again with its name, place, settings and permissions. **The messages are gone.** |
| Deleted a role | Made again with its permissions, place and channel permissions. Members get it back, as far as QuaBot knows who had it. |
| Renamed something | Gets its old name. |
| Banned members | Unbanned. They have to join again themselves. |
| Made channels, roles or webhooks | Deleted. |
| Kicked members, or deleted emojis, stickers or webhooks | Can't be undone. |

Channels and roles that are made again get a new ID in Discord. QuaBot updates its own settings, like your log channels and level roles. Other bots don't know the new ones.

## Extra checks

| Check | What it can do |
| --- | --- |
| **New bots** | Tell staff, or kick bots that weren't added by the owner or a trusted member. |
| **Dangerous permissions** | Tell staff when a role gets one, or take it back. |
| **Webhook spam** | Tell staff, or delete a webhook that sends 15 messages in 10 seconds or pings everyone 3 times in a minute. |
| **Custom invite link** | Tell staff when it changes. |

They all start with telling staff.

## Who can change it

Everyone with Manage Server can open the dashboard, also a hacked admin. That's why only the **server owner** can change Antinuke. The owner can pick one role that may do it too.

Members with that role still have limits. Only the owner can give the role to someone: when anyone else does, QuaBot takes it away again. The owner gets a DM when someone turns Antinuke off, puts it in test mode, pauses it or adds a trusted member. Other staff can look at the settings and reports.

## Server backups

QuaBot saves your server every day while Antinuke is on. When your server was just nuked it skips that day, so the good backup stays.

| In a backup | Not in a backup |
| --- | --- |
| Channels and categories, with their settings and permissions | Messages, threads and pins |
| Roles with their permissions, and the order of everything | Which members are in the server |
| Server name, verification level, content filter, notifications, system and AFK channel | Server icon, emojis, stickers and webhooks |
| | Tickets and temporary voice channels |

| | Free | Premium |
| --- | --- | --- |
| Daily backups | Latest one, used to undo a nuke | Last 14 |
| Make one yourself | ❌ | 10 |
| Restore when you want | ❌ | ✅ |

### Restore a backup

With Premium, the owner and the Antinuke role can use `/backup restore`. You first see what is different, and pick what comes back: missing roles, missing channels, changed roles, changed channels, the order and the server settings.

**A restore never deletes anything.** Channels and roles you made after the backup stay. QuaBot also makes a backup of how it was right before, so you can go back.

Giving roles back to many members can take a few minutes. QuaBot can't change roles above its own.

After QuaBot leaves your server, backups are kept for 30 days.

## Commands

| Command | What it does |
| --- | --- |
| `/antinuke status` | See if it works, and what is missing. |
| `/antinuke pause [minutes]` | Stop counting for a while, 15 minutes by default and 2 hours at most. |
| `/antinuke resume` | Start counting again. |
| `/antinuke check <member>` | See how close someone is to a limit, and what QuaBot could take away. |
| `/antinuke history` | See who was stopped lately. |
| `/backup list` | See the backups of your server. |
| `/backup info <backup>` | See the channels, roles and settings in a backup, and what changed since. |
| `/backup create [name]` | Make a backup now. Premium. |
| `/backup restore <backup>` | See what changed since a backup, and pick what comes back. Premium. |
| `/backup delete <backup>` | Delete a backup. Premium. |

## Reports and statistics

The **Reports** tab shows everyone who reached a limit in the last 90 days. Free servers see the last 5. **Statistics → Antinuke** shows what staff and bots changed per day, for 30 days, or 90 with Premium.
