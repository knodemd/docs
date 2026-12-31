# 11 - Sync and teams

> Not released yet: this page describes sync as it is in the code.

Knode can keep the same spaces on all your devices, and share a space with other people. Everything
is encrypted on your device before it leaves. Knode works without any of this: a space that does not
sync stays only on your device.

## Choose what carries your spaces

| | Good for | With other people |
|---|---|---|
| A folder | An external disk, a NAS, or a folder another program syncs | No |
| A server | Changes in seconds, your own server or Knode Cloud | Yes |
| iCloud | Your Mac, iPhone and iPad with the same Apple Account, in the apps | No |

The easiest way is a code: see [Knode on your phone](13-knode-on-your-phone.md). In the Mac app, use **Settings > Devices**, or **Settings > Spaces** for one space; on iPhone and iPad, **Settings > Devices**. The commands below do
the same from the terminal, except for iCloud, which only the apps can use.

A device can use several at once, such as a disk for your own spaces and the server of your team. Each
space goes through one of them. If one does not answer, the others go on.

```sh
knode sync setup --folder /Volumes/Disk/Knode
knode sync setup --server https://cloud.example.com --name Ada
knode sync add Journal --carrier /Volumes/Disk/Knode
knode sync add Work --carrier https://cloud.example.com
```

`knode sync status` lists them. With only one you never need `--carrier`. They all use the same recovery
phrase, so whoever runs two servers you use can tell that it is you on both.

To change what carries a space, wait until every device is up to date, stop it on all of them with
`knode sync remove`, and add it again on each with the new `--carrier`.

### A folder

```sh
knode sync setup --folder /Volumes/Disk/Knode
knode sync add Work
```

### A server

You need the address of a server. To run one, see
[Your own server](12-your-own-server.md). The address starts with `https`.

```sh
knode sync setup --server https://cloud.example.com --name Ada
knode sync add Work
```

Others see you with the name you give. If the server asks for a code, add `--invite`:
it asks for the code and does not show it.

## Your recovery phrase

`knode sync setup` shows 24 words. They are your account. They are only shown in a terminal: when another
program runs the command, use `knode sync phrase` in a terminal afterwards.

- Write them on paper and keep them safe. You need them on each new device.
- Whoever has them can read everything you sync.
- Nobody can give them back to you, not even whoever runs the server. While you still have a device
  that syncs, `knode sync phrase` shows them again.
- They stay on this device when you remove your last carrier. `knode sync stop` is the only thing that
  forgets them, so write them down before.
- If you sync through iCloud, the apps also keep them in your iCloud Keychain, so your other Apple devices need
  not ask for them. Keep them somewhere else too, in case you lose all your devices.
- If sync is off and an old phrase is still here, `knode sync setup` uses it. To use another one, run
  `knode sync stop` first.

## Another device

```sh
knode sync join --server https://cloud.example.com
knode sync spaces
knode sync get Work
```

`join` asks for the 24 words, only the first time. Two people can edit the same note, also without a connection: both edits
are kept.

`get` does not change your default space. To write there by default, use `knode spaces default Work`.

Attached files come when they are needed. `knode sync status` says how many are not on this device
yet, and whether everything is up to date.

### If you lose a device

```sh
knode sync devices
knode sync sign-out <device>
```

It is signed out of the server. What it already had stays on it, and so does the key of your account: whoever
can unlock that device can come back as you. If that may happen, move your spaces to a new account.
You need two devices: the one you still have, and another where sync is off (`knode sync stop` turns it off).

1. On the one you have, `knode team invite Work --role admin`.
2. On the other, `knode team accept --name Ada`. It makes a new account with its own recovery phrase. Then
   `knode sync get Work`.
3. On the first, `knode team pass Work <new account> --code <its code>`. `knode sync status` on the other shows
   both.
4. On the other, `knode team remove Work <old account>`. From then on the space has a new key, and the lost
   device does not get it.

Do it for each space. Do not delete a space from the server to add it again: it can't come back there. What
the lost device already had stays on it.

## A space with other people

This needs a server.

### Invite someone

```sh
knode team invite Work --role editor
```

It prints a link that lets in one person, once, for a week. Send it only to that person. It is not
shown again, but you can make another.

They run this and paste the link:

```sh
knode team accept --name Grace
```

If they never used that server, this also opens their account there, and what they already sync goes on as
before. If they never used sync at all, it shows their own recovery phrase. One of
your devices lets them in by itself when it is on. Then they bring the space:

```sh
knode sync get Work
```

Sometimes Knode cannot be sure that someone came with a link of yours, for example if it ended before your
device was on. Then `knode team people Work` says they wait, and you decide what they may do:

```sh
knode team let-in Work Grace --role editor
```

