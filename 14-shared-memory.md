# 14 - One shared memory for Claude Code, Codex, Cursor and ChatGPT

Knode gives all your AI agents one memory: notes in a file on your computer, which each agent you
allow searches and writes through MCP. What you tell one, the others can find.

> Not released yet: arrives with v0.1.

It is free, open source (Apache 2.0) and needs no account.

## Set it up

Ask an agent that can run commands on your computer, such as Claude Code or Codex:

> I want to use Knode. Read https://knode.md/agents.md and set it up for me.

Or do it yourself. After [installing](01-install.md) the `knode` command, connect each agent once:

```sh
knode init Memory
knode connect claude-code
knode connect codex
knode connect cursor
```

Open a new session in each one. To check that they share it, tell Claude Code "remember in Knode
that we deploy on Thursdays". Then ask Codex "when do we deploy?".

`knode connect --list` shows every agent Knode can set up and which ones are on your computer.

## Which agents can share it

| Agent | How it connects |
|---|---|
| Claude Code, Codex, Cursor, Gemini CLI, Claude Desktop, VS Code, GitHub Copilot CLI, Windsurf, Cline, Roo Code, OpenCode, Amp, Zed | On your computer, with `knode connect <agent>` |
| claude.ai and Claude on your phone | With [remote access](09-remote-access.md), while your computer is on |
| ChatGPT | With [remote access](09-remote-access.md), while your computer is on. OpenAI decides which plans can add it |
| Aider | It has no MCP client: it can read a live Markdown copy of the space |
| Another agent with MCP | Add a server that runs `knode mcp` |

## Do you need it?

- **You use one agent, in one project.** Probably not. Its own memory, or a `CLAUDE.md` or `AGENTS.md`
  file, is enough.
- **You use two or more, only for code.** An `AGENTS.md` in the repository covers fixed rules. Knode
  adds what changes: decisions, their reasons and what is left to do.
- **You repeat your context to each AI.** This is what Knode is for.

Both can live together: keep the rules in the file and the memory in Knode.

## What an agent reads

An agent does not load the whole memory. It searches, by words and by meaning, and reads the notes it
needs. What it reads goes to the company behind it, as anything you type to it does.

Conversations with Claude Code and Codex are saved on their own, and you can
[turn that off](02-cli.md#capture). Each agent has its own key, and you decide
[what each one may read](17-what-each-agent-can-read.md).

## If something does not work

- **The agent does not know Knode.** Open a new session: agents read their MCP servers when they start.
- **It does not find what another one saved.** Both need access to the same space: see
  `knode agents list`.
- **`knode connect` could not change the settings.** It says why, and leaves the file as it was.
  See [Agents and MCP](03-mcp.md#where-each-agent-is-configured).
