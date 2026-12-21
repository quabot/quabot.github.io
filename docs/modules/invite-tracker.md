# Invite Tracker

See who invited whom, how many of those people stay, and reward your best inviters with roles and leaderboard places.

QuaBot needs the **Manage Server** permission to see which invite someone used. Without it, joins can't be tracked. See [Permissions](../permissions.md).

## How invites are counted

Every time someone joins, QuaBot checks which invite link was used and who made it. Joins through your server's vanity link count as **Vanity link**, without an inviter.

Each inviter's invites are split up:

- **Regular**: people they invited who are still in the server and aren't fake. Rewards and leaderboards only count these.
- **Left**: people they invited who left again.
- **Fake**: accounts that look fake (see below).
- **Total**: everyone they invited.

Each person counts once per inviter, by their latest join. Someone who leaves and rejoins with the same invite doesn't count twice.

## Join message

Send a message in a channel when someone joins, saying who invited them. You can have it **deleted automatically** after a few seconds up to 7 days, or keep it.

The message supports the usual [variables](../embed-builder.md) for the member and server, plus:

| Variable | Shows |
| --- | --- |
| `{inviter}` | The inviter, as a mention |
| `{inviter.name}` / `{inviter.username}` | The inviter's name or username |
| `{inviter.id}` / `{inviter.avatar}` | The inviter's ID or avatar |
| `{inviter.invites}` | The inviter's regular invites |
| `{inviter.invites.total}` / `.left` / `.fake` | Total, left and fake invites |
| `{invite.code}` / `{invite.url}` | The invite code or link that was used |
| `{invite.uses}` | How often that invite has been used |
| `{invite.label}` | The name you gave the invite link (see [Invite links](#invite-links)) |
| `{user.account_age}` | How old the new member's account is |

Fake accounts don't get a join message.

## Fake accounts

Count young accounts as fake: pick a **minimum account age** from 1 to 365 days, and optionally count **accounts without an avatar** as fake too. Fake accounts are still let in, but they don't count as invites, don't get join messages or invite link roles, and can't earn their inviter rewards. You can also have QuaBot **kick** them.

## Wait for onboarding

If your server uses onboarding or membership screening, turn on **Wait until onboarding is done**. A join then only counts, gets its join message and gives rewards once the member finishes onboarding. People who leave halfway never count.

## Rewards

Give roles when someone reaches a number of regular invites, for example a role at 5 invites and another at 25. Choose whether reward roles **stack** (members keep all of them) or each new reward **replaces** the previous one. With **Take rewards back when invites drop**, members lose a reward when people they invited leave and they drop below it.

QuaBot's role must be above the reward roles. See [role position](../permissions.md#quabot-role-position).

## Invite links

Give your invite links a name, like *YouTube* or *Partner server*, to see where people come from. The name shows up in the logs, the statistics and in the join message with `{invite.label}`. You can also give roles to **everyone who joins with that link**. Add a link by its code (`abc123`) or the full `discord.gg` link.

## Leaderboards

There are three leaderboards: **all time**, **this month** (starts over on the 1st) and **this week** (starts over on Monday). Only regular invites count.

- `/invite-leaderboard [period]` shows a leaderboard.
- **Leaderboard messages**: up to 3 messages in a channel that always show a leaderboard. QuaBot edits them with the latest top 10, every 15 minutes up to once a day.
- **Leaderboard position roles**: give one or more roles to people at certain positions, for example a role for 1st place and another for 2nd and 3rd. Pick which leaderboard they're for: all time, this month or this week. The roles are updated once an hour, and anyone else who has them loses them.

## Blacklist

Blacklisted members, and anyone with a blacklisted role, don't earn rewards or leaderboard places. Their invites are still saved, so taking them off the blacklist brings their count back.

## Invite log

Pick a log channel to see invites being created and deleted, who joined with which invite (and whether the account was fake), and members leaving.

## Statistics

The **Overview** tab shows, for the last 7, 30 or 90 days, the last year or all time:

- how many people joined with an invite, how many are still here, left again or were fake, and the **retention** (how many of the joins that count are still here);
- joins per day next to fake accounts;
- every inviter and every invite link with joined, still here, left, fake and retention.

[Statistics → Invites](../statistics.md) shows the same numbers for any time range.

## Commands

| Command | What it does |
| --- | --- |
| `/invites [user]` | Show regular, left, fake and total invites, who invited them and the next reward. |
| `/inviter [user]` | Show who invited a member. |
| `/invite-leaderboard [period]` | Show the all-time, monthly or weekly invite leaderboard. |
