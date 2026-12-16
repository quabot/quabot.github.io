# Reaction Roles

Let members pick their own roles, with reactions, buttons or select menus.

## Creating a reaction role

On the Reaction Roles page, create a new one and work through the sections.

### Type

- **Reaction**: members react to a message to get a role.
- **Button**: members click buttons.
- **Select menu**: members pick roles from a dropdown.
- **Reactions on an existing message**: add reactions to a message that's already in your server. Paste the **message link** to load it.

### Message

Pick the channel and build the message with the [message editor](../embed-builder.md), or select an existing message. For select menus, set the **placeholder** and the **minimum** and **maximum selections**.

### Roles

Add an option per role: the **role**, an **emoji**, and for buttons and select menus a **label** and **description**.

| Limit | Free | Premium |
| --- | --- | --- |
| Buttons per message | 5 | 25 |
| Select menu options per message | 15 | 25 |
| Reactions per message | 10 | 20 |

### Mode and limits

| Mode | Behavior |
| --- | --- |
| **Normal** | Members can get and remove roles freely. |
| **Add only** | Members can get roles, but can't remove them. |
| **Remove only** | Members can only remove roles. |
| **Reversed** (reactions only) | Reacting **removes** the role; removing the reaction gives it back. |

- **Max role limit**: the most roles a member can have from this reaction role. Leave empty for no limit.

### Permissions

**Required roles** (members need any or all of them, your choice) and **blocked roles**.

### Temporary

([Premium](../premium.md)) Remove the role again after a set time.

## Commands

| Command | What it does |
| --- | --- |
| `/reaction-roles create` | Create a reaction role. |
| `/reaction-roles list` | List all reaction roles. |
| `/reaction-roles setup` | Set up the module. |
