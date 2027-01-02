---
sidebar_position: 4
---

# Commands

Every QuaBot command, grouped by module. `<option>` is required, `[option]` is optional.

:::tip
Commands can be switched off per server on the dashboard's **Commands** page, and limited to roles and channels. See [Who can use commands](./permissions.md#who-can-use-commands).
:::

## Setup

Quick setup from Discord: each command turns a module on with the essentials. Needs **Manage Server**. Everything else is on the dashboard.

| Command | Description |
| --- | --- |
| `/setup quick` | Set up welcome messages, logs, suggestions, staff and levels in one form. |
| `/setup dashboard` | Links to the dashboard, wiki and support server. |
| `/setup welcome <channel> [leave] [dm]` | Send a message when members join (and leave). |
| `/setup levels [channel]` | Turn on levels and level-up messages. |
| `/setup boost <channel> [role]` | Thank members who boost the server. |
| `/setup logs <channel>` | Log server events (deleted messages, joins, bans, ...) to a channel. |
| `/setup starboard <channel> [emoji] [stars]` | Repost messages that get enough reactions. |
| `/setup auto-roles <role> [bot-role]` | Give roles to new members automatically. |
| `/setup temp-voice [channel]` | Let members make their own voice channel by joining a channel. |

## Moderation

| Command | Description |
| --- | --- |
| `/antinuke check <member>` | See how close someone is to a limit, and what QuaBot could take away. |
| `/antinuke history` | See who was stopped lately. |
| `/antinuke pause [minutes]` | Stop counting for a while, for a big clean-up. |
| `/antinuke resume` | Start counting again. |
| `/antinuke status` | See if Antinuke works, and what is missing. |
| `/backup create [name]` | Make a server backup now. Premium. |
| `/backup delete <backup>` | Delete a backup. Premium. |
| `/backup info <backup>` | See what is in a backup, and what changed since. |
| `/backup list` | See the backups of this server. |
| `/backup restore <backup>` | See what changed since a backup, and pick what comes back. Premium. |
| `/ban <user> [reason] [duration] [delete_messages]` | Ban a user, also works for users that are not in the server. |
| `/ban-id <user_id> [reason] [duration] [delete_messages]` | Ban a user by their ID, for users that are not in the server. |
| `/cases archive <case>` | Archive a closed case (hidden from the user). |
| `/cases clear <user>` | Close and delete all cases of a user. |
| `/cases close <case> [reason]` | Close a case and end its punishment (unban, unmute, remove warning). |
| `/cases delete <case>` | Close and delete a case. It is no longer visible to anyone. |
| `/cases edit <case>` | Add or edit notes, files and proof messages on a case. |
| `/cases list [user] [moderator] [type] [state]` | List cases, filter by user, moderator, type and state. |
| `/cases view <case>` | View a case. |
| `/kick <user> [reason]` | Kick a member from the server. |
| `/lockdown channel [channel] [duration] [reason]` | Lock one channel. |
| `/lockdown end [lockdown]` | Unlock a channel, or end a server lockdown. |
| `/lockdown list` | Show the active lockdowns. |
| `/lockdown server [duration] [reason]` | Lock every public channel, except the ignored ones. |
| `/mute <user> [duration] [reason]` | Mute (timeout) a member. |
| `/purge <amount> [user] [contains] [bots]` | Delete recent messages in this channel. |
| `/raid check <member>` | See how suspicious an account looks. |
| `/raid end [false-alarm]` | End raid mode and let normal members in. |
| `/raid history` | See the last raids. |
| `/raid start` | Turn raid mode on yourself. |
| `/raid status` | See if raid protection works, and if there is a raid now. |
| `/report message` | Report a message (by link) to this server's staff. |
| `/report user <user>` | Report a member to this server's staff. |
| `/slowmode <delay> [channel]` | Set or remove slowmode in a channel. |
| `/softban <user> [reason] [delete_messages]` | Ban and immediately unban a member to delete their recent messages. |
| `/unban <user> [reason]` | Unban a user and close their open cases. |
| `/unmute <user> [reason]` | Unmute a member and close their mute cases. |
| `/unwarn <user> [case] [reason]` | Remove a warning from a member. |
| `/warn <user> [reason] [duration]` | Warn a member in the server. |

