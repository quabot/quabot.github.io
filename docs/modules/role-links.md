# Role Links

Role links add or remove roles automatically when a member gets or loses other roles. For example: give everyone with the "Booster" role a "Supporter" role, or remove "Unverified" when someone gets "Member".

## Creating a link

Each link has:

- **Name**: to recognize it.
- **Conditions**: the **required roles**, where the member needs any or all of them, and **blocked roles** they must not have.
- **Actions**: **roles to add** and **roles to remove** when the conditions are met.
- **DM**: optionally DM the member when the link applies.
- **Channel message**: optionally post a message in a channel.

Free servers can have 10 links, [Premium](../premium.md) 100.

QuaBot's role must be above the roles it adds and removes. See [role position](../permissions.md#quabot-role-position).
