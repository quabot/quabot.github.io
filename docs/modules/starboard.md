# Starboard

Show off the best messages in a dedicated channel once they get enough reactions.

## Starboards

You can have several starboards, each with its own emoji and channel. Free servers get 2, [Premium](../premium.md) 25. Each starboard has:

- **Name** and **emoji**: the reaction that counts as a star.
- **Starboard channel**: where starred messages are posted.
- **Required stars**: how many reactions a message needs.
- **Media only**: only post messages with images or other attachments.
- **Remove when stars drop**: remove the starboard post when the original drops below the required stars.
- **Auto-remove after** a set time.
- **Give users roles**: reward the author of a starred message with roles.
- **Channels and roles** that can use this starboard.
- **Custom message**: use a different message for this starboard instead of the general one.

## Starboard message

The message posted on the starboard, built with the [message editor](../embed-builder.md). Use `{stars}` for the star count and `{message.content}` and `{message.url}` for the original message.

## Channels and roles

Limit which channels and roles can use the starboard at all, across all starboards.
