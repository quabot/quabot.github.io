# Levels

Reward active members with XP and levels, give roles as rewards, show custom rank cards, and keep a server leaderboard.

## Earning XP

Members earn XP for activity. Each source has its own cooldown and minimum and maximum XP:

- **Messages**: XP per message or per word, with an optional minimum word count and minimum attachment count;
- **Attachments**: extra XP per attachment or per message with attachments, on top of message XP;
- **Voice**: XP while in a voice channel with at least the minimum number of members, optionally not while muted or deafened;
- **Reactions**: XP to the member who reacts, the message author, or both;
- **Slash commands**: XP for using QuaBot commands.

Members who [voted for QuaBot](https://top.gg/bot/1410349992794787850/vote) in the last 12 hours earn 1.5× XP.

### Multipliers

Speed XP up or down with a **global multiplier**, and extra multipliers for **roles**, **channels**, **categories** and **days of the week**. When several apply, they either **stack** or only the **highest** counts.

### Formula

How much XP each level takes: **linear**, **exponential** or **constant**, with a **formula multiplier** and an optional **maximum level**.

## Rewards

Give and remove roles when members reach a level. Choose whether reward roles **stack** (members keep all of them) or each new reward **replaces** the previous one.

QuaBot's role must be above the reward roles. See [role position](../permissions.md#quabot-role-position).

## Level-up messages

- **Level up message**: a message in a channel when someone levels up, as a **message**, a **level card**, or a **message with a level card**.
- **Level up DM**: the same as a DM.
- **Level card**: design the card shown on level-up and with `/rank`.

Messages support [variables](../embed-builder.md) for the member, server and new level.

## Leaderboards

- `/leaderboard [period]` shows the **weekly**, **monthly** or **lifetime** leaderboard.
- **Leaderboard message**: a message in a channel that shows the leaderboard and updates every 15 minutes to 24 hours.
- **Web leaderboard**: a page at `quabot.net/leaderboard/your-name`, **public** or for **members only**, with your own vanity URL.
- **Leaderboard position roles**: give roles to the top members of a leaderboard, for example a role for the number 1.

## Other settings

- **Channels and roles**: where members can earn XP and who can.
- **Reset XP on leave**: remove a member's XP when they leave.
- **Card for rank command**: show the level card with `/rank`.

## Commands

| Command | What it does |
| --- | --- |
| `/rank [user]` | Show XP and level progress. |
| `/leaderboard [period]` | Show the leaderboard. |
| `/level set <user> <xp>` | Set a member's XP (staff only). |
| `/level reset <user>` | Reset a member's progress (staff only). |
| `/level configure` | Link to the levels settings. |
