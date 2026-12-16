# Lockdown

Lockdown locks one channel or your whole server in one command, for example during a raid, and restores everything exactly as it was when you unlock.

## Commands

| Command | What it does |
| --- | --- |
| `/lockdown channel [channel] [duration] [reason]` | Lock one channel. |
| `/lockdown server [duration] [reason]` | Lock every public channel, except the ignored ones. |
| `/lockdown end [lockdown]` | Unlock a channel, or end a server lockdown. |
| `/lockdown list` | Show the active lockdowns. |
| `/slowmode <delay> [channel]` | Set or remove slowmode in a channel. |

With a duration, the lockdown ends by itself.

## Settings

### What gets locked

- **Block**: what members can't do while locked: sending messages, creating threads, adding reactions, and joining and speaking in voice.
- **Lock voice channels in a server lockdown**.

Staff (Administrator, Manage Server, Manage Channels or Manage Messages) always keep access. When a lockdown ends, permissions are restored exactly as they were before.

### Ignored

- **Roles that keep access** during a lockdown.
- **Channels** and **categories** that `/lockdown server` never locks. Private channels are skipped automatically.

### Channel notices

Post a message in each channel when it's locked and when it's unlocked.

## Permissions

QuaBot needs **Manage Channels** to change channel permissions.