## Management

| Command | Description |
| --- | --- |
| `/channel clone [channel] [name]` | Create a copy of a channel with the same settings and permissions. |
| `/channel create <name> [type] [category] [private]` | Create a channel. |
| `/channel delete <channel>` | Delete a channel (asks for confirmation). |
| `/channel nsfw <enabled> [channel]` | Mark a channel as age-restricted or not. |
| `/channel rename <name> [channel]` | Rename a channel. |
| `/channel topic [topic] [channel]` | Set or clear the channel topic. |
| `/role add <user> <role>` | Add a role to a user. |
| `/role all <role> <action>` | Give a role to all members, or remove it from them. |
| `/role color <role> [color]` | Set the color of a role. Leave the color empty to pick one. |
| `/role create <name> [mentionable] [color]` | Create a role. |
| `/role list` | List all roles in the server. |
| `/role remove <user> <role>` | Remove a role from a user. |
| `/verification approve <user>` | Verify a member manually. |
| `/verification panel [channel]` | Send (or move) the verification panel. |
| `/verification reset <user>` | Remove a member's verification so they have to verify again. |
| `/verification stats` | Verification statistics for this server. |
| `/voice create <name> [category] [user_limit]` | Create a voice channel. |
| `/voice deafen <user> [deafen]` | Server deafen or undeafen a member. |
| `/voice delete <channel>` | Delete a voice channel. |
| `/voice kick <user>` | Disconnect a member from voice. |
| `/voice move <user> <channel>` | Move a member to another voice channel. |
| `/voice move-all <from> <to>` | Move everyone from one voice channel to another. |
| `/voice move-here <to>` | Move everyone in your current voice channel to another voice channel. |

## Auto Responder

You need the Manage Server permission. See [Auto Responder](./modules/auto-responder.md).

| Command | Description |
| --- | --- |
| `/autoresponder add <trigger> <reply> [match] [send-as]` | Add a responder. |
| `/autoresponder list` | See all responders and how often they were used. |
| `/autoresponder test <message>` | See which responders answer a message in this channel. |
| `/autoresponder toggle <responder>` | Turn a responder on or off. |
| `/autoresponder remove <responder>` | Remove a responder. |

## Temporary Voice Channels

For the voice channel you're in. See [Temporary Voice Channels](./modules/temp-voice.md).

| Command | Description |
| --- | --- |
| `/tempvoice panel` | Send the control panel again in your channel's chat. |
| `/tempvoice info` | See the owner and settings of the channel you are in. |
| `/tempvoice rename <name>` | Rename your channel. |
| `/tempvoice limit <members>` | Set how many members can join. |
| `/tempvoice status [text]` | Change the line under your channel name. |
| `/tempvoice lock` | Only let trusted members join. |
| `/tempvoice unlock` | Let everyone join again. |
| `/tempvoice hide` | Only show your channel to trusted members. |
| `/tempvoice show` | Show your channel to everyone again. |
| `/tempvoice trust <user>` | Always let a member see and join your channel. |
| `/tempvoice untrust <user>` | Stop trusting a member. |
| `/tempvoice block <user>` | Keep a member out of your channel. |
| `/tempvoice unblock <user>` | Let a blocked member in again. |
| `/tempvoice kick <user>` | Disconnect a member from your channel. |
| `/tempvoice waiting-room` | Open or close a waiting room for your channel. |
| `/tempvoice request <channel>` | Ask to join a locked channel. |
| `/tempvoice bitrate` | Change the audio quality of your channel. |
| `/tempvoice region` | Change the voice region of your channel. |
| `/tempvoice claim` | Take over a channel when its owner left. |
| `/tempvoice transfer <user>` | Give your channel to another member. |
| `/tempvoice delete` | Delete your channel. |
| `/tempvoice reset` | Forget the saved settings for your next channel. |
| `/tempvoice ban <user> [duration]` | Stop a member from making temp channels (staff only). |
| `/tempvoice unban <user>` | Let a member make temp channels again (staff only). |
| `/tempvoice list` | See all temp channels that are open (staff only). |

