# Applications

Build application forms, for staff applications, events or anything else. Members apply, staff review the answers and accept or deny them, and QuaBot can give roles to accepted members.

## Forms

A form is one application, such as "Staff application". Free servers get 3 forms with up to 10 questions each; [Premium](../premium.md) gets 10 forms with up to 100 questions.

### Questions

Each question has a type:

- **Short answer** and **paragraph**;
- **Multiple choice** (one answer) and **checkboxes** (several answers), with your own options;
- **Yes/No**;
- **File** upload ([Premium](../premium.md)).

Questions can be **required**. With Premium, text answers can be **checked**: text only, a number, an email address, a URL or a Discord invite.

### Settings

- **Enabled**, **name** and **description**.
- **Pending submissions channel**: where new applications go for review, with **notification roles** to ping. QuaBot can **create a thread** for each application for staff discussion.
- **Accepted** and **denied submissions channels**: where reviewed applications go.
- **Messages**: the **start** message, an optional **submit confirmation**, and the **submitted**, **accepted** and **denied** messages.
- **Required roles** and **blocked roles**: who can apply.
- **Roles on submit, accept and deny**: give or remove roles at each step.
- **Staff roles** and **staff permissions**: who can review applications.
- **Submission cooldown** and **max answers** per member.
- **When the member leaves**: delete or deny their pending application.
- **Max duration**: how long a member has between starting and submitting.
- **Block reapplying when approved**.
- **Allow submissions via the dashboard**.

## Panels

A panel is a message with a button or dropdown for each form you select, so members can apply with one click. Set the panel's **name**, **channel** and **message**, and pick the **forms** it shows. Free servers can have 5 panels, [Premium](../premium.md) 50.

## Commands

| Command | What it does |
| --- | --- |
| `/apply <application>` | Apply to a form. |
| `/applications list` | List all forms. |
| `/applications answers [form-id] [user] [answer-id]` | View answers that need review. |
| `/applications approve <answer-id>`, `/applications deny <answer-id>` | Accept or deny an application. |
| `/applications statistics <form>` | Statistics for a form. |
| `/applications configure` | Configure a form. |
