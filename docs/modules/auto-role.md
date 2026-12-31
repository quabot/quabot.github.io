# Auto Roles

Give roles automatically: when members join, after they've been in the server for a while, when they wear your server tag, and back when they rejoin.

QuaBot's role must be above every role it gives. See [role position](../permissions.md#quabot-role-position).

## Join roles

Roles given when a member joins, with separate roles for **humans** and for **bots**.

- **Wait until onboarding is completed**: in community servers with onboarding, give the roles only after the member finishes it.

## Timed roles

Add or remove roles some time after a member joins, for example a "Member" role after 1 day. Each timed role has a **role**, **after** (how long after joining) and an **action** (add or remove). Optionally:

- **Send a DM** to the member when a timed role is given;
- **Send a message to a channel** when a timed role is given.

## Server tag roles

Give roles to members who wear your **server tag** (the tag shown next to their name). The roles are removed when they stop wearing it. Optionally send a DM or a channel message when the roles are given.

## Sticky roles

Restore roles when a member rejoins. Pick the **roles to stick**: members who leave with one of these roles get it back when they return. Pick none to give back every role they had. Useful for mute or "verified" roles.
