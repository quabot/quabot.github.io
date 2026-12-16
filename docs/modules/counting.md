# Counting

Count as high as you can together, one number per message, with lives, checkpoints, leaderboards and rules against cheating.

## How it works

Members take turns counting in the counting channel. QuaBot reacts to correct counts. When someone gets it wrong, what happens depends on your fail settings.

Set the channel on the dashboard or with `/counting set-channel`.

## Rules

- **Math**: allow expressions like `2+2` instead of `4`, optionally **accepting rounded results** (`2.5` for `3`).
- **Numbers only**: messages must contain only the number, so nobody can chat in the channel.

## Lives

Lives let the count survive a mistake:

- **Shared**: the whole server shares a pool of lives;
- **Per-user**: each member has their own lives.

Set a **maximum**, and optionally gain a life at every checkpoint.

## Checkpoints

Save progress every set number of counts. The count can go back to the last checkpoint instead of to 0.

## When someone fails

When there are no lives left:

| Fail mode | What happens |
| --- | --- |
| **Reset** | The count goes back to 0. |
| **Checkpoint** | The count goes back to the last checkpoint. |
| **Continue** | The count stays; the mistake is just marked. |
| **Subtract amount** | A set number is taken off the count. |
| **Subtract percentage** | A percentage is taken off the count. |

**Fail roles**: give these roles to whoever got it wrong, for example to keep them out of the channel.

## Extras

- **Number emojis**: custom reactions for specific numbers.
- **Notifications**: a message when the last valid count is **deleted** or **edited**, so nobody can cheat by removing it.

## Commands

| Command | What it does |
| --- | --- |
| `/counting set-channel [channel]` | Set the counting channel. |
| `/counting leaderboard` | Top counters. |
| `/counting stats-server` | Server statistics. |
| `/counting stats-user [user]` | A member's statistics. |
| `/counting blacklist <user> <action>` | Block or unblock a member from counting. |
