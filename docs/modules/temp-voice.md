# Temporary Voice Channels

Members join a voice channel (the hub) and get their own. They manage it from a panel in the channel's chat, and it's deleted when everyone leaves.

## Setup

1. Turn on **Temporary Voice Channels** on the dashboard. The first hub is added for you.
2. Save. QuaBot makes a **Join to create** channel, or pick one of your own voice channels.
3. Join it in Discord to try it.

`/setup temp-voice` does the same from Discord.

QuaBot needs **View Channels**, **Connect**, **Move Members**, **Manage Channels** and **Manage Roles**, also in the category where the channels go.

## Hubs

Pick a preset to start from: standard, private, duo, trio or squad. Free servers can have 1 hub, [Premium](../premium.md) servers up to 10. Each hub has its own settings.

| Setting | What it does |
| --- | --- |
| **Channel to join** | The voice channel members join to get their own. |
| **Category for new channels** | Where the channels go. Default: the category of the channel to join. Discord allows 50 channels per category. |
| **Channel name** | The name of new channels, with [variables](#variables). |
| **User limit** | How many members can join. 0 is no limit. |
| **New channels are** | Open, locked (everyone sees it, only trusted members can join) or hidden (only trusted members see it). |
| **What owners can do** | The buttons on the panel, and the commands. |

Under **More options**:

| Setting | What it does |
| --- | --- |
| **Status** | The line under the channel name, with the same variables. |
| **Remember each member's settings** | See [saved settings](#saved-settings). |
| **Nobody talks in waiting rooms** | See [waiting rooms](#waiting-rooms-and-requests). |
| **When the owner leaves** | Others can claim the channel, it goes to who's there the longest, or it stays theirs. |
| **Can be claimed** | How long after the owner left. Default: 5 minutes. |
| **Delete empty channels** | Right away, or after a while. |
| **Cooldown** | How long a member waits before making another channel. It doubles for members who keep making new ones, up to 5 minutes. |
| **Bitrate** | Lowered to what your server's boost level allows. |
| **Copy permissions from** | The category or the channel to join. This decides who can see and join new channels. |
| **Second category** | Used when the first one is full. |
| **Send a message in new channels** | Your own message above the control panel. |
| **Only these roles**, **Not these roles** | Who can make a channel. |
| **Staff roles** | Can see, join and manage every temp channel, on top of your server's [staff roles](../permissions.md#staff-roles). |

### Variables

| Variable | Shows |
| --- | --- |
| `{user}` | The member's display name |
| `{user.username}` | The member's username |
| `{number}` | The lowest free number in this hub |
| `{hub}` | The name of the channel they joined |
| `{server}` | The server's name |

## Managing a channel

The owner uses the panel in the channel's chat, or `/tempvoice` ([all commands](../commands.md#temporary-voice-channels)). Waiting room, bitrate, region, transfer and delete are behind the **•••** button.

- **Lock** and **Hide** keep out everyone except trusted members and staff. People already inside can stay.
- **Trust** always lets members see and join. **Block** keeps them out, and disconnects them if they're inside.
- **Status** changes the line under the channel name.
- **Transfer** gives the channel to someone else in it. **Claim** takes over a channel after its owner left.
- Discord only allows 2 renames per 10 minutes for each channel.

Server staff can always see and join temp channels, and can't be blocked or kicked. In someone else's channel they can use every control, in their own channel only the ones that are turned on. Members with Administrator can never be kept out of a channel.

## Waiting rooms and requests

With **Waiting room** the owner opens a second voice channel next to theirs. When someone joins it, the owner gets a message with **Accept**, **Decline** and **Block** in the channel's chat. Accepted members are moved in and can come back for as long as the channel exists. After a no, they can ask again in a minute.

Without a waiting room, members can ask to join a locked channel with `/tempvoice request`.

A waiting room takes up a channel in the category, and is deleted together with the channel.

## Saved settings

A member's next channel gets the name, status, limit, privacy, bitrate, region, and trusted and blocked members of their last one. Only what the owner changed counts, not what staff changed. Settings the hub doesn't let owners change aren't brought back.

`/tempvoice reset` clears what's saved.

## Join buttons

A message with buttons that bring members to a voice channel. Set it up on the **Join buttons** tab.

| Button | Goes to |
| --- | --- |
| **Empty channel** | A channel with nobody in it, or a hub when there is none |
| **Random channel** | Any channel with people in it, or an empty one when nobody is in voice |
| **Most members** | The fullest channel that still has room |
| **Trending** | The channel most people joined in the last 15 minutes, or else the one with the most members |

Full, locked and hidden channels are skipped, and so are the AFK channel and the channel you're already in. Testing on your own? Then only **Empty channel** and **Random channel** have somewhere to go. Discord only lets bots move members who are in voice already, so others get a link to click.

## Live channels and statistics

The **Live channels** tab shows every temp channel that's open, with its owner and members, and lets you delete it. **Statistics → Temporary Voice Channels** shows how many channels are made, how long they stay open, the busiest hours and the most used hub. It counts channels, not who was in them.

## Names and statuses

Links and invites are never allowed. Add **blocked words** to refuse other names, also when a word is part of a longer one. The words you block in [Auto Moderation](./automod.md) count too, unless you turn that off.

## Keeping it under control

- Set a **maximum** number of temp channels for the whole server.
- `/tempvoice ban` stops a member from making or claiming channels, for a while or until you use `/tempvoice unban`.
- `/tempvoice list` shows every temp channel, also hidden ones.
- Turn off **Give XP in temp channels** if members use them to farm [levels](./levels.md).

## Logs

Pick a **log channel** to see channels being made, renamed, claimed and deleted. Temp channels are left out of your server's [Logs](./logs.md), unless you turn off **Keep temp channels out of the server logs**.

## Good to know

- Bots don't count as members: a channel with only a music bot in it is deleted.
- If you turn the module off, channels that are open stay until everyone leaves.
- If you delete a hub's channel in Discord, QuaBot turns that hub off.
- Changing who can join a channel replaces permissions you set by hand on that temp channel.
- A hub can't use the voice channel members join to [verify](./verification.md).
- During a [lockdown](./lockdown.md) owners can't open their channel again.
