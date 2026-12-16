# Channels

Give channels their own rule. The Channels page has one section per channel type; switch a type on and pick its channel. Messages that break the rule are removed.

## Channel types

| Type | Rule |
| --- | --- |
| **Last letter channel** | One word per message, starting with the last letter of the previous word: apple → elephant → tiger. Case and accents don't matter. |
| **Person below** | Every message has to start with "The person below…". |
| **Image channel** | Only images: uploads, or links to images and GIFs (Tenor, Giphy, Imgur). |
| **One word story** | Members write a story together, one word per message. |
| **Auto reaction channel** | QuaBot reacts to every message with your emojis, for votes or showcases. Nothing is removed. |
| **File channel** | Only messages with a file attached. |
| **Command channel** | Only commands. Normal messages are removed, so the channel stays clean for bot commands. |

Each type can be used for one channel, and a channel can only have one type.

## Options

| Option | For | What it does |
| --- | --- | --- |
| **Reactions** | Auto reaction | Up to 10 emojis, including your server's custom emojis. |
| **Allow text** | Image, File | Members can add a message to their image or file. |
| **Allow posting twice in a row** | Last letter, Person below, One word story | When off, members have to wait for someone else before posting again. |
| **Tell members why** | All except auto reaction | Reply with the reason when a message is removed. The reply disappears after a few seconds. |
| **Staff can post anything** | All except auto reaction | Staff roles and admins aren't affected by the rule. |
| **Bypass roles** | All except auto reaction | Members with any of these roles aren't affected by the rule. |

:::tip Testing
If you're an admin and **Staff can post anything** is on, the rule doesn't apply to you, so it looks like nothing happens. Test with another account, or switch it off while testing.
:::

## Permissions

QuaBot needs **Manage Messages** in these channels to remove messages, and **Add Reactions** for auto reaction channels. Without them, messages simply aren't removed or reacted to.
