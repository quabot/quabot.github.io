# AI

Chat with QuaBot's AI. Mention QuaBot or reply to it, or set up AI channels where it answers every message. You choose its personality, extra instructions and where and for whom it responds.

## Where the AI responds

| Mode | Behavior |
| --- | --- |
| **All channels** | Responds to mentions and replies everywhere, except channels excluded by the channel filter. |
| **AI channels only** ([Premium](../premium.md)) | Only responds in your AI channels. |

**AI channels** answer every message without needing a mention. Each AI channel can have its own personality and instructions.

## Settings

- **Model**: the AI model, currently GPT OSS 20B.
- **Personality**: the tone: friendly, formal, professional, sarcastic, enthusiastic, or roast (playfully roasts the user).
- **Instruction**: extra instructions the AI follows on top of its personality.
- **Context size**: how many earlier messages the AI reads. Above 10 needs Premium.
- **Max response length**: above 500 characters needs Premium.
- **Voice messages**: when a member sends a voice message, the AI answers with text and an audio file.
- **Roles**: required and blocked roles.

## Usage limits

AI use is measured in tokens. Free servers get 250,000 tokens a month and Premium servers 37,500,000. See the **Usage** section or `/ai limit`.

## Commands

| Command | What it does |
| --- | --- |
| `/ai ask <question>` | Ask the AI something. |
| `/ai explain <topic>` | A simple explanation. |
| `/ai translate <text> <language>` | Translate text. |
| `/ai tldr` | Summarize the last messages in the channel. |
| `/ai joke`, `/ai compliment [user]`, `/ai roast [user]` | Fun replies. |
| `/ai personality <preset>`, `/ai instruction <instruction>` | Set the personality and instructions. |
| `/ai toggle <enabled>` | Switch the AI on or off (admins only). |
| `/ai limit` | Show usage and limits. |
