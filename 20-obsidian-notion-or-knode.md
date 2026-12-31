# 20 - Obsidian, Notion or Knode as the second brain of your AI agents

Which one to use when Claude Code, Codex and other AIs should read and write your notes, and how to use
Obsidian and Knode together.

> Not released yet: arrives with v0.1.

We make Knode, so here is first when you do not need it.

| | Choose it when |
|---|---|
| **Obsidian** | You already write there, you use one agent on your computer, and it can open the folder of the vault. That needs no other tool |
| **Notion** | Your team works there, or you need it in a browser on any computer. Agents reach it through Notion's own MCP server, with your permissions |
| **Knode** | Several agents write to one memory, and you want to decide what each one reads, see who changed what and undo it, on your computer |

## What Knode adds to a folder of notes

- **A key for each agent,** with no access, read or write in each space: see
  [what each agent can read](17-what-each-agent-can-read.md).
- **History:** who changed each note, and undo.
- **Search by meaning** as well as by words, on your computer.
- **What is not in your vault:** past AI chats, mail, messages and meetings, if you connect them.

What you lose: Knode does not run Obsidian's plugins, and its app needs macOS 26 or later.

## Use Obsidian and Knode together

Keep one of them as the place where notes are edited. There are two ways.

**Your agents use Knode, and you read and write in Obsidian.** Knode keeps a folder of Markdown files in step
with the space. Open that folder as a vault in Obsidian: your edits come back to Knode.

```sh
knode init Memory
knode markdown folder ~/Documents/knode-notes
knode service start
```

Use a new folder, not your vault. A file you delete there does not delete its note: Knode asks you first. See
[markdown folder](02-cli.md#markdown-folder).

**Obsidian stays as it is, and Knode has a copy to search.** Import the vault, and again when it changes:

```sh
knode import ~/Vault --vault
```

The vault is never changed. A note you edited in both places is left as it is in Knode, and the report says so.

To move for good, follow [Moving from Obsidian](07-migrate-from-obsidian.md).

## Coming from Notion

In Notion, export your workspace as **Markdown & CSV**, and give Knode the file:

```sh
knode import ~/Downloads/Export-notion.zip
```

Pages keep their place under their parent page, and each row of a database becomes a note.
