# 22 - A knowledge graph your AI agents build and you can edit

In Knode every note is a point of a graph and every link says how two notes relate. Your agents write it
through MCP, and you see it and correct it in a Mac app.

> Not released yet: arrives with v0.3.

It is one file on your computer, with no database server and no API key.

## What agents can do with it

| Tool | What it does |
|---|---|
| `write_node` | Writes a note in Markdown. `[[Another note]]` in the text is a link |
| `link_nodes` | Links two notes and says how: part of, derived from, answers, contradicts or a kind of your own |
| `link_kinds` | Lists the kinds of link and what each one means |
| `read_node` | Reads a note with its links in both directions |
| `search` | Finds notes by words and by meaning |

All of them are in [Agents and MCP](03-mcp.md).

## Your own kinds of link

```sh
knode kinds add depends-on --label "depends on" --inverse "needed by"
knode link Pricing Plan --kind depends-on
knode links Plan
```

The last command answers that `Plan` is *needed by* `Pricing`.

## Edit it by hand

In the Mac app, press Shift-Command-M to see the graph. You can move notes, filter by kind, person or agent, save
views and watch which notes an agent is reading. Open a note to change its text, its links or undo what an
agent wrote. A **canvas** is a board where you place notes yourself: see
[the map](04-mac-app.md#the-map-graph-and-canvases-v03).

## When to choose something else

Knode does not extract entities and relations from your text with a model: the links are the ones that you
and your agents write. If you want a graph made from documents on its own, inside a product you are building,
look at [Graphiti](https://github.com/getzep/graphiti) or [Cognee](https://github.com/topoteretes/cognee).