It shows the code of their account, such as `abcd-efgh-ijkl-mnop`, and asks if it is the right one. Ask them,
outside Knode, for the code that `knode sync status` shows them. The server says the names, so a name is not
proof of who someone is. Knode asks the same before you make someone an admin or pass a space on, and tells
you when someone you know has another name. In a script, give the code they told you with `--code`.

If you do not want them in, say no. They see it, and can only try again with another invitation:

```sh
knode team refuse Work Grace
```

### Your conversations in a shared space

Knode can capture your conversations with agents into a space. In a space with other people it does
that only if you say so, on each device:

```sh
knode spaces capture Work on
```

- Bringing a space someone shares with you sends them nothing.
- When you invite the first person to a space of yours, Knode stops capturing into it and pauses its
  connectors. The invitation says so. Turn on again what you want others to read.
- Folders of projects are asked for one by one, also when someone else changes them.
- Only conversations started after you say yes go in.
- When you turn it off, it is off on all your devices. To capture again, turn it on again on each device you
  want: nobody else, and no other device, can do it for you. What you said while it was off stays out.

### What each person can do

| | Read | Write | Invite and remove editors and readers | Make and remove admins, pass the space on |
|---|---|---|---|---|
| Reader | Yes | | | |
| Editor | Yes | Yes | | |
| Admin | Yes | Yes | Yes | |
| Owner | Yes | Yes | Yes | Yes |

An editor can delete notes, which can be undone. Only the owner and admins can erase one for good.
Erasing it takes it away at once on their device. On every other device, yours or of someone else, what it had of
the note moves to Recently Deleted and stays there for 30 days, with its history and its files, also what was not
sent yet. That copy is only on that device. If you restore it, it is a new note, for everyone in the space. If you
had written in the note, Knode tells you.

