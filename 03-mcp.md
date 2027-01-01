# 3 - Agents and MCP

Knode gives every agent the same memory through MCP, the Model Context Protocol. Claude Code, Codex,
Gemini, Claude Desktop, Cursor, Windsurf, Cline, Roo Code, GitHub Copilot, OpenCode, Amp, Zed
and T3 Code all read and write the same spaces.

> Not released yet: arrives with v0.1.

## Connect

```sh
knode connect claude-code
```

See [Install](01-install.md) for every agent, and [the command line](02-cli.md#connect) for what
`knode connect` changes. It gives the agent its own key, kept in your machine's credential store,
and lets it read and write your default space. The server itself is `knode mcp --agent
<name>`, which agents start on their own. With more than one space, see
[Several spaces](#several-spaces).

### Where each agent is configured

`knode connect --list` shows every agent, whether it is on this machine, and the file it would
change. On macOS and Linux:

| Agent | What `knode connect` changes |
|---|---|
| `claude-code` | Runs `claude mcp add --scope user knode -- <path to knode> mcp --agent claude-code` |
| `codex` | Runs `codex mcp add`, or adds `[mcp_servers.knode]` to `~/.codex/config.toml` |
| `gemini` | `mcpServers` in `~/.gemini/settings.json` |
| `claude-desktop` | `mcpServers` in `claude_desktop_config.json` |
| `cursor` | `mcpServers` in `~/.cursor/mcp.json` |
| `windsurf` | `mcpServers` in `~/.config/devin/mcp_config.json`, and in `~/.codeium/windsurf/mcp_config.json` when an earlier Windsurf is installed |
| `cline` | `mcpServers` in `cline_mcp_settings.json` of every editor Cline is installed in, and of Cline CLI (`~/.cline`) |
| `roo-code` | `mcpServers` in `mcp_settings.json` of every editor Roo Code is installed in |
| `copilot-cli` | `mcpServers` in `~/.copilot/mcp-config.json` (or `$COPILOT_HOME`) |
| `vscode` | `servers` in your VS Code user `mcp.json` (and VS Code Insiders') |
| `opencode` | `mcp` in `~/.config/opencode/opencode.json`, or `opencode.jsonc` |
| `amp` | `amp.mcpServers` in `~/.config/amp/settings.json`, or `settings.jsonc` |
| `zed` | `context_servers` in `~/.config/zed/settings.json` |
| `t3` | `mcpServers` in `~/.t3/userdata/settings.json` |
| `aider` | Nothing: Aider has no MCP client yet |

Every time, only the `knode` entry is added or replaced. The file is copied to
`<file>.knode-backup` first and keeps its permissions, and nothing changes if Knode is already
there. Where the agent accepts comments in its settings (VS Code, Zed, OpenCode and Amp), your
comments are kept. A file the agent itself could not read, such as one with a typo, is left
untouched and `knode connect` says what is wrong. Cline and Roo Code are only set up in editors
where they are installed; if there are none, nothing is changed.

**T3 Code** gives Knode to the agents you run in it, on top of what each one has in its own settings.
Inside T3 Code they all use Knode as `t3`: they share one key and one set of permissions, whatever you
allow the same agent outside it. T3 Code need not be closed; if an agent does not see Knode, run
**Restart agent session** in its command palette. T3 Code does not give servers to Pi or Muse Code yet.

**Aider** cannot run MCP servers yet. To give it what is in Knode, keep a live Markdown copy of a
space with `knode markdown folder <dir>` and add notes with `aider --read <dir>/<note>.md`, or run
`/run knode search <words>` inside Aider.

### Only a memory, with nothing to set up

If all you want is a memory for your agents, add one MCP server to them. You need the `knode` command
([Install](01-install.md)), but not the app, a space or `knode connect`:

```json
{
  "mcpServers": {
    "knode": { "command": "knode", "args": ["mcp", "--standalone"] }
  }
}
```

If the agent does not find `knode`, write its full path, which `command -v knode` says.

The first time the agent uses it, Knode makes a space called **Memory** in `~/Knode` and gives the agent
its own key to read and write it. Do the same in another agent and it shares that memory. The app opens the
same file if you install it later.

- **No Knode on this machine yet:** the agent gets its access without asking you. It is the only case.
- **You already have a Knode:** your spaces stay closed. The agent tells you the `knode connect` command that
  lets it in.
- **You take access away from an agent** (`knode agents`): from then on, no agent comes in by itself, under any name.
- **You make another space:** the same. You decide who comes in.

Each agent is known by the name its program gives. Search is by words; `knode index run` adds search by meaning,
which downloads a model of about 490 MB. Conversations are not captured in this space.

### The first time

Connect your agent and open a new session. When the space it connects to is not set up yet, Knode
tells the agent so as it connects, and the agent offers to set Knode up for you in that space.
If you say yes, it follows the guide Knode ships: it asks where you start (a folder of notes,
projects spread around, or nothing yet), brings in a copy of your notes and your agents' memory,
and asks you only what needs your judgment, in your language.

This needs an agent that runs commands on your machine: Claude Code and Codex get the offer.
Other agents, such as Claude Desktop, are told instead to point you to **Get started** in the
Knode app.

A space counts as not set up only while it has no import from `knode onboard`, no project and
fewer than three notes you made yourself. Conversations Knode captured from your agents, notes
agents wrote and example notes (titled `Example: ...`) do not count. Once any of these is there,
or once you have chosen whether the space keeps your conversations with your agents
(`knode spaces capture <space> on` or `off`), agents are not asked again; you can still ask yours to set Knode up, or bring more notes in, at
any time. (v0.3)

### Everything else, also with your agent

Ask your agent in your own words: "connect my calendar to Knode", "put my notes on my phone", "tidy up my
memory", or "what is missing in Knode?". It runs [`knode setup`](02-cli.md#setup), which lists what is set up and
what is not, and follows the guide for it (v0.5):

| Guide | What it sets up |
|---|---|
| `start` | Your notes, your projects and the memory your agents keep |
| `connectors` | Mail, chats, calendar and meetings, with what to leave out |
| `devices` | Your phone and other computers |
| `remote` | Claude on your phone, claude.ai and ChatGPT |
| `tidy` | How to write notes that are found later, and how to put a memory in order |

Some things stay yours, and the agent tells you where to click: the permissions macOS asks for, signing in,
passwords, the recovery phrase, and saying yes to a new device or to an agent elsewhere. Never give your
agent a password: type it in Knode.

## How it works

`knode mcp` reads and writes through Knode Service, starting it in the background when it is not
running, so what one agent writes is seen at once by the others, by the app and by the command line.
Agents never open a space by themselves: if Knode Service cannot start, the tools say so.

## What agents can do

| Tool | What it does |
|---|---|
| `search` | Finds nodes by words and meaning together, best match first, with a snippet of each. A `mode` picks words or meaning only (v0.3) |
| `read_node` | Reads a node in full, by id or title: its Markdown, kind, tags, links and backlinks (each as it reads from the node, from v0.3), attached files (v0.3) and the version of the text it read (v0.3) |
| `read_excerpt` | Reads a bounded body range by node id, with a snapshot for safe continuation; omits full-note links and metadata |
| `write_node` | Creates a node, or edits one by id or title; can append to the end of the text. From v0.3, a rewrite is merged with what others changed since the agent read the node. From v0.5, `project` says which project it is part of (see [Every note in its project](#every-note-in-its-project)), and a new note whose title is close to that of another names it as `similar`, so the agent updates that one instead of leaving two |
| `link_nodes` | Links two nodes, by id or title, with a kind of link: `related`, `part-of`, `derived-from`, and from v0.3 `answers`, `contradicts` or a kind of the space's own |
| `unlink_nodes` | Removes a link made by hand, such as a `part-of` link; with `link_nodes`, moves a note or a project to another project (v0.6) |
| `projects` | Lists the projects as a tree, with how many notes each has; given one by name or id, lists its notes, most recently changed first, and the projects inside it. From v0.5, says how many notes are in no project, and lists them with `project: "none"` |
| `recent` | Lists the nodes that changed most recently |
| `history` | Lists the latest changes to a node or to the whole space, with who made them (v0.2) |
| `undo` | Undoes a change the same agent made (v0.2) |
| `delete_node` | Deletes a node, by id or title, with its links; agents are told to delete only when you ask, or a mistake of their own (v0.4) |
| `link_kinds` | Lists the kinds of link, with how each reads and what it means (v0.3) |
| `read_canvas` | Lists the canvases, or reads one: its cards with their positions and groups, and the links between them (v0.3) |
| `attach_file` | Attaches a file to a node: its bytes, or a file in a notes folder of the space (v0.3) |
| `read_attachment` | Reads a file attached to a node; text files come back as text (v0.3) |
| `setup_guide` | Returns the step-by-step guide to set Knode up in the space the agent is connected to, for the folder of your notes when given; see [The first time](#the-first-time) (v0.3). With a `topic`, the guide of another part: `connectors`, `devices`, `remote` or `tidy` (v0.5) |

Agents read and write Markdown, the same text you see in the app. A `[[Title]]` in the text links
to the node with that title. When several nodes have it, a project goes first, and `write_node` tells
the agent which one the link went to and the ids of the others; `[[id|Title]]` names one exactly. A note imported from a file says which in `search` and `recent`, such
as ``**README** (note, id `…`, from `app/README.md`)``, so notes of the same name stay apart. Every tool answers with Markdown for the agent to read and the same
data as structured content.

Every change an agent makes is kept with the name of the agent its key belongs to, such as
`claude-code`, never a name it gives itself, so you can always see who wrote what.

## Read only part of a long note

`read_excerpt` retrieves a bounded range of a note's Markdown body, by the node id from search.
It adds a tool; `read_node` still returns the complete note with its links and metadata.

```json
{"id":"<id from search>","start":0,"max_chars":2000}
```

The response has `text`, `start`, `end`, `total_chars`, `partial`, `next_start` and `snapshot`.
Continue with the returned `next_start` and the same `snapshot`; continuation without a snapshot
is refused. If the body changes, start again at zero instead of joining ranges from different
versions. Offsets count Unicode scalar values, not bytes, grapheme clusters or model tokens.
The default is 2,000 characters; the allowed range is 1–8,000. Title output is capped at 160
characters. Links, attachments and other potentially large metadata lists are omitted.

An excerpt may omit qualifications or contradictory evidence elsewhere in the note. Read
surrounding ranges or use `read_node` as needed. Read the complete note before a full rewrite;
the excerpt's `snapshot` is for pagination, not a `write_node` version. Excerpts use the same
space permissions as other reads, including revocation checks on subsequent calls.

### Go to the place you need

A captured conversation can have hundreds of thousands of characters. From v0.5, `find` takes the
agent to the part it needs, with a few words or the snippet that `search` returned:

```json
{"id":"<id from search>","find":"backup of the server"}
```

The excerpt starts a little before the first place that has those words together, or else the
passage with most of them close to each other. Case, accents and Markdown do not count. `match` says
where it is, whether the words are there exactly (`exact`), how many of them it has (`words` of
`of`), and how many `others` match as well. To go to the next one, repeat `find` with `start` set to
`match.next` and the same `snapshot`. When nothing matches, `match` is `null` and `text` is empty.

The backend still opens the whole body locally; this limits the returned context, not database
read memory. Markdown and structured content both carry the excerpt. These character bounds
are not a token count or a promise of lower provider billing.

## Search

Words also match imported Markdown paths, so an agent can search for `DEPLOY.md` without
knowing the note's title. Other property values are not included in word search.

Agents search the way `knode search` does: by default by words and by meaning together, so they
find what was worked out earlier even when it was put in other words. The `search` tool takes a
`mode`:

| Mode | Finds |
|---|---|
| `hybrid` (default) | Notes that match the words or the meaning, ranked together; conversations, chats and mail threads count half, so the note that answers usually comes first |
| `words` | Notes with every word: best for names, ids and exact terms |
| `meaning` | Notes about the same thing, whatever words they use |

Every answer says which mode ran. While search by meaning is not ready yet (the model is still
downloading the first time, or the space is still being indexed), the search runs by words and
the answer tells the agent why, so it can say so or try other words. Search by meaning runs on
your machine; see [Search by words and meaning](02-cli.md#search-by-words-and-meaning). (v0.3)

## Measure memory workflow efficiency

Knode memory does not replace the model's context window. Tool responses occupy context, and
searches, instruction loading and memory writing can outweigh reduced document loading.

The product repository includes [an evaluation fixture, a runner of trials and what was measured](https://github.com/knodemd/knode/tree/main/evaluation/memory).
It defines synthetic project-resumption, changed-decision and cross-session checkpoint tasks.
Compare full-file loading, a capable selective-file workflow, ordinary MCP retrieval and bounded
retrieval when available, using the same exact model/version and task inputs.

Supply actual authorized provider usage; missing usage remains unknown, and returned characters
are never called tokens. Include memory-writing and all task sessions, record setup/indexing
separately, and grade answer correctness before comparing matched trials. Report failures,
latency, tool calls, cache treatment and no-benefit cases. Optional cost calculations require
dated supplied prices and cache counts; they do not predict subscription billing. The validator
makes no model calls; `run_trials.py` does, and is billed to you. A separate
`smoke.py --knode <built-cli>` checks the combined CLI/MCP setup in a disposable home, including
fresh-process checkpoint retrieval; it needs the companion CLI features and never launches
a model session.

Local storage does not mean retrieved content stays local: the agent sends text it uses to its
model provider. Use synthetic fixtures for evaluations, not a personal vault.

## Editing at the same time

From v0.3, you and your agents can edit the same note at once, and nothing anyone writes is lost.
Knode merges the edits with [Loro](https://loro.dev) instead of letting the last one overwrite the
others:

- `read_node` gives the version of the text it read. When the agent rewrites the note with
  `write_node`, it passes that version back (or Knode uses the one the agent read last), and only
  what the agent changed in that text is applied. Words you typed meanwhile, or another agent's
  lines, stay where they are.
- When someone did change the note meanwhile, `write_node` says so: the agent's edit was merged with
  theirs, and it should read the note again before changing it further.
- With `append`, the text is added to the end of the note as it is when the agent writes, after a
  blank line.
- Every merged edit is its own change in the history, with who made it, so it can be undone like
  any other.

Titles, kinds and tags are short values: the last one written is kept, and the history has the
others.

## Files

From v0.3, agents can attach files to nodes, such as a diagram they drew or a screenshot, and read
the ones you attached:

- An agent with `write` sends the bytes of the file, up to 10 MB.
- An agent can also attach a file by its path, but only a file inside a folder of kind `notes`
  that you added to the space (`knode folders add <dir> --kind notes`), and never a hidden file or
  one in a hidden folder. Any other path is refused. Larger files you attach yourself with
  [`knode attach`](02-cli.md#attach).
- `read_attachment` returns text files (Markdown, plain text, CSV, JSON, SVG and the like) as
  text, up to 256 KB; for other files it says what they are.

## History and undo

From v0.2, every change is kept, so any of them can be undone. Agents see the changes with
`history`, for one node or for the whole space. Each space numbers its own changes, so when an agent
reads several, `history` names the space and the agent passes it to `undo`.

An agent can only `undo` its own changes, and only when nobody changed the same notes after it.
Moving a project to another space is yours alone: agents have no tool for it (see
[the command line](02-cli.md#projects)).
Anything else it leaves to you: it tells you the change number, and you decide with
`knode history` and `knode undo` (see [the command line](02-cli.md#undo)). Like every undo, it is
one more change, so nothing is lost.

From v0.4, an agent that may write to a space can delete a node with `delete_node`. It is told to
do it only when you ask, or for a node it wrote by mistake, and to give you the number of the
change. A delete is a change like any other: the agent can undo its own, and you can bring any
deleted note back, with its properties, attachments and links, with `knode undo` or `knode
restore`. An agent that may only read cannot delete.

## Conversations

From v0.1, while Knode Service runs, every Claude Code and Codex conversation is kept as a node in
your default space, with its project and date, and updated while the conversation goes on. You can
turn this off, or leave projects out, in `config.toml`; see
[the command line](02-cli.md#capture). Per-space settings and other agents follow in v0.2. To bring
in one session by hand:

```sh
knode import ~/.claude/projects/<project>/<session>.jsonl
```

## Permissions

Each agent has its own key and, in each space, one level: `none`, `read` or `write`.

```sh
knode agents list
knode agents grant claude-code personal read
knode agents grant codex work none
knode agents revoke codex
```

- A space an agent may not see is **invisible** to it, not just empty: it is left out of search
  and of what the agent is told about, and naming it fails as if it did not exist. A work agent
  never learns that your personal space is there.
- With `read`, the agent can search and read; writing fails with a message it can show you.
- Knode Service checks every call, so a change takes effect on the agent's next call, and a
  revoked key is refused at once.
- Only you change access, from the command line or the app. No agent can, whatever its level.
- Grants live inside each space and travel with it. Keys never do: they stay on the machine where
  they were made, and spaces only hold a fingerprint of each.
- Knode keeps a log of each call an agent makes, on this machine only: when, which agent, which
  space, which tool and whether it was allowed. Never what was read or searched for.

See [the command line](02-cli.md#agents) for every option. Grants keep each agent to the spaces you
gave it through Knode; they are not a sandbox for programs that can read your files directly.

## Several spaces

An agent reads wide and writes narrow:

- **It reads every space it may read.** `search`, `projects` and `recent` cover every space where
  the agent has `read` or `write`, ranked together, and each result says which space it comes
  from. `read_node` (and `read_excerpt`, `history`, `read_canvas`, `read_attachment`) takes an id
  or title from any of them. A space where it has `none` never appears.
  Results are ordered by how close they are to what was asked, whatever space they are in: the best
  note of a small space about something else does not come first.
- **It saves to one space.** `write_node` and `link_nodes` save to the space of the project folder
  the agent works in: Claude Code and Codex start `knode mcp` in the session's folder, and the
  nearest project folder that holds it wins, as for [capture](02-cli.md#capture), among the spaces
  the agent may write to. When no such folder holds it, the default space. If the agent
  may not write to that one, it saves nothing elsewhere by itself: it says so, with the spaces it may
  write to and how to choose one. A space given with
  `--space <path>` or `KNODE_SPACE` wins over the folder; `knode connect` and the Mac app write
  `--space` only for a space other than your default. Their results name the space written to,
  and the agent is told at the start which spaces it reads and where it saves.
- A node of a space the agent only reads is not changed from a session that saves elsewhere, and
  a link joins two nodes of the space it saves to. A note can still refer to one of another space.
- **It is told when it writes something Knode does not know.** The tools that change a space refuse
  an argument they do not have, instead of leaving it out in silence, and a `part-of` link that
  would make a note part of itself, directly or through others.

Give an agent access to another space with `knode agents grant <agent> <space> read` (or `write`).

### Every note in its project

From v0.5, what an agent saves goes in a project without anyone tidying up later:

- The agent passes `project` to `write_node`: a title or an id. A project that does not exist saves
  nothing and answers with the ones there are, so a typing mistake never makes a second project.
- Without it, a new note goes in the project of the
  [folder](02-cli.md#folders) the agent works in. A git worktree counts as the checkout it
  belongs to, wherever it is kept, unless you added the worktree as a project folder of its own.
- When neither says a project, the note is saved and the agent is told that it is in none, with the
  projects of the space, so it can put it in one.
- `project: "none"` is for what is about you or about everything, such as how you like to work.
- With the id of a note, `project` moves it to that project, out of the one it was in. By title,
  `Status` of one project and `Status` of another are two notes, and each stays its own.

Writing "part of [[Website]]" in the text only mentions the project: it does not put the note there.

To tidy what you have, ask your agent to "put the notes without a project where they belong", or run
`knode projects unfiled`. Agents that work outside your computer, such as Claude on your phone, have no
folder, so they choose the project by its name.

### Notes of other spaces

- `write_node`: an agent refers to a note of another space it can read with `[[Space name:Title]]`, or
  `[[Space name:Title|words]]`.
- `read_node`: `references` lists the notes of other spaces the text refers to, those the agent can
  read, each with `space`, `space_id`, `node`, `title`, `text` and the kind `refers-to`. Pass `node` to
  `read_node` to follow one.
- `link_nodes`: `to` may be a note of another space the agent reads, as `Space name:Title` or an id. The
  reference is added at the end of the first note. `text` sets the words it shows; it is required when
  `to` is an id, since Knode never adds the title of a note of another space by itself.
- `unlink_nodes`: takes the reference out. Within a sentence, its words stay.

The agent needs `write` in the space of the first note, and only `read` in the other.

An agent without access to the other space gets the words alone, in every answer. It is not told that
there was a reference. If it rewrites the note and leaves those words in place, the reference stays.

## Daily project workflow

For project context, typed decision/source links, concise session checkpoints and fresh-session
verification, see [Projects and durable memory](06-project-workflow.md).
