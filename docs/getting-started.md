---
sidebar_position: 3
---

# Getting started

This page takes you from inviting QuaBot to a working setup in a few minutes.

## 1. Invite QuaBot

1. Go to [quabot.net](https://quabot.net) and click **Invite**.
2. Pick your server and keep the permissions that are selected. QuaBot needs them to work; [Permissions](./permissions.md) explains each one.
3. Click **Authorize**.

You need the **Manage Server** permission in a server to add QuaBot to it. QuaBot posts a short welcome message in the server and DMs you links to the dashboard and support.

## 2. Open the dashboard

1. Go to [quabot.net/dashboard](https://quabot.net/dashboard) and log in with Discord.
2. Pick your server. You see servers where you're an admin or have Manage Server.

The dashboard is split into a sidebar with every module, grouped by category, and the page for the selected module. Changes aren't saved until you click **Save** in the bar at the bottom of the page. The dashboard works on phones too.

## 3. Check QuaBot's role

Drag QuaBot's role above the roles it should manage (Server Settings → Roles). QuaBot can't give, remove or moderate roles that are higher than its own. See [QuaBot role position](./permissions.md#quabot-role-position).

## 4. Set up the basics

Most servers start with these:

1. **[Settings](./permissions.md#staff-roles)**: add your **staff roles**. Staff get staff access in every module.
2. **[Moderation](./modules/moderation.md)**: choose a log channel and what members get DM'd when they're punished.
3. **[Logs](./modules/logs.md)**: pick which events to log and where.
4. **[Welcome & Goodbye](./modules/welcome.md)** and **[Auto Roles](./modules/auto-role.md)**: greet new members and give them a role.
5. **[Auto Moderation](./modules/automod.md)** and **[Verification](./modules/verification.md)**: keep spam and raids out.

Each module has an on/off switch at the top of its page. A module only works when it's switched on.

:::tip Prefer Discord?
Set up the common modules without leaving Discord: `/setup welcome`, `/setup levels`, `/setup logs`, `/setup auto-roles`, `/setup boost`, `/setup starboard` and `/setup temp-voice`. Each one switches the module on and sets the channel or role. See [Setup commands](./commands.md#setup).
:::

## Useful commands

- `/help` shows what QuaBot can do and links to the right pages.
- `/dashboard` links straight to the dashboard.
- `/support` gets you help.

The full list is on [Commands](./commands.md).

## Need help?

Ask in the [support server](https://discord.quabot.net). Before you ask, check [Common issues](./common_issues.md): most questions are answered there.
