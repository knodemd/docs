# 17 - Choose what each AI agent can read

In Knode each AI agent has its own key and its own permissions, so Claude can read your work notes and
never learn that your health notes exist.

> Not released yet: arrives with v0.1.

## How it works

Your memory is divided into spaces, such as Work, Personal and Health. In each space, each agent has one
level:

| Level | What the agent can do |
|---|---|
| `none` | Nothing. It is not told that the space exists |
| `read` | Search and read |
| `write` | Search, read, write and link notes |

Only you change these levels, in **Settings > Agents** or from the terminal. No agent can.

## Example

Claude Code reads and writes work, and only reads personal. Codex sees only work:

```sh
knode agents grant claude-code work write
knode agents grant claude-code personal read
knode agents grant codex work read
knode agents grant codex personal none
knode agents list
```

A change counts from the agent's next call. `knode agents revoke codex` takes away its key at once.

## See what they did

- Every change keeps the name of the agent that made it, and you can
  [undo it](02-cli.md#undo).
- Knode keeps a log on your computer of each call: when, which agent, which space and whether it was
  allowed. It does not keep what was read or searched.

## What it does not protect

- These permissions cover what an agent asks Knode. A program that can open all your files could open the
  file of a space too. If that matters, also limit which folders the agent can open.
- What an agent is allowed to read goes to the company behind it.

To decide how many spaces to make, see [Organise your memory](08-organise-your-memory.md). Every
option is in [the command line](02-cli.md#agents).
