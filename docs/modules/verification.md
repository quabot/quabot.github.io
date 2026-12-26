# Verification

Verification keeps bots and raiders out: new members have to verify before they get access to your server.

## How it works

1. New members can only see your verification channel. Set your channel permissions so unverified members can't see the rest of the server, usually by giving **verified** members the role that has access.
2. They verify with the panel in that channel (or the voice channel, see below).
3. QuaBot gives and removes the roles you chose.

## Setup

### Method

How new members prove they're human:

| Method | What members do |
| --- | --- |
| **Button** | Click the button. |
| **Captcha** | Click the button and type the code from an image. |
| **Question** | Click the button and answer your question. Set the **question** (up to 45 characters) and the **accepted answers** (not case sensitive). |
| **Voice channel** | Join the verification **voice channel**. Unverified members must be able to see and join it. |

### Roles

- **Give roles**: given when a member verifies.
- **Remove roles**: removed when they verify, for example an "Unverified" role given by [Auto Roles](./auto-role.md).
- **Remember verified members**: members who verified before are verified again automatically when they rejoin.

QuaBot's role must be above these roles. See [role position](../permissions.md#quabot-role-position).

### Verify channel

Pick a channel that new members can see and press **Send panel**. QuaBot posts the message with the verify button there. You can also use `/verification panel [channel]`.

- **Send again** posts a new panel and removes the old one.
- If you pick another channel, press **Move panel here**. Until then the panel stays in the old channel.

### Messages

- **Verify button**: the label, emoji and color (blurple, grey, green or red). The panel in Discord changes when you save.
- **Custom message** ([Premium](../premium.md)): replace the text of the panel with your own message. Everyone sees the same panel, so only server variables work here.
- **Panel for every new member**: send the panel again each time someone joins, with a mention.
  - **Remove it afterwards** deletes the message when the member verified or left.
  - **Use your own message** ([Premium](../premium.md)) supports variables for the member, like `{user}` and `{user.name}`.
  - It isn't sent during a [raid](./raid-protection.md), or to members who are verified automatically. Keep the normal panel posted too, for members who are already in your server.
- **DM new members**: tell new members in which channel they can verify.

### Security

- **Minimum account age**: stop brand new accounts from verifying. Accounts must be older than the age you set. To act on new accounts as soon as they join, without verification, use a [join guard](./automod.md#join-guards).
- **Attempts** (captcha and question): a **cooldown after a failed attempt**, optionally **doubled after every failure** (10s, 20s, 40s… up to 1 hour), and **kick after** a number of failed attempts (0 means never).
- **Kick unverified members** ([Premium](../premium.md)): kick members who don't verify in time.

### Logs

Log joins, verifications, failed attempts, members denied because their account is too new, and kicks, in a log channel.

## Commands

| Command | What it does |
| --- | --- |
| `/verification panel [channel]` | Send or move the verification panel. |
| `/verification approve <user>` | Verify a member manually. |
| `/verification reset <user>` | Remove a member's verification so they have to verify again. |
| `/verification stats` | Verification statistics for the server. |
