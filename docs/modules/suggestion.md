# Suggestions

Let members share ideas, vote on them, and approve or deny them as staff.

## Making suggestions

Members can suggest in three ways:

- `/suggestion create`;
- the button on a **panel message**;
- **message suggestions**: members just send a message in a channel and QuaBot turns it into a suggestion. Messages from staff can stay normal messages (**ignore staff messages**).

Each suggestion is posted in the suggestions channel with **upvote** and **downvote** buttons. Optionally, QuaBot creates a **thread** for discussion.

## Reviewing

Staff approve, deny or delete suggestions with `/suggestion approve`, `/suggestion deny` and `/suggestion delete`, using the suggestion ID, message ID or message link, with an optional reason.

### Queue

With the queue on, new suggestions need staff approval before members can vote on them, to filter out unwanted ones:

- **Virtual**: review with `/suggestion queue`;
- **Channel**: review in a staff channel.

Set a **max queue size**.

## Settings

- **Suggestions channel**, **message** and **vote buttons** (emoji and text).
- **Anonymous mode**: hide who made the suggestion, who responded as staff, both, or neither.
- **DMs**: tell members when their suggestion is approved, denied, deleted, passes or is removed from the queue, or when they're blacklisted.
- **Logs**: log created, updated, approved and deleted suggestions in a channel.
- **Staff roles** that can review suggestions.
- **Blacklist**: `/suggestion blacklist-add` and `/suggestion blacklist-remove` stop members from suggesting.

## Commands

| Command | What it does |
| --- | --- |
| `/suggestion create` | Make a suggestion. |
| `/suggestion approve`, `/suggestion deny`, `/suggestion delete` | Review a suggestion. |
| `/suggestion queue` | Review the queue. |
| `/suggestion upvotes`, `/suggestion downvotes` | See who voted ([Premium](../premium.md)). |
| `/suggestion blacklist-add <user>`, `/suggestion blacklist-remove <user>` | Block or unblock a member. |
| `/suggestion setup` | Set up the module. |
