# Auto Moderation

Auto moderation stops spam, raids and unwanted content without staff having to watch every channel. It has four parts: **Advanced Auto Moderation** (message rules), **Discord Built-In** (follow-ups for Discord's own AutoMod), **Join Guards** and **Ghost Pings**. Every action is logged.

Staff never get acted on by auto moderation. That's admins, members with Manage Server, and your [staff roles](../permissions.md#staff-roles).

## Advanced Auto Moderation

Each rule watches for one kind of message and runs actions when a member crosses the limit.

### What it can detect

| Rule | Triggers on |
| --- | --- |
| Spam | Too many messages |
| Channel spam | Messages in too many channels |
| Mention spam | Too many mentions |
| Attachments | Too many files |
| Emojis | Too many emojis |
| Message lines | Messages with too many lines |
| Caps | Too many capital letters |
| Words | Blocked (or only allowed) words |
| Links | Links |
| Invites | Discord invites |
| Polls | Polls |

For each rule you set the condition: **more than** or **exactly** an amount, **within** a number of seconds, minutes or hours. Word rules can **ignore case** and match **whole words only** (so "ass" doesn't match "class"). Rules can skip short messages like "OK".

### Actions

A rule can run several actions, each optionally **delayed**:

- **Delete** the message that crossed the limit, or all messages that counted towards it;
- **Send a message** in the channel (optionally as a reply, and deleted after a few seconds);
- **Report** to a staff channel, pinging roles, with a reason for staff;
- **DM** the member;
- **Add reactions**;
- **Add**, **remove** or **set roles**;
- **Warn**, **mute** (timeout), **kick** or **ban**. These create [moderation cases](./moderation.md#cases).

Each rule can be limited to some channels and roles, or exclude them.

## Discord Built-In

Discord has its own AutoMod (Server Settings → AutoMod). When it blocks a member's messages, QuaBot can follow up. For each Discord AutoMod type (**mention spam**, **suspected spam**, **profanity** or your **custom** keyword rules) you add conditions, such as *more than 3 blocks within 10 minutes*, and the same actions as above, for example muting the member.

## Join guards

Join guards act on suspicious accounts the moment they join. A guard runs when a new member matches **all** of its conditions:

- the account is **younger** or **older** than a set age;
- the account has **no avatar**;
- the username looks **generated**;
- the name **contains** certain words;
- the member wears a certain **server tag**;
- the account is an **unverified app**;
- the account **looks suspicious**, with the [score](./raid-protection.md#points) of Raid Protection.

Actions: report, DM, add/remove/set roles, warn, mute, kick or ban. Every time a guard runs, it can be logged in a channel: turn on **Log join guards** and pick one.

A server's join guards can ban 10 accounts in 10 minutes together. After that, accounts get a timeout of 1 hour instead and staff is told, so a mistake can't empty your server.

Free servers get 2 join guards, [Premium](../premium.md) 10.

## Ghost pings

A ghost ping is when someone pings a member and then deletes the message (or edits the ping out). QuaBot catches them and tells the channel who pinged whom.

- **Within (seconds)**: only deletes and edits this soon after sending count.
- **Detect edited-out pings**, **include role pings**, **include @everyone and @here**.
- **Notice**: the message in the channel. Pinged members are mentioned so they know; roles and @everyone are never pinged again. Optionally delete the notice after a few seconds.
- **Ignored**: roles and channels where ghost pings aren't detected.

Detections are logged like other automod actions.

## Permissions

QuaBot needs **Manage Messages** to delete messages, **Moderate Members**, **Kick Members** or **Ban Members** for those actions, and **Manage Roles** (with its role above the roles it gives) for role actions.
