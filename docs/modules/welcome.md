# Welcome & Goodbye

Greet new members, say goodbye to members who leave, and celebrate member milestones, with messages and welcome cards.

## Join messages

Send a message in a channel when someone joins.

- **Channel**: where it's posted.
- **Message type**: a **message**, a **welcome card**, or a **message with a welcome card**.
- **Message**: built with the [message editor](../embed-builder.md). Use `{user}` to mention the new member and `{server.members}` for the member count.

## Leave messages

The same for members who leave: a channel, a message, a **leave card**, or both.

## Join DM

Send the new member a DM when they join: a message, a card, or both.

## Welcome cards

The card builder designs the image QuaBot sends, with a live preview:

- **Background**: a color, a gradient or an image, with an optional overlay and border;
- **Texts**: the welcome text, the member's name and an extra line of custom text, each with its own color and weight;
- the member's **avatar**, square or rounded.

Join, leave and DM cards are designed separately.

## Member milestones

Celebrate member count milestones, for example 1,000 members, with a message in a channel.

## Join cooldown

This is on the [Raid Protection](./raid-protection.md#join-cooldown) page of the dashboard. Stop members from rejoining right after they left: members who rejoin within the cooldown are kicked. Optionally **send them a DM** explaining why.

## Permissions

QuaBot needs **Send Messages**, **Embed Links** and **Attach Files** in the welcome and leave channels, and **Kick Members** for the join cooldown.
