---
sidebar_position: 8
---

# Common issues

Most problems come down to the same few causes. Work through the one that matches.

## QuaBot doesn't respond at all

- **Is the module switched on?** Every module has a switch at the top of its dashboard page, and it's off until you turn it on. Did you click **Save**?
- **Is the command switched off?** Check the dashboard's **Commands** page.
- **Is the channel blocked?** Settings → Advanced can limit QuaBot to some channels and roles.
- **Can QuaBot see the channel?** It needs View Channels, Read Message History and Send Messages there. Check the channel's own permissions, not only the role's.

## QuaBot can't give or remove a role

QuaBot's role has to be **above** the role it gives or removes. Drag it higher in Server Settings → Roles. See [QuaBot role position](./permissions.md#quabot-role-position). Also check that QuaBot has **Manage Roles**. Roles managed by an integration (other bots, boosters) can't be given by anyone.

## QuaBot can't kick, ban or mute someone

- QuaBot's highest role must be above the member's highest role.
- It needs **Kick Members**, **Ban Members** or **Moderate Members**.
- Nobody can punish the server owner. Administrators and immune roles can't be punished either (Moderation → Immune).

## Messages aren't deleted (auto moderation, channel rules, auto clean, purge)

QuaBot needs **Manage Messages** in that channel. Discord also can't bulk-delete messages older than 14 days, so `/purge` skips them.

## A rule doesn't work when I test it

Staff skip most rules. If you're an admin, have Manage Server or have a staff role, auto moderation and channel rules don't act on you. Test with an account without staff permissions, or turn off staff bypass for that rule while testing.

## Logs don't show who did something

Give QuaBot the **View Audit Log** permission. It reads Discord's audit log to see who deleted a message, banned someone or changed a role.

## The Invite Tracker doesn't know who invited someone

QuaBot needs **Manage Server** to see invite uses. Joins from before QuaBot had that permission, or while QuaBot was offline, can't be matched to an invite. Joins through the vanity link have no inviter. Someone who invited a member but is blacklisted still has their invites saved, they just don't earn rewards or leaderboard places.

## Welcome cards, statistic channels or tickets don't work

- **Welcome:** QuaBot needs Send Messages and Attach Files in the welcome channel.
- **Statistic channels:** Discord only lets bots rename a channel twice every 10 minutes, so channel names update with a delay.
- **Tickets:** QuaBot needs Manage Channels, and access to the ticket categories.

## The dashboard says "config not found" or won't save

Reload the page. If it keeps happening, the bot may be restarting: wait a minute and try again. If that doesn't help, report it in the support server with a screenshot.

## Still stuck?

Ask in the [support server](https://discord.quabot.net), or report a bug with `/bug-report`. Tell us the module, what you expected, what happened and a screenshot of the settings.
