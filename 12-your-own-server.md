# 12 - Your own server

Knode Cloud is the server that carries your spaces between your devices and the people of a team. It is
free and open source, and you can run it on your own computer. It keeps encrypted bytes that it cannot
read, and every device has a full copy: if the server is off, nothing stops working.

> Not released yet: its repository opens with the first release. These steps work from then on.

You do not need one for a disk, a NAS or iCloud. See
[what carries your spaces](11-sync-and-teams.md#choose-what-carries-your-spaces).

## Start it

```sh
cargo install --locked --git https://github.com/knodemd/cloud   # needs Rust 1.89 or newer
knode-cloud serve
```

That works on this computer, with nothing to set. To reach it from your other devices it needs an address
with `https`:

| Where | Address | Good for |
|---|---|---|
| Your Mac | A private one from [Tailscale](https://tailscale.com), free for personal use | Your own devices, while the Mac is awake |
| A computer that is always on, such as a Mac mini, a Raspberry Pi or a NAS | The same | Your own devices, at any time |
| A small rented server, with Docker | Your own domain | A team |

The [guide in its repository](https://github.com/knodemd/cloud#readme) has the steps for each. Then put the
address in `knode-cloud.toml`, in the [data folder](#commands):

```toml
public_url = "https://my-mac.tail1234.ts.net"
```

Start the server with `knode-cloud serve`. In another window, make a code for each person who will have an
account:

```sh
knode-cloud invite
```

On each person's first device:

```sh
knode sync setup --server https://my-mac.tail1234.ts.net --name Ada --invite
```

Your other devices join with your recovery phrase and need no code. Someone you invite to a space can
open an account with that invitation too, unless you set `member_invites = false`.

Keep the same address: your devices sign it. If you change it, they have to be set up again.

## Commands

| Command | |
|---|---|
| `knode-cloud serve` | Run the server |
| `knode-cloud invite` | Make a code for one new account, good for 7 days (`--days`) |
| `knode-cloud status` | How much it holds, whether it runs and when the last backup ended |
| `knode-cloud health` | Ask the running server whether it is well |
| `knode-cloud backup <folder>` | Copy everything to a folder, also while it runs |
| `knode-cloud restore <folder>` | Fill an empty data folder from a backup |

`--data <folder>` says where everything is. By default, `~/Library/Application Support/Knode Cloud` on a
Mac and `~/.local/share/knode-cloud` on Linux. Settings are optional and go in `knode-cloud.toml` inside
that folder.

The server stops taking anything new when less than 512 MB of the disk is free (`keep_free_mb`). What it
has can still be read.

## Backups

```sh
knode-cloud backup ~/Backups/knode-cloud
```

The same folder again copies only what is new, so it holds one backup. To keep several, use a different
folder for each day of the week. What people write is encrypted in it, but who is in each space is not:
keep backups private.

A backup checks each file it copies. If one is damaged or missing, it copies the rest, names that one and
**ends with an error** (exit code 1), so whatever runs it each night can tell you.

## Restore a backup

Stop the server, move its old data folder away, and fill a new one:

```sh
knode-cloud restore ~/Backups/knode-cloud
```

The settings are not in the backup. If you had a `knode-cloud.toml`, copy it from the old folder before you
start the server, and keep the same address. Then run `knode-cloud serve`.

Choose the backup before you start it. If you put back one and later another, text written between the two may
be there twice.

- If the backup has a damaged file, restoring stops and names it. Copy that file from another backup, or go
  on without it with `--skip-damaged`: a device that has it sends it again.
- Your devices sign in again by themselves and send what the backup did not have. Text the server had lost
  comes back once, not repeated.
- Let an owner's device sync first, before you change who is in a space. Until it does, someone you took
  out after the backup is in again.
- Make the codes, the invitations and the links again: a restore ends them on purpose.
- Sign out again any device you signed out after the backup, such as one you lost.
- Accounts and spaces that were deleted after the backup are back: delete them again.
- Someone who opened an account after the backup needs a new code, and uses the same recovery phrase.
- What only the server had does not come back, such as a change from a phone lost before any other device
  got it.

## Numbers and alerts

For a server that other people depend on, `metrics_listen` gives totals in the format of
[Prometheus](https://prometheus.io), with nothing about any one person:

```toml
metrics_listen = "127.0.0.1:9464"
```

It is off by default and has no sign-in: never put that address on the internet.
[Running Knode Cloud](https://github.com/knodemd/cloud/blob/main/OPERATING.md) has ready alerts, nightly
backups with systemd and Docker, and what each alert means.
