# Moderation

Warn, mute, kick and ban members, and keep everything as **cases**: a record with the reason, duration, proof, notes and files. Moderation rules can escalate punishments automatically, and every action can be logged and DM'd.

## Punishing members

| Command | What it does |
| --- | --- |
| `/warn <user> [reason] [duration]` | Warn a member. With a duration, the warning expires. |
| `/mute <user> [duration] [reason]` | Mute (timeout) a member. |
| `/kick <user> [reason]` | Kick a member. |
| `/softban <user> [reason] [delete_messages]` | Ban and immediately unban, to delete their recent messages. |
| `/ban <user> [reason] [duration] [delete_messages]` | Ban a member. With a duration, the ban ends automatically. |
| `/ban-id <user_id> [reason] [duration] [delete_messages]` | Ban someone who isn't in the server, by their ID. |
| `/unwarn`, `/unmute`, `/unban` | Remove the punishment and close the case. |

You can also right-click a member or a message → **Apps** → **Moderate User** or **Moderate Message**. Moderating a message saves it as proof on the case.

Reasons, durations and case IDs autocomplete as you type: recent reasons, your [reason aliases](#reason-aliases) and common durations show up as suggestions.

## Cases

Every punishment creates a case with an ID. A case is **open** while the punishment is active and **closed** when it ends or is lifted.

| Command | What it does |
| --- | --- |
| `/cases view <case>` | Show a case. |
| `/cases list [user] [moderator] [type] [state]` | List and filter cases. |
| `/cases edit <case>` | Add or edit notes, files and proof messages. |
| `/cases close <case> [reason]` | Close a case and end its punishment (unban, unmute, remove the warning). |
| `/cases archive <case>` | Hide a closed case from the member. |
| `/cases delete <case>` | Close and delete a case. Nobody can see it anymore. |
| `/cases clear <user>` | Close and delete all cases of a member. |

When a member is unbanned, their open ban cases close automatically. When someone rejoins after a kick or ban, those cases are closed too.

## Settings

The Moderation page has these tabs.

### Punish settings

- **Require a reason**: staff must give a reason for every punishment.
- **Always ask for confirmation**: staff confirm before a punishment is applied.
- **Ask when the member was punished recently**: staff confirm when the member already has a recent case, and you choose how long a case counts as recent.
- **Delete proof messages**: remove a message from the channel once it's saved on the case.
- **Mute role**: the role used for mutes if you mute with a role instead of Discord's timeout. Make sure the role can't talk in your channels.

### Actions in Discord

QuaBot can also create cases for bans, kicks and timeouts done **without** QuaBot, from Discord itself or another bot. These cases are logged, DM'd and count for moderation rules like any other case.

- Switch it on per action: **bans** (an unban closes the case), **kicks**, and **timeouts** (changing a timeout updates the case, removing it closes the case).
- **Ignore other bots** only creates cases for actions done by people.

QuaBot needs the **View Audit Log** permission for this.

### Notifications

- **DM members** when they're warned, muted, kicked, softbanned or banned, and when a punishment ends or is lifted. Choose whether the DM shows the staff member, reason and duration.
- **Custom DM messages** ([Premium](../premium.md)): replace QuaBot's DM with your own message. Variables like `{reason}` and `{duration}` work.
- **Channel message**: post a short message in the channel where the punishment happened, and optionally delete it after a while.
- **Staff logs**: log punishments and changes to cases in a staff channel. Choose what to log on the [Logs page](#logs).

### Moderation rules

Rules punish automatically when a member collects too many cases. For example: *mute for 1 hour when a member reaches 3 warns within 7 days*.

A rule reads as one sentence, and you change the parts inside it:

- when a member **reaches** a number of cases, or **gets every** so many of them;
- the **amount** and the **type of case** (warns, mutes, kicks, softbans or bans);
- cases **in the last** so many hours or days, or **in total**. Revoked cases never count;
- the **action**: warn, mute, kick, softban or ban, or give or remove roles, with a duration and reason where they apply.

With **Count cases by** you choose which cases count: made by staff (commands and right-click), by automod, or by manual actions in Discord.

Cases created by a rule never count towards rules themselves.

Every time a rule runs, it's logged. Free servers get 3 rules, [Premium](../premium.md) 25.

### Commands

Who can use each moderation command: pick allowed roles, and/or permissions such as Ban Members. [Staff roles](../permissions.md#staff-roles) always have access.

### Immunity and aliases

- **Immune to everything**: members with these roles can't be punished at all.
- **Immune to specific punishments**: protect roles from one kind of punishment only.

Administrators and the server owner are always immune.

#### Reason aliases

Shortcuts for reasons you use often. Typing the alias as the reason (for example `/warn reason: spam`) uses the full text you set.

### Logs

Log punishments and changes to cases (notes added, cases closed or deleted) in a staff channel. Switch it on under **Notifications**, and pick the events and channels on the dashboard's **Logs** page, in the **Moderation** tab. You can use a different channel per event.

## Appeals and reports

Punished members can appeal their case with [Appeals](./appeals.md). Members can report users and messages to staff with [Reports](./reports.md).
