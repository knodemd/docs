# 15 - Knode compared with Basic Memory, claude-mem, Mem0 and Supermemory

Which shared memory for AI agents to choose, and when another one suits you better than Knode. We make
Knode, so check the sources: each name links to the project.

> Not released yet: arrives with v0.1.

What is said of the other projects comes from their own README on 31 December 2026. We did not test them.

| | Where the memory is | How it is filled | Licence | Cost |
|---|---|---|---|---|
| **Knode** | A `.knode` folder on your computer: SQLite, and every note in Markdown | Agents write notes. Claude Code and Codex chats are saved on their own. Mail, messages and meetings, if you connect them | Apache 2.0 | Free |
| [Basic Memory](https://github.com/basicmachines-co/basic-memory) | Markdown files on your disk, or its cloud | You and your agents write notes | AGPL-3.0 | Free on your computer; cloud from $19 a month |
| [claude-mem](https://github.com/thedotmack/claude-mem) | A folder on your computer; optional cloud sync | On its own: a second agent takes notes while the first works | Apache 2.0 | Free on your computer; cloud sync $12 a month |
| [Mem0](https://github.com/mem0ai/mem0) | A library in your app, a server you run or its cloud | Your app or agent adds memories | Apache 2.0 | See its site |
| [Supermemory](https://github.com/supermemoryai/supermemory) | Its cloud, or a server on your computer | Plugins, the MCP server and connectors | MIT | See its site |

## Choose another one when

- **You need something finished today.** Knode is new and the others have been in use for longer.
- **You want your notes as loose Markdown files** that any editor opens: Basic Memory.
- **You only want your coding sessions remembered,** with nothing to decide: claude-mem.
- **You are building a product** that must remember its users: Mem0.
- **You want a hosted memory,** with no computer of yours on: Supermemory, or the cloud of Basic Memory.
- **You use Windows.** Knode runs on macOS and Linux.

## Choose Knode when

- You use **two or more AIs** and want one memory for all of them, on your computer.
- You want to **see and correct** that memory in a Mac app, and undo what an agent changed.
- You want **more than code** in it: notes, mail, messages, calls and past AI chats, linked.
- You want to decide **what each agent may read**: work for one, personal for another.

## What Knode does not do

- The app needs macOS 26 or later. On Linux there is the command, without an app.
- ChatGPT and Claude on your phone reach it only while your computer is on.
- It adds no encryption of its own on disk: that is FileVault's job. Notes are encrypted before they
  sync.
- It has no published benchmark against the others, so we do not claim that it remembers better.

Is something here wrong or out of date? [Tell us](https://github.com/knodemd/docs/issues) and we
will correct it.
