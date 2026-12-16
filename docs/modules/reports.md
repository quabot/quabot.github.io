# Reports

Reports let members report users and messages to your staff. Staff see the report in a private channel and can take action or ignore it, and the reporter can be told when it's handled.

## How members report

- `/report user <user>`: report a member.
- `/report message`: report a message by its link.
- Right-click a member or message → **Apps** → **Report User** or **Report Message**.

Members pick a reason, can add details and can attach up to 5 screenshots.

## Setup

### Reports

- **Report channel**: where reports are sent. Only staff should see it.
- **Ping roles**: pinged for every new report.

### Reasons

- **Predefined reasons**: shown as a dropdown. Free servers can have 5 reasons, [Premium](../premium.md) 24.
- **Allow a custom reason**: adds an "Other" option and a details field. Leave the predefined reasons empty to let members always type their own.
- **Allow screenshots**: members can upload up to 5 files with their report.

### Members

- **DM the reporter**: tell the member when staff handled their report, without details.
- **Blocked roles**: members with these roles can't send reports, for example to stop report spam.

## Handling a report

Each report shows who reported whom, the reason, the message (for message reports) and any screenshots. Staff can moderate the member straight from the report or ignore it.

:::info Reporting QuaBot abuse
To report a message or server to the **QuaBot team** (scams, abuse, illegal content), use `/report-quabot` or right-click a message → **Apps** → **Report to QuaBot**. Those reports go to us, not to the server's staff.
:::
