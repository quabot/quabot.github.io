# Temp Voice

Members join a voice channel (the hub) and get their own. They manage it from a panel in the channel's chat, and it's deleted when everyone leaves.

## Setup

1. Turn on **Temp Voice** on the dashboard. The first hub is added for you.
2. Save. QuaBot makes a **Join to create** channel, or pick one of your own voice channels.
3. Join it in Discord to try it.

`/setup temp-voice` does the same from Discord.

QuaBot needs **View Channels**, **Connect**, **Move Members**, **Manage Channels** and **Manage Roles**, also in the category where the channels go.

## Hubs

Free servers can have 1 hub, [Premium](../premium.md) servers up to 10. Each hub has its own settings.

| Setting | What it does |
| --- | --- |
| **Channel to join** | The voice channel members join to get their own. |
| **Category for new channels** | Where the channels go. Default: the category of the channel to join. Discord allows 50 channels per category. |
| **Channel name** | The name of new channels, with [variables](#name-variables). |
| **User limit** | How many members can join. 0 is no limit. |
| **New channels are** | Open, locked (everyone sees it, only trusted members can join) or hidden (only trusted members see it). |
| **What owners can do** | The buttons on the panel, and the commands. |

Under **More options**:

| Setting | What it does |
| --- | --- |
| **When the owner leaves** | Others can claim the channel, it goes to who's there the longest, or it stays theirs. |
| **Can be claimed** | How long after the owner left. Default: 5 minutes. |
| **Delete empty channels** | Right away, or after a while. |
| **Cooldown** | How long a member waits before making another channel. |
| **Bitrate** | Lowered to what your server's boost level allows. |
| **Copy permissions from** | The category or the channel to join. This decides who can see and join new channels. |
| **Only these roles**, **Not these roles** | Who can make a channel. |
| **Staff roles** | Can see, join and manage every temp channel, on top of your server's [staff roles](../permissions.md#staff-roles). |

### Name variables

| Variable | Shows |
| --- | --- |
| `{user}` | The member's display name |
| `{user.username}` | The member's username |
| `{number}` | The lowest free number in this hub |
| `{server}` | The server's name |

## Managing a channel

The owner uses the panel in the channel's chat, or `/tempvoice` ([all commands](../commands.md#temp-voice)).

- **Lock** and **Hide** keep out everyone except trusted members and staff. People already inside can stay.
- **Trust** always lets members see and join. **Block** keeps them out, and disconnects them if they're inside.
- **Transfer** gives the channel to someone else in it. **Claim** takes over a channel after its owner left.
- Discord only allows 2 renames per 10 minutes for each channel.

Server staff can always see, join and manage temp channels, and can't be blocked or kicked. Members with Administrator can never be kept out of a channel.

## Channel names

Links and invites are never allowed in names. Add **blocked words** to refuse other names, also when a word is part of a longer one.

## Logs

Pick a **log channel** to see channels being made, renamed, claimed and deleted. Temp channels are left out of your server's [Logs](./logs.md), unless you turn off **Keep temp channels out of the server logs**.

## Good to know

- Bots don't count as members: a channel with only a music bot in it is deleted.
- If you turn the module off, channels that are open stay until everyone leaves.
- If you delete a hub's channel in Discord, QuaBot turns that hub off.
- Changing who can join a channel replaces permissions you set by hand on that temp channel.
- During a [lockdown](./lockdown.md) owners can't open their channel again.
