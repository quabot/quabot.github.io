---
sidebar_position: 7
---

# Permissions

QuaBot needs the right permissions, and its role in the right place, to work. Almost every "QuaBot doesn't do anything" question comes down to one of the sections on this page.

## Required permissions

The invite link asks for **Administrator** plus the permissions below. Administrator makes everything work, but you can leave it off and give QuaBot only what it needs.

| Permission | Used for |
| --- | --- |
| View Channels, Read Message History | Seeing messages for logs, auto moderation, levels, counting and the channel rules |
| Send Messages, Embed Links, Attach Files | Replies, logs, welcome cards, panels and transcripts |
| Manage Messages | Deleting messages: auto moderation, `/purge`, auto clean, channel rules, auto responder, proof messages |
| Add Reactions, Use External Emojis | Reaction roles, auto reactions, starboard, counting, suggestions |
| Manage Roles | Giving and removing roles: auto roles, reaction roles, auto responder, level and invite rewards, role links, verification, mute role, and who can join temp channels |
| Manage Channels | Tickets, lockdown, raid protection, statistic channels, temp channels, `/channel`, `/slowmode` |
| Manage Server | Seeing which invite someone joined with, for the [Invite Tracker](./modules/invite-tracker.md) and invite statistics, and pausing invites during a [raid](./modules/raid-protection.md) |
| Kick Members, Ban Members, Moderate Members | Kicks, bans and mutes (timeouts) from moderation, auto moderation and join guards |
| View Audit Log | Showing who did something in [Logs](./modules/logs.md), and [cases for actions in Discord](./modules/moderation.md#actions-in-discord), and who deletes too much for [Antinuke](./modules/antinuke.md) |
| Manage Webhooks | Deleting webhooks that spam or were made during a nuke, with [Antinuke](./modules/antinuke.md) |
| Manage Threads, Create Public/Private Threads, Send Messages in Threads | Ticket staff threads, suggestion threads, application threads |
| Manage Nicknames, Change Nickname | QuaBot's nickname in your server |
| Connect, Move Members | [Temporary Voice Channels](./modules/temp-voice.md), the `/voice` commands |
| Set Voice Channel Status | The status of [temp channels](./modules/temp-voice.md) |
| Mute Members, Deafen Members | The `/voice` commands |
| Mention Everyone | Pinging roles in tickets, reports and appeals |

Channel permission overwrites can take permissions away in a single channel. If something works in one channel but not in another, check that channel's permissions for QuaBot's role.

## QuaBot role position

Discord only lets a bot manage roles and members **below** its own highest role. If QuaBot's role is too low:

- it can't give or remove roles that are above it (auto roles, reaction roles, level and invite rewards, leaderboard roles, verification);
- it can't kick, ban or mute members whose highest role is above it.

**Fix:** go to Server Settings → Roles and drag QuaBot's role above every role it should manage, and above the roles of members it should be able to moderate. The server owner can never be moderated by a bot.

## Who can use commands

QuaBot uses three layers. A command only works if all three allow it.

1. **Commands page** (dashboard → Commands): switch commands on or off for the whole server. A disabled command can't be used by anyone, admins included.
2. **Module permissions**: many modules have their own access settings, for example who can use each moderation command (Moderation → Commands), ticket staff roles, or giveaway managers.
3. **Discord's own settings** (Server Settings → Integrations → QuaBot): Discord can limit commands to roles and channels too.

### Staff roles

In **Settings → Advanced → Staff Roles** you pick the roles that count as staff in every module. Members with **Administrator** or **Manage Server** always count as staff. Staff:

- get staff access in every module (giveaways, suggestions, tickets, moderation);
- skip the allowed/blocked roles and channels below, and every module's own role and channel filters;
- are never acted on by auto moderation.

### Allowed and blocked roles and channels

Also in **Settings → Advanced**, you can limit where QuaBot's commands work and who can use them, for the whole server. Use this to keep commands out of your general chat, for example.