## Tickets

| Command | Description |
| --- | --- |
| `/ticket add <user>` | Add a user to a ticket. |
| `/ticket add-role <role>` | Add a role to a ticket (staff only). |
| `/ticket claim` | Claim a ticket. |
| `/ticket close` | Close a ticket. |
| `/ticket close-request` | Send a request to the ticket owner to close the ticket. |
| `/ticket create` | Create a ticket. |
| `/ticket delete` | Delete a ticket. |
| `/ticket escalate` | Escalate a ticket to another panel (staff only). |
| `/ticket feedback` | View ticket feedback statistics. |
| `/ticket form-answers [ticket]` | Get the answers to a ticket creation form (if available). |
| `/ticket info [ticket]` | Get information about a ticket. |
| `/ticket remove <user>` | Remove a user from a ticket. |
| `/ticket remove-role <role>` | Remove a role from a ticket (staff only). |
| `/ticket rename <name>` | Rename a ticket (staff only). |
| `/ticket reopen` | Reopen a ticket. |
| `/ticket setup` | Setup the tickets module. |
| `/ticket stats [ticket]` | Get various statistics about a ticket. |
| `/ticket topic <topic>` | Change the ticket topic. |
| `/ticket transcript [ticket]` | Generate a transcript of a ticket. |
| `/ticket transfer` | Transfer a ticket to another panel (staff only). |
| `/ticket unclaim` | Un-claim a ticket. |

## Applications

| Command | Description |
| --- | --- |
| `/applications answers [form-id] [user] [answer-id]` | View the answers of an application form that need to be reviewed. |
| `/applications approve <answer-id>` | Approve an application answer. |
| `/applications configure` | Configure an existing application form. |
| `/applications deny <answer-id>` | Deny an application answer. |
| `/applications list` | List all application forms. |
| `/applications statistics <form>` | View various statistics for an application form. |
| `/apply <application>` | Apply to an application form. |

## Suggestions

| Command | Description |
| --- | --- |
| `/suggestion approve [suggestion_id] [message_id] [message_link] [reason]` | Approve a suggestion. |
| `/suggestion blacklist-add <user> [reason]` | Add a user to the suggestion blacklist. |
| `/suggestion blacklist-remove <user> [reason]` | Remove a user from the suggestion blacklist. |
| `/suggestion create` | Create a suggestion |
| `/suggestion delete [suggestion_id] [message_id] [message_link] [reason]` | Delete a suggestion. |
| `/suggestion deny [suggestion_id] [message_id] [message_link] [reason]` | Deny a suggestion. |
| `/suggestion downvotes [suggestion_id] [message_id] [message_link]` | View all the downvotes for a suggestion (premium only). |
| `/suggestion queue` | Review the suggestion queue. |
| `/suggestion setup` | Setup the suggestions module. |
| `/suggestion upvotes [suggestion_id] [message_id] [message_link]` | View all the upvotes for a suggestion (premium only). |

## Giveaways

| Command | Description |
| --- | --- |
| `/giveaway create` | Create a giveaway. |
| `/giveaway delete <giveaway_id>` | Delete a giveaway. |
| `/giveaway edit <giveaway_id>` | Edit a giveaway. |
| `/giveaway end <giveaway_id>` | End a giveaway. |
| `/giveaway list` | List all giveaways in the server. |
| `/giveaway reroll <giveaway_id>` | Reroll a giveaway. |

## Levels

