# Tickets

Tickets give members a private channel to talk with your staff. Members open one from a panel message or with `/ticket create`; staff can claim, transfer, close and reopen tickets, and save transcripts. Almost everything is customizable.

## Panels

Everything in Tickets is organized in **panels**. A panel is one kind of ticket, such as "Support" or "Billing", with its own staff, channels, messages and rules. Create panels on the Tickets page; free servers get 4 panels, [Premium](../premium.md) 25.

## Panel settings

### General

- **Panel name**: only used to recognize the panel, for example in logs and when transferring tickets.
- **Categories**: where open and closed ticket channels go.
- **Channel names**: names for open and closed ticket channels. Use `{username}` and `{id}` for the owner's name and user ID, `{ticket.topic}` for the topic and `{server.name}`.
- **Staff thread**: create a thread in every new ticket, for example for staff discussion. It can be **private** (staff only), and you can stop the ticket owner from talking in it.
- **Who can create tickets**: **allowed roles** (only members with one of these), **blocked roles**, and a **create cooldown** between tickets.
- **Allow /ticket create**: members can open tickets for this panel with the command.
- **Ticket owner roles**: give or remove roles from the owner when their ticket opens or closes.

### Panel message

The message members use to open tickets.

- **Panel channel**: where it's posted. Choose None to not post a panel; `/ticket create` still works if it's allowed.
- **Message**: what members see, built with the [message editor](../embed-builder.md). Saving updates the posted message.
- **Create method**:
  - **Button**: one button. It can show a popup to **ask for a topic**.
  - **Dropdown**: options members pick from. Each option has a label, description, emoji and the **topic** it sets. You set the placeholder and the minimum and maximum selections.
  - **Form**: questions members answer before the ticket is created (short answer, paragraph, yes/no, multiple choice or checkboxes). Answers can be **posted in the ticket**, and any question can be **used as the ticket topic**.

### Staff

- **Staff roles** can talk in and manage tickets; **observer roles** can only view them.
- **Only staff can delete tickets** and **only staff can add users**.
- **Staff ping**: ping roles when a ticket is created.
- **Ticket claiming**: staff claim a ticket to show they're handling it. Options: **allow overwriting claims**, **anyone can unclaim**, **rename on claim**, **move on claim** to a claimed-tickets category, and custom **claim** and **unclaim** messages.

### Messages

- The **start message** in every new ticket (can be **pinned**), and the messages for closing, reopening and deleting.
- **Two-step close** and **two-step delete**: ask for confirmation first.
- **Close requests**: staff ask the owner to close the ticket. It closes automatically if they don't respond within the time you set.
- **Ticket buttons**: customize the buttons on ticket messages (label, color, emoji) and who can use each: staff only, owner only, or certain roles.

### Notifications

- **DM events**: DM the ticket owner when their ticket is created, closed, reopened, deleted, claimed, unclaimed, escalated or transferred, when a transcript is made, or when they're added or removed. Each DM can be customized.
- **Ticket logs**: log ticket activity in a staff channel, per event, including users and roles being added or removed, renames, topic changes and close requests.
- **Transcripts**: a record of the conversation, sent to a **transcript channel**, and optionally **created automatically when a ticket closes**.

### Advanced

- **Transfer and escalate**: move a ticket to another panel. You choose what changes (category, channel name, permissions) and whether the new panel's start message and a transfer/escalation message are sent.
- **Auto close**: close tickets that have been inactive for a while.
- **Inactivity reminders**: remind the owner and staff when a ticket has been inactive.
- **Owner leaves the server**: close the ticket, delete it, or send a message in it.
- **Ticket limits**: maximum open and closed tickets per user and per panel, with roles that bypass the limits.

## Server-wide settings

- **Ticket blacklist**: members and roles that can't create tickets on any panel. Administrators are never blocked.
- **Ticket feedback**: let members rate their ticket (1 to 10, with a reason) when it's closed. It can be **anonymous**, can **require a reason**, and can be logged in a feedback channel. See the results with `/ticket feedback`.

## Commands

| Command | What it does |
| --- | --- |
| `/ticket create` | Open a ticket. |
| `/ticket close`, `/ticket reopen`, `/ticket delete` | Close, reopen or delete the ticket. |
| `/ticket close-request` | Ask the owner to close the ticket. |
| `/ticket claim`, `/ticket unclaim` | Claim or unclaim the ticket. |
| `/ticket add <user>`, `/ticket remove <user>` | Add or remove a member. |
| `/ticket add-role <role>`, `/ticket remove-role <role>` | Add or remove a role (staff only). |
| `/ticket rename <name>`, `/ticket topic <topic>` | Rename the ticket or change its topic. |
| `/ticket transfer`, `/ticket escalate` | Move the ticket to another panel (staff only). |
| `/ticket transcript [ticket]` | Create a transcript. |
| `/ticket info [ticket]`, `/ticket stats [ticket]` | Ticket details and statistics. |
| `/ticket form-answers [ticket]` | Show the answers to the panel's form. |
| `/ticket feedback` | Feedback statistics. |
| `/ticket setup` | Set up the module. |

## Permissions

QuaBot needs **Manage Channels** and access to the ticket categories to create ticket channels, **Manage Roles** for owner roles, and **Manage Threads** for staff threads.
