# 13 - Knode on your phone, step by step

> Not released yet: these steps work from the first release on.

From nothing to your notes on your iPhone, and Claude or ChatGPT on your phone answering from them. They
are two separate things: do one, the other or both.

| You want | You need | Time |
|---|---|---|
| [Your notes on your iPhone](#your-notes-on-your-iphone) | Knode and a free Tailscale account on both, or iCloud | 5 minutes |
| [Claude or ChatGPT on your phone to read them](#claude-or-chatgpt-on-your-phone) | A free Tailscale account, and your Mac on | 10 minutes |

Before you start, have Knode on your Mac with your notes in it. See [Install](01-install.md).

## Your notes on your iPhone

### With a code

1. Install [Tailscale](https://tailscale.com/download) on the Mac and on the iPhone, and sign in on both **with the
   same account of your own**, not the network of your work. On
   [its admin page](https://login.tailscale.com/admin/dns), under DNS, turn on **HTTPS Certificates**. It is free for
   personal use.
2. On the Mac, open **Settings > Devices** and choose **Connect a device**. Choose the spaces that go to the phone:
   the ones no agent may read start off.
3. On the iPhone, open Knode and choose **Bring mine from my Mac**, or **Settings > Devices** if you had opened it
   before. Scan the code. It works once, for 10 minutes.
4. Both show the same six digits. Check them, and say yes on the Mac.
5. The iPhone says whose notes they are. Say yes, and your spaces come by themselves.
6. The first time, the Mac shows your **recovery phrase**, 24 words. Write them on paper or save them in your
   password manager. If you lose all your devices, nobody else can give them to you.

Your notes go straight from one device to the other inside your own network, encrypted. Keep Knode open on the
Mac: changes travel while it is awake and both are in the same Tailscale network.

### With iCloud

On a Knode that has iCloud, you need no Tailscale: with the same Apple Account on both, turn on each space in
**Settings > Devices** on the Mac, and choose **Bring mine from my Mac** on the iPhone. Apple cannot read them.

**Check it:** write a note on the Mac and look for it on the iPhone. Then change it on the iPhone and look
at the Mac.

The iPhone has its own copy: your notes are there with the Mac off and with no connection. What you write
meanwhile arrives later.

**To share a space with people outside your network,** use a server that is always on:
see [Your own server](12-your-own-server.md).

## Claude or ChatGPT on your phone

These run on the computers of Anthropic and OpenAI, so they need an address to ask your Mac.
[Tailscale](https://tailscale.com) gives you one, free for personal use. For this you only need it on the Mac, not on
the phone.

### 1. Install Tailscale on the Mac

1. Download it from [tailscale.com/download](https://tailscale.com/download) and open it.
2. Sign in with your own account, such as Google, Apple or GitHub. The first time, this makes a private
   network that is only yours.

**Is Tailscale already there, from your work?** Look at the account in its menu before you go on:

- Do not use the network of a company or of someone else. Whoever runs it decides what it allows, and your
  Mac's address would be under its name.
- Tailscale's app uses one network at a time. You can add your own account in its menu and switch, but
  while you are in yours you are out of the one of your work, and when you go back, Claude and ChatGPT
  cannot reach Knode.
- A network run with Headscale cannot do this: it has no Funnel, the part that gives the address.

### 2. Turn on remote access

1. In Knode, open **Settings > Remote access** and choose **Set up**.
2. Read what becomes reachable and choose **Turn on**.
3. The first time, Tailscale has to allow it: open the page Knode gives you, accept, and choose **Turn on**
   again.
4. Copy the **Address for your agents**. It looks like `https://my-mac.tail1234.ts.net/mcp`.

The name of your Mac is in that address, and it goes in a public list of certificates. Your notes do not. To
use another name, change it in Tailscale before this step.

### 3. Connect Claude

Do this on the computer. The phone gets it by itself.

You only need this for Claude on the web and on your phone. Claude Code, Codex, Cursor and the others on
your Mac connect with one click in Knode, in **Connect Your Agents…**, without an address.

**Use your personal account.** In an account of a company or a team, **Add custom connector** is grey: only its
owner can add one. Click your name on claude.ai to change account. A free account can have one custom
connector.

1. On [claude.ai](https://claude.ai), open the connectors page, choose **Add > Add custom connector** and paste
   the address.
2. Choose **Connect**. A page shows a code such as `K7F-3QX`.
3. Type it in Knode, in **Settings > Remote access**.
4. Choose the spaces it may read. Start with one, and only to read: you can change it later.

**Check it:** on your phone, with Wi-Fi off, ask Claude something that is only in your notes, such as "What
did I decide about the trip? Look in Knode".

### 4. Connect ChatGPT

1. On [chatgpt.com](https://chatgpt.com), turn on **Developer mode** in Settings. OpenAI decides which plans have it.
2. Create an app with the same address and choose OAuth.
3. Connect it, and type the code in Knode as with Claude.

### Keep the Mac awake

Claude and ChatGPT only reach your notes while the Mac is on, awake and connected. To let them in while you are
out, plug it in and turn on **System Settings > Battery > Options > Prevent automatic sleeping on power
adapter when the display is off**. A laptop with the lid closed sleeps all the same.

## Turn it off

- **One AI:** **Settings > Remote access**, then **Revoke**. It is out at once.
- **All of them:** **Turn off** in the same place. Your address stops answering.
- **The iPhone:** **Settings > Devices** on the Mac, then **Remove**. The notes stay on both.

## If it does not work

| What you see | What to do |
|---|---|
| The Mac cannot be reached | Is it awake, and is Tailscale on in both, with the same account? |
| The numbers are not the same | Say no: another device used the code. Start again with a new one |
| The space is not on the iPhone | On the Mac, **Settings > Devices**, turn that space on. Open Knode on both |
| Knode asks for 24 words | It is your recovery phrase. On the Mac, **Settings > Devices**, under Advanced, shows it |
| "Tailscale cannot be used now" | Open Tailscale and check that it is on, and with your own account |
| **Add custom connector** is grey | You are in an account of a company or a team. Change to your own |
| Claude cannot reach Knode | Is the Mac awake? A new address can also take a few minutes to work |
| The code is not valid | It lasts ten minutes. Start again from Claude or ChatGPT |
| It connects, and finds nothing | In **Settings > Agents and access**, check which spaces it may read |

More about each part: [Remote access](09-remote-access.md), [Sync and teams](11-sync-and-teams.md) and the
[iPhone and iPad app](10-ios-app.md).
