# 8 - Organise your memory

How to arrange spaces and projects so your agents find what they need and see only what they may.
The reasons are in [decision 0017](https://github.com/knodemd/handbook/blob/main/decisions/0017-organising-spaces.md).

## The rule

**A space is an audience. A project is a topic.**

- A **space** is everything one group of people, and their agents, may read. Access is granted per
  space: an agent that can read a space can read all of it.
- A **project** is a piece of work inside a space: a repository, a client, a product, a course.
  Projects can sit inside other projects.

So: one space per group of people who share the same memory, and as many projects inside it as you
like.

## Start with one space

Put everything you work on in one space, one project per repository or folder of work:

```sh
knode folders add ~/code/site --kind project
knode folders add ~/code/app --kind project
```

Add the folder of every project you work in. It is what lets your agents save each note
[in its project](03-mcp.md#every-note-in-its-project) without being told.

Your agents then see your preferences, the people you work with and every decision, whichever
project they are in. Search, the project list and the graph keep a large space easy to move
around: 50 projects in one space are fine.

Keep notes that apply everywhere, such as how you like to work, outside any project.

## When to make another space

Only when someone, or some agent, must not see the rest:

| Reason | Example | What to do |
|---|---|---|
| You share it with other people | A company or a side project with partners | A team space (v0.6), one per group of people |
| No agent should read it | Finances, health, your mail and messages | A private space where every agent has `none` |
| An agent must see only part | A client's agent, an agent on a machine you do not trust | A space with only what that agent may read |

Not reasons to split: a project is big, you have many projects, or you want things tidy. Projects
and folders already do that inside one space.

Several projects with the same people go in **one** team space together, however small each
project is.

## Before you share a project

Keep it in your own space, grouped under a parent project named after the people or the
organisation it will go with. Link each project to its parent as `part-of`, in the app or with
`link_nodes`:

```text
Acme (with Ana and Luis)
├── acme-web
└── acme-app
```

The day you share it, that whole branch is what goes to the team space. [Sync and teams](11-sync-and-teams.md)
says how to invite people to it.

## Work across spaces

With a space of your own and team spaces, your agents work like this:

- **They read every space you let them read.** From a personal project you can ask about your
  team's work: the answer comes from the team space, and each result says which space it is from.
- **They write to one space:** the space of the project folder they work in, or the one you tell
  them. Team decisions go to the team space; your own notes stay in yours.
- **Access is one way.** Your agents can read your team spaces; your teammates' agents never read
  your own space.
- **Your view of team work** goes in your space. Link it to the team's note so you can follow it;
  people without access to your space never see that link.

### Refer to a note of another space

Links join notes of one space. To point at a note of another space, write the name of the space, a
colon and the title:

    See [[Personal:Pricing thoughts]] before the meeting.
    See [[Personal:Pricing thoughts|my take]] before the meeting.

When you save, Knode stores the reference by id, so it keeps working when the note is renamed. In the
text you see `[[knode:...|my take]]`; when the note is read, it is a link with a small arrow, ↗. Click
or tap it to open the note in its space.

Only who can read both spaces sees a link. Everyone else sees the words you wrote, as plain text, and
nothing else: not the title, the space, or that there is a note at all. So you can cite your personal
notes in a team note. The words are yours to choose: write `|my take` when the title says too much.
Without it, the title you typed is what everyone reads.

It stays as you typed it when:

- no note, or more than one, has that title in a space of that name on this device;
- a note of this same space has the whole text as its title, colon and all.

The other note does not show that you refer to it.

`knode links <note>` lists the references you can follow after the links of the note, as `refers to`.

An export to Markdown keeps the references you can follow, and writes the others as plain words.

## Examples

**One person.** One space: their apps, their studies, their notes. A private space for finances,
with no agent allowed.

**A freelancer with clients.** One space for their own work and one per client whose material must
stay apart, each with the agent that works on it. Clients that need no separation are projects.

**A small company.** A team space for the company and its products, shared with the partners, and
each partner's own space for everything else. A project two partners run outside the company gets
its own team space with just those two, or stays a project of one partner's space until it is
shared.