| Command | Description |
| --- | --- |
| `/leaderboard [period]` | View the levels leaderboard for this server. |
| `/level configure` | Easily configure and set up levels using our dashboard. |
| `/level reset <user>` | Reset a user's level progress. (Staff Only) |
| `/level set <user> <xp>` | Set a user's level progress. (Staff Only) |
| `/rank [user]` | View your or another member's XP & level progress. |

## Invite Tracker

| Command | Description |
| --- | --- |
| `/invite-leaderboard [period]` | View the all-time, monthly or weekly invite leaderboard. |
| `/invites [user]` | View your regular, left, fake and total invites. |
| `/inviter [user]` | See who invited a member. |

## Reaction roles

| Command | Description |
| --- | --- |
| `/reaction-roles create` | Create a reaction role. |
| `/reaction-roles list` | List all reaction roles. |
| `/reaction-roles setup` | Setup reaction roles. |

## Counting

| Command | Description |
| --- | --- |
| `/counting blacklist <user> <action>` | Blacklist a user from the counting system. |
| `/counting leaderboard` | View the counting leaderboard |
| `/counting set-channel [channel]` | Set the counting channel. |
| `/counting stats-server` | View the server's counting statistics. |
| `/counting stats-user [user]` | View a user's counting statistics. |

## AI

| Command | Description |
| --- | --- |
| `/ai ask <question>` | Ask the AI a question. |
| `/ai compliment [user]` | Compliment someone. |
| `/ai explain <topic>` | Explain something simply using AI. |
| `/ai instruction <instruction>` | Set the AI system instruction. |
| `/ai joke` | Tell a joke. |
| `/ai limit` | View the server's AI usage limits. |
| `/ai personality <preset>` | Set the AI personality. |
| `/ai roast [user]` | Roast someone. |
| `/ai tldr` | Summarize the last few messages in this channel. |
| `/ai toggle <enabled>` | Enable or disable the AI functionality for this server. (Admin only) |
| `/ai translate <text> <language>` | Translate text to another language using AI. |

## Info

| Command | Description |
| --- | --- |
| `/about` | Get information about QuaBot. |
| `/configure` | Configure QuaBot. |
| `/dashboard` | Get the link to the QuaBot dashboard. |
| `/help [module]` | Get information and support for QuaBot. |
| `/info bot` | Displays information about QuaBot. |
| `/info server` | Displays information about the server. |
| `/info user [user]` | Displays information about a user. |
| `/invite` | Invite QuaBot to your server. |
| `/premium` | Get information about QuaBot Premium. |
| `/support` | Get help and support for QuaBot. |
| `/vote` | Vote for QuaBot |

## Utility

| Command | Description |
| --- | --- |
| `/ascii <text> [font]` | Turn text into ASCII art. |
| `/avatar server` | Get the server's avatar. |
| `/avatar user [user]` | Get your or another user's avatar. |
| `/banner [user]` | Get a user's banner. |
| `/bug-report <description>` | Report a bug or issue to the developers. |
| `/members` | Get the server's member count. |
| `/report-quabot <type>` | Report a message or this server to the QuaBot team (abuse, scams, illegal content). |
| `/roll [sides] [rolls]` | Roll one or more dice. |
| `/weather <city> [units]` | Get the current weather for a city. |

## Fun

| Command | Description |
| --- | --- |
| `/8ball <question>` | Ask a question to the magic 8ball. |
| `/coinflip` | Flip a coin. |
| `/rps` | Play Rock Paper Scissors. |

## Right-click (context menu)

| Command | Description |
| --- | --- |
| **Moderate Message** | Right-click a message → Apps → Moderate Message |
| **Moderate User** | Right-click a user → Apps → Moderate User |
| **Report Message** | Right-click a message → Apps → Report Message |
| **Report User** | Right-click a user → Apps → Report User |
| **Report to QuaBot** | Right-click a message → Apps → Report to QuaBot |

_194 commands. Generated from the bot's command list._
