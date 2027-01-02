# Auto Responder

Answer messages with certain words automatically, for questions that keep coming back.

## Responders

A responder is a list of **triggers** (words or phrases) and what QuaBot does when one of them is in a message. Free servers get 10, [Premium](../premium.md) 50. A responder can have up to 25 triggers.

### How a trigger is found

| Option | What it does |
| --- | --- |
| **As its own word** | "hi" fits "oh hi there", but not "this". |
| **Anywhere** | "hi" also fits "this". |
| **The message is only the trigger** | Nothing else can be in the message. |
| **Starts with it** or **ends with it** | "!ip" fits "!ip please". |
| **Pattern** | `*` is any text: "how * join" fits "how do I join". The whole message has to fit, so put a `*` at the start and end to allow text around it. |

Capital letters don't matter, unless you turn on **Capital letters matter**.

### The answer

- **Reply**, **reply with a ping**, a **normal message**, a **DM**, or no answer at all.
- Written with the [message editor](../embed-builder.md), with embeds and buttons if you like.
- Add up to 10 answers, and QuaBot picks one at random each time.

Besides the [normal variables](../embed-builder.md#variables), you can use:

| Variable | What it shows |
| --- | --- |
| `{trigger}` | The trigger that was found. |
| `{channel}` | The channel of the message. |
| `{message.content}` | What the member wrote. |
| `{message.url}`, `{message.id}` | A link to the message, or its ID. |

The answer can ping the member, and the members and roles you put in it yourself. Text from the member's message never pings anyone.

### More options

- **Delete the member's message**: the answer is then a normal message, because there is nothing left to reply to.
- **React with** up to 5 emojis.
- **Give roles** or **remove roles**. QuaBot's role has to be above them. Anyone who can use the trigger gets these roles, so don't use it for staff roles.
- **Cooldown** per member, per channel or for the whole server.
- **How often it answers**: every time, or only sometimes. With "Sometimes", about 1 in 4 messages gets an answer. Nice for jokes.
- **Delete the answer** after a while.
- **Channels and roles** for this responder.

## Several responders at once

When more than one fits, only the first one in the list answers. Change the order with the arrows, or turn on **Let all of them answer** on the Settings tab.

## Good to know

- **Try a message** on the dashboard shows which responder answers, also before you save.
- QuaBot never answers bots or webhooks.
- At most 5 answers are given per channel in 10 seconds, whatever your settings are.
- Edited messages aren't answered.
- When Premium ends, your responders stay saved, but only the first 10 work.

## Commands

You need the Manage Server permission.

| Command | What it does |
| --- | --- |
| `/autoresponder add <trigger> <reply> [match] [send-as]` | Add a responder. Separate more triggers with a comma. |
| `/autoresponder list` | See all responders and how often they were used. |
| `/autoresponder test <message>` | See which responders answer in this channel, for you. |
| `/autoresponder toggle <responder>` | Turn a responder on or off. |
| `/autoresponder remove <responder>` | Remove a responder. |

## Permissions

QuaBot needs **View Channel** and **Send Messages**. For some options also **Embed Links**, **Add Reactions**, **Manage Roles** or **Manage Messages**.
