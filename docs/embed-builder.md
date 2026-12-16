---
sidebar_position: 5
---

# Message Sender & message editor

The **Message Sender** sends announcements and custom messages as QuaBot, and you can edit or delete them later. Every message you can customize in QuaBot (welcome messages, ticket panels, level-up messages, DMs) uses the same **message editor**, so this page applies everywhere.

## Sending a message

1. Open **Message Sender** on the dashboard.
2. Give the message a **name** (only you see it) and pick a **channel**.
3. Build the message in the editor (below).
4. Optionally set **Send at a later time** to schedule it.
5. Send it.

Sent messages stay listed. Edit one and QuaBot updates the message in Discord; delete it to remove it from the channel too.

## The message editor

The editor has a live preview, and three tabs.

### Content

The plain text of the message, up to 2,000 characters. Discord markdown works (`**bold**`, `*italic*`, lists, links, headings).

### Embeds

Turn on **Include embed** to add one or more embeds below the text. An embed can have:

- a **title** (with an optional **title URL**), **description** and **color**;
- an **author** (name and icon) and a **footer** (text and icon), and a **timestamp**;
- a **thumbnail** (small image, top right) and a large **image**;
- **fields**: name and value pairs, shown next to each other when **Display field inline** is on.

### Components

Add buttons and select menus below the message, in rows of up to 5 buttons or 1 select menu. Components are created once on the dashboard's **Components** page and can be reused in any message.

## Components

On **Components** you build reusable buttons and select menus:

- **Buttons** have a label, an optional emoji and a style: blue (primary), grey (secondary), green (success), red (danger), or **link**, which opens a URL.
- **Select menus** can list your own options (with label, description and emoji) or let members pick users, roles, channels or both users and roles. You set a placeholder and how many choices members must and can pick.

Changing a component on the Components page changes it in every message that uses it.

## Variables

Variables are replaced when the message is sent, so one message works for everyone. The editor lists the variables you can use in each message. Common ones:

| Variable | Becomes |
| --- | --- |
| `{user}` | Mention of the member |
| `{user.username}` | Their username |
| `{user.displayName}` | Their display name |
| `{user.id}` | Their ID |
| `{user.avatar}` | Their avatar URL |
| `{user.createdAt}` | When their account was created |
| `{user.joinDate}` | When they joined the server |
| `{server}` | The server name |
| `{server.members}` | The member count |
| `{server.channels}` | The channel count |
| `{server.owner}` | Mention of the owner |
| `{server.icon_url}` | The server icon URL |
| `{color}` | Your server's QuaBot color |
| `{@user_id}`, `{@&role_id}`, `{#channel_id}` | Mention a user, role or channel by ID |

Modules add their own variables, such as `{level}` for level-up messages, `{reason}` and `{duration}` for punishments, or `{ticket.id}` for tickets. The editor shows them where they work.
