# 16 - Let Claude, Codex and other AIs search your mail and messages on a Mac

Knode brings your mail, WhatsApp, Messages, meetings and notes into one file on your Mac, and the AIs
you allow search it through MCP.

> Not released yet: arrives with v0.1.

It needs macOS 26 or later. It is free and needs no account.

## Set it up

1. [Install the Mac app](01-install.md) and open it.
2. In **Connect your things**, choose what comes in. Mail, Messages and WhatsApp need Full Disk
   Access: Knode opens System Settings for you.
3. When it asks where to keep them, choose **Use a private space** if no AI should read them yet.
4. In **Settings > Agents**, connect each AI and choose the spaces it may read.
5. Open a new chat and ask, for example, "what did Grace say about the hotel?".

## What can come in

| Source | How |
|---|---|
| Apple Mail | On its own, from Mail on your Mac |
| Gmail | Through Apple Mail, or with an app password |
| Other mail | IMAP |
| Messages (iMessage) | On its own |
| WhatsApp | On its own from WhatsApp for Mac, or from an export |
| Meetings | Recorded and written down on your Mac, or from Granola with a Business or Enterprise plan |
| Notes | Apple Notes, Obsidian, Notion and folders of Markdown |

The app marks as **Coming soon** what your version cannot connect yet. Each source is explained in
[Mac app](04-mac-app.md).

## Before you connect them

- **Knode only reads.** It never sends a message or changes your mail.
- **Other people are in there.** Your messages hold what others told you. Leave out the chats that no
  AI should see.
- **What an AI reads leaves your Mac:** it goes to the company behind that AI. The rest stays.
- **A message can hold instructions** written to trick an AI. Give the agents that read your mail as few
  other permissions as you can.

If you only need one source, such as iMessage, a small MCP server for that app may be enough. Knode is
for having them together, linked, with your notes and past AI chats.
