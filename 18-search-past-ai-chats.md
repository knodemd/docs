# 18 - Search all your past AI chats in one place

Knode keeps your conversations with ChatGPT, Claude, Gemini, Claude Code, Codex and Cursor in one file on
your computer, where you and the agents you allow can search them.

> Not released yet: arrives with v0.1.

It is free, open source and needs no account.

## What it can bring in

| Chats | How they come in |
|---|---|
| Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot CLI, OpenCode, Amp, Aider, Cline and Roo Code | On their own, while Knode runs |
| ChatGPT, claude.ai and the Gemini app | From the data export you ask each of them for |
| Windsurf | Only the chats it keeps unencrypted. Its Cascade conversations cannot be read |
| Perplexity | Not possible: it has no export of all your threads |

## Set it up

After [installing](01-install.md) the `knode` command:

```sh
knode init Memory
knode import ~/Downloads/chatgpt-export.zip
knode search "hotel in Lisbon"
```

For the agents on your computer, turn on keeping their conversations:

```sh
knode spaces capture Memory on
```

It keeps the ones you start from then on. [Capture](02-cli.md#capture) says how to bring in the earlier
ones too, and how to leave a project out.

## Get your exports

- **ChatGPT:** Settings > Data controls > Export data. A link comes by email.
- **Claude:** on the web, Settings > Privacy > Export data.
- **Gemini:** [Google Takeout](https://takeout.google.com), My Activity, only Gemini Apps, in JSON.

Give Knode the `.zip` as it comes. With a newer export, run the same command again: it adds what is new and
does not make copies.

## Let your agents search them

Connect an agent with `knode connect claude-code` and ask it, in a new session, "what did I decide with
ChatGPT about the hotel?". It searches, by words and by meaning, and reads only the chats it needs. What it
reads goes to the company behind it.

## What it does not keep

- The images and files of your chats: their place is marked, not their content. Claude exports do bring
  the text of what you attached.
- The model's reasoning and the output of its tools, from the agents on your computer.
- Chats you deleted before asking for the export.