On the device where you erase it, the note is also taken out of the database file. If another program is
reading the space then, the last of it goes when all of them close. Knode does not clean your backups or
copies of the disk. The server or the shared folder keeps the encrypted updates and files of the note. They
cannot be read without the key of the space, but whoever is or was in the space may have that key,
and so may someone you invite later. Knode never shows them the note; a changed program could. To take
them out of a server too, its owner has to [delete the space](#delete-a-space-or-your-account) from it.

If you erase a note without a connection and stop being an admin before it is sent, nobody takes it: the note
comes back to your device.

An agent never does more than its person. If you can only read a space, so can your agents.

Make someone an admin only if you trust them. A new device starts from a copy of the space that another device
sent, and one from an owner or an admin is taken as complete: with a changed program they could leave notes out.

```sh
knode team people Work
knode team role Work Grace reader
knode team invites Work
knode team cancel Work <invitation>
```

Cancel an invitation on the device that made it if you can: that one is sure to know.

`knode history` says who made each change.

### Take someone out, or leave

```sh
knode team remove Work Grace
knode team leave Work
knode team pass Work Grace
```

- Someone you remove keeps what they already had. Everything after that is locked with a new key they do
  not have.
- When you leave, your copy stays on your device and is only yours.
- A space always has an owner. Pass it on before you leave.

### Delete a space or your account

```sh
knode sync delete-space Work
knode sync delete-account --carrier https://cloud.example.com
```

- An owner can delete a space from the server, for everyone and for good. Knode asks for its name.
  Everyone keeps the copy they have, and it stops syncing.
- Knode brings every file that is missing on this device before it deletes anything. If one cannot come, it
  deletes nothing and says how many. Files the others never downloaded are lost for them.
- Deleting your account deletes the spaces only you are in from that server, and takes you out of the
  others. While you own a space with other people, Knode refuses and says which: pass it on and leave it, or
  delete it.
- Knode also refuses while one of your spaces is only on the server. Bring it with `knode sync get` first.
- `--anyway` deletes even if something would be lost.
- If deleting your account stops half way, run it again.
- Your devices keep all their spaces.

## Links anyone can open

```sh
knode share note <note> [--days <n>] [--carrier <server>]
knode share space [--project <project>] [--everything] [--days <n>] [--yes] [--carrier <server>]
knode share list [--carrier <server>]
knode share stop <id>
```

Links that anyone can open in a browser, without an account and without Knode. They need a server:
set one up with `knode sync setup --server <address>`. The space itself does not have to sync.

A link shows a **copy of that moment**: the title and the text, as they are when you make it. What
you change later does not show, and attached files, history, properties and dates never go. The copy
is kept encrypted on the server, and its key is only in the link, after the `#`. The page decrypts
it in the browser and does not send the key. A server changed on purpose could serve another page,
so share from a server you trust. The link is printed once and kept nowhere: copy it then. `--days`
ends it by itself; without it, it works until you end it.

`knode share note` shows one note. `knode share space` lists the notes of the space given with
`--space`, or of one `--project` with the projects inside it. Before making the link it says exactly
what goes, and asks:

```text
$ knode share space --space Garden --days 7
The link shows the title and the text of 12 notes of "Garden", without attached files. 340 more stay out: imported documents, web pages and books, conversations, messages, events, people, photos and recordings. --everything adds their text.
Make the link? [y/N]
```

- Notes, decisions, ideas and projects go in.
- What you imported or captured stays out: the text of PDFs, web pages and books, projects from
  claude.ai (they have the text of their files), conversations with agents, messages, events,
  people, photos and recordings. With `--everything` their text goes too, and Knode counts them
  apart and names the first five documents.
- Notes you brought from another app, such as Obsidian or Apple Notes, go in: they are notes.
- If anything the link would show changes while you decide, also a word of a note, no link is made:
  look at it again.
- `--yes` makes it without asking. Without a terminal it is needed.
- A link shows up to 5000 notes and 8 MB of text. For more, share one project. A note of more than
  1,000,000 characters does not fit in a link: Knode names it and makes none.

`knode share list` lists the links that work, by space. Only the device that made a link knows what
it shows; the rest are under "Made on another device". If the server does not answer, it says so and
lists the links made on this device, as it knows them: one may have ended since. `knode share stop`
ends one, and needs the server. Whoever opened it before may have kept the text.

**When you delete a note**, its links go on, because you can bring the note back. `knode delete`
prints the links made on this device that still show it, and the command that ends each one. **When
you erase a note for good**, every link made on this device that shows it ends, also a link to its
whole space, and also if you had moved the note to another space on this device. If the server does
not answer, Knode keeps trying, and `knode share list` says so. Your other devices end the links
they made when they learn of it.

**When you stop sync or remove a server** on this device, the links made on it go on working, and
this device can't end them any more. `knode sync stop` and `knode sync remove-carrier` say how many
there are before and after, and offer to end them first; in a script, `--end-links` does. If one
can't be ended, sync stays as it was. Joining the same server again with your recovery phrase lists
them. Deleting your account on a server deletes its links.

**In a space with other people**, anyone in it, also with the role of reader, can make a link that
shows all of it. Its owners do not see those links and cannot end them. Invite only people you would
trust with a copy.

## What the server can see

It cannot read your notes, titles, files or the names of your spaces, nor change them without your
devices noticing.

It can see:

- The names you chose for yourself and your devices, who shares a space with you and with what role, and who
  invited whom.
- When your devices connect, from which address, and how much each one sends and when.
- When each space was made, how many changes and files it has, and how large they are.

A dishonest server could keep changes back, show a false name for someone, or hide from your other devices
that you cancelled an invitation. It cannot let in anyone without a link, or give someone another role than
the one you chose.

If the server loses data or is put back from an old backup, your devices send it again what they
have.

In a shared space anyone who can write sends back what they have, also what other people wrote. It is there
once, however many of you have it.

If you set up a new iPhone from the backup of another, your spaces are on it but do not sync yet. Turn
sync on again with your recovery phrase: what the backup had and what the server has are put together.

## When something is wrong

`knode sync status` says it in words. The most common:

| It says | What to do |
|---|---|
| Offline | Nothing. Your changes wait and go when there is a connection. |
| This device was signed out | `knode sync stop`, and then `knode sync join` with your phrase. |
| The space is not on the server, or you were taken out | Ask its owner. Your copy stays; `knode sync remove` stops trying. |
| A key of this space is missing or wrong | What is locked with it waits. Ask who made it. An owner or an admin can put a new one with `knode team new-key <space>`. |
| `sync.json` cannot be read | `knode sync phrase` shows your words. Write them down, then `knode sync stop` and `knode sync join`. |
| An owner deleted this space | It does not come back on that server. Your copy stays. |
| You can read it, not change it | Ask its owner to make you an editor. |
| Updates gone from the carrier | The folder was emptied or put back from an old copy. Knode sends them again by itself. |
| Update Knode to go on | Another device has a newer Knode and changed the space with it. Update Knode here. What you write meanwhile stays on this device and goes out after. |
| A note was erased for good on another device | What this device had of it is in Recently Deleted for 30 days. `knode restore` makes it a new note; `knode history` shows its versions. |
| A note is too large for the server | Shorten the title or property it names. Everything else goes on. |
| The server does not take a snapshot | Nothing is lost. Tell whoever runs the server: its disk may be full. |
| Another log of the space | The server shows something else than before. Ask whoever runs it, and do not start again until you know why. |

## Stop

`knode sync remove <space>` stops one space, and `knode sync remove-carrier <carrier>` stops a folder or a
server with its spaces. `knode sync stop` stops all of them and forgets your recovery phrase on this device: it is the only command that does. Your spaces stay as they are.
