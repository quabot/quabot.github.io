# Auto Clean Channels

Auto Clean keeps channels tidy by deleting messages automatically. It has two parts: **Auto Delete** removes each message some time after it's sent, and **Auto Purge** empties a whole channel on a schedule.

Free servers can have 3 channels of each, [Premium](../premium.md) 50.

## Auto delete messages

Delete messages in a channel after a delay, with filters. Add a channel and set:

- **Name** and **channel**;
- **Delete after**: how long after sending (up to 30 days; 0 deletes right away);
- **Only delete media**: only messages with images, videos or other media;
- **Delete messages from**: bots and humans, bots only, or humans only. From QuaBot itself, only answers to commands and buttons are deleted, so its panels stay;
- **Delete messages longer than / shorter than** a number of characters;
- **Bypass roles**: messages from members with any of these roles are never deleted.

Deletions are scheduled, so they still happen after a restart.

## Auto purge channels

Delete **all** messages in a channel every set interval, for example a daily-cleaned "bot commands" channel. For each channel you set:

- **Name**, **channel** and **interval**;
- an optional **message** QuaBot posts after each purge, such as the channel rules.

## Permissions

QuaBot needs **Manage Messages** and **Read Message History** in these channels.
