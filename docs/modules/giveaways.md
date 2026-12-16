# Giveaways

Host giveaways with requirements, bonus entries, multiple winners and rerolls.

## Creating a giveaway

1. Run `/giveaway create`.
2. Fill in the **prize**, an optional **description**, the **number of winners** (1 to 99), the **host** and the **duration** (for example `3h`, `1w` or `30d`).
3. Adjust the giveaway before starting it: the **channel**, **required roles**, a **minimum account age** or **level**, **bonus entries** per role, **reward roles** for the winners, and the **maximum entries**.
4. Preview it and start it.

Members enter with the button on the giveaway message. Running giveaways keep working through restarts.

## Commands

| Command | What it does |
| --- | --- |
| `/giveaway create` | Create a giveaway. |
| `/giveaway list` | Active giveaways. |
| `/giveaway edit <giveaway_id>` | Change a giveaway. |
| `/giveaway end <giveaway_id>` | End it now and pick the winners. |
| `/giveaway reroll <giveaway_id>` | Pick new winners. |
| `/giveaway delete <giveaway_id>` | Delete it. |

## Settings

- **Manager roles**: who can create and manage giveaways. [Staff](../permissions.md#staff-roles) always can.
- **Blacklisted roles**: members with these roles can't enter.
- **Message settings**: the **color**, **thumbnail** and **image** of giveaway messages.
- **DM on win**: DM winners, with your own **DM message**.
