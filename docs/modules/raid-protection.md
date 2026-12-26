# Raid Protection

QuaBot looks at everyone who joins. When many suspicious accounts join at once, it tells your staff, and pauses invites until it's quiet if you want.

**QuaBot never bans or kicks accounts because of a raid.** Everything it does by itself can be undone. Only your staff can kick or ban, from the raid report.

Staff or bots that destroy your server from inside are stopped by [Antinuke](./antinuke.md).

## Setup

1. Turn on **Raid Protection** on the dashboard.
2. Pick an **alert channel** that only staff can see, and roles to ping.
3. It starts with only telling staff. When you trust the alerts, open **Protection** and pick **Protect the server**.

QuaBot needs **Manage Server** to pause invites and DMs, **Manage Channels** and **Manage Roles** to lock channels, and **Timeout Members** for timeouts.

## Detection

It's a raid when enough members join in a short time **and** enough of them look suspicious. By default that's 10 joins in 60 seconds, half of them suspicious. When many normal accounts join, for example after a shoutout, staff only gets a message.

Pick **Relaxed**, **Normal** or **Strict**, or use your own numbers.

### Points

Every account gets points, up to 100. From 40 it's suspicious.

| What QuaBot sees | Points |
| --- | --- |
| Account is less than a day old | 40 |
| Account is less than a week old | 25 |
| Account is less than a month old | 10 |
| Name looks like others who just joined (`raider_01`, `R41der.17`) | 25 |
| Made around the same time as others who just joined | 20 |
| No avatar | 15 |
| Name looks generated: letters and then 4 or more numbers (`brightfox48213`), but not a birth year (`alex1998`) | 10 |

`/raid check` shows the score of a member. With [Premium](../premium.md) you can change the points.

A score is a guess: many normal members have a new account or no avatar. That's why one suspicious member is never a raid.

## Threat level

A score from 0 to 100 for how risky it is in your server right now. It's at the top of the dashboard page and in `/raid status`, always with the reasons.

| Score | Level |
| --- | --- |
| 0 to 24 | Low |
| 25 to 49 | Elevated |
| 50 to 74 | High |
| 75 to 100 | Critical |

| What counts | Points at most |
| --- | --- |
| There is a raid now | 60 |
| A raid in the last 3 days, fewer points the longer ago it was | 30 |
| More than one raid in the last 7 days | 10 |
| Suspicious accounts that joined in the last day | 25 |
| Many more punishments than normal in the last day | 20 |
| Many more joins than normal in the last day | 15 |
| Possible alts of banned members in the last day (Premium) | 10 |

False alarms don't count as a raid. "Normal" is your own average of the last 2 weeks. For joins, QuaBot needs a few days first.

It's updated every 10 minutes, and when a raid starts or ends. Staff gets a message in the alert channel when it gets high. You can change that to only critical, or turn it off, on the **Detection** tab. The threat level never does anything by itself. The highest score of every day is in the statistics.

## Protection

What QuaBot does until the raid is over. With **Only tell staff**, staff turns it on with **Protect now** on the alert, or with `/raid start`.

| Setting | What it does |
| --- | --- |
| **Pause invites** | Nobody can join. It ends by itself, also when QuaBot is offline. |
| **Pause DMs between members** | Raiders can't message your members. |
| **Hold welcome messages and auto roles** | Also holds join DMs, join logs, member milestones and invite tracking. |
| **Lock channels** | Locks channels like `/lockdown server`, with the settings of the [Lockdown](./lockdown.md) page. |
| **Suspicious members** | Nothing, a timeout, or a role. Only for members who joined during the raid, 300 at most. |
| **End after minutes without joins** | Then invites and channels open again. Raids shortly after each other keep it on longer, up to 4 times. |

Normal members who joined during the raid get their auto roles when it's over. They don't count as invites in the [Invite Tracker](./invite-tracker.md).

## The report

After the raid, the alert changes into a report with the number of joins, the invites that were used and what QuaBot did. Its buttons are for staff:

- **Show members**: everyone who joined, most suspicious first. You can also [moderate them](#moderate-members) there.
- **Ban suspicious...**: shows who will be banned and asks you to confirm. You need **Ban Members**. Staff, and members who got another role since they joined, are left out. 200 accounts at most each time.
- **Undo bans**: unbans everyone that was banned from this report.
- **Let everyone in**: takes away timeouts and gives everyone their auto roles.
- **False alarm**: while it's on. Does the same, and QuaBot doesn't look for raids for 30 minutes.

All raids are on the **Raids** tab of the dashboard for 90 days. Free servers see the last 5.

### Moderate members

Press **Show members** and pick one or more members in the menu, or use **Pick this page** for all 15 on the page. Then:

- **Timeout**, **Kick** and **Ban** work right away, with the reason "Joined during a raid."
- **•••** has the same three with a reason you write yourself. Your reason aliases work too.
- **Let in** takes away their timeout and gives them their auto roles.

Everyone who can use the moderation commands as staff can do this. A timeout is as long as the one you set on the **Protection** tab. Bans also delete their messages from the last hour. Everything is saved as a normal case on your name, with the same DMs and logs as the commands. Members who already left can still be banned, but that doesn't make a case. Staff, immune members and members with the same or a higher role than you are skipped.

A timeout you give here stays when the raid ends, unless you press **Let in**, **Let everyone in** or **False alarm**.

## Alt accounts

With [Premium](../premium.md), staff gets a message when a new member looks like someone who was banned: the same avatar, a similar name, or an account made right after the ban. It compares with the last 100 bans QuaBot knows about.

Discord doesn't give bots an IP address or email, so it's always a guess. QuaBot never does anything to the member.

## Join cooldown

Kicks members who left and join again within the time you set, so they can't leave and rejoin over and over. This used to be on the Welcome page. It works while Raid Protection or Welcome is on.

## Join guards

[Join guards](./automod.md#join-guards) can use the same score with the condition **Looks suspicious (score)**, also when there is no raid.

## Commands

| Command | What it does |
| --- | --- |
| `/raid status` | See if everything works, and if there is a raid now. |
| `/raid start` | Turn raid mode on yourself. |
| `/raid end [false-alarm]` | End raid mode. |
| `/raid history` | The last raids. |
| `/raid check <member>` | See how suspicious an account looks. |

## Statistics

**Statistics → Raid Protection** shows joins and suspicious joins per day, what made accounts suspicious and how the scores are spread. Free servers see 30 days, Premium servers 90.
