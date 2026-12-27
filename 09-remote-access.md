# 9 - Remote access: claude.ai, your phone and ChatGPT

Agents that run on your computer, such as Claude Code, use Knode directly. Agents that run elsewhere,
such as claude.ai, Claude on your phone and ChatGPT, need an address on the internet. Remote access
gives your Knode one. It is off until you turn it on, and it is free.

For the whole way from nothing, one step at a time, see
[Knode on your phone](13-knode-on-your-phone.md).

## What becomes reachable

- One address, such as `https://your-mac.your-tailnet.ts.net/mcp`. Anyone can open it, and it shows
  nothing about your notes to anyone you have not approved.
- The connection is encrypted up to your computer. Knode has no server in the middle.
- Each agent you approve sees only the spaces you choose, to read or to read and write.
- What an agent reads goes to its provider, such as Anthropic or OpenAI, as with any agent.

It works while your computer is on, awake and connected to the internet. When it sleeps, the agent
says it cannot reach Knode.

The public port exists only while Knode listens behind it: Knode takes it away when you turn remote
access off, when its service stops and when another program holds its port, and publishes it again
when it starts.

**After a crash.** If Knode is killed or the computer loses power, Knode cannot take the public port
away, and Tailscale keeps it, also after a restart of the computer. Until Knode runs again, the
address still leads to a port of your computer where nobody answers. Another program or another
user of the same computer could take that port and receive what your approved agents send, their tokens
included. The next start of Knode closes this: it takes the port back, or removes the public one if it
cannot. If Knode starts at login (`knode service install`), that is a moment. If you will not start
it again, run `knode service stop`, which also removes the public port, or
`tailscale funnel --https=443 off`, with the port of your address if it has another one.

## Turn it on

1. Install [Tailscale](https://tailscale.com/download) 1.98.9 or later, open it and sign in. It is
   free for personal use. Use your own account, not the network of your work, and not one run with
   Headscale, which has no Funnel.
2. In the Mac app, open **Settings > Remote access** and choose **Set up**. Or run
   `knode remote setup`.
3. Read what becomes reachable and choose **Turn on**.

The first time, Tailscale may ask you to allow Funnel for your tailnet: Knode gives you the page to
open. Knode adds one public port and changes nothing else in Tailscale. If 443 is in use, it takes
8443 or 10000.

**With another proxy.** Any `https` proxy or tunnel to `http://127.0.0.1:47821` works, if it keeps the
`Host` header and sets `X-Forwarded-For` to the address of the caller: `knode remote setup --url
https://knode.example.com`. Without `X-Forwarded-For`, all callers share one limit, and one stranger
can use it up. Knode does not control your proxy: stop it when you turn remote access off or do not
run Knode, or another program that takes the port gets what your agents send. If TLS ends on a company's
server, as with most tunnels, that company can read what passes.

## Connect Claude

1. Copy the address from **Settings > Remote access** or `knode remote status`.
2. On claude.ai, open **Settings > Connectors**, choose **Add custom connector** and paste it.
3. Choose **Connect**. A page shows a code such as `K7F-3QX`.
4. Type the code in **Settings > Remote access**, or run `knode remote approve K7F-3QX`.
5. Choose what it may do in each space and approve it. The page goes back to Claude by itself.

The connector then works in Claude on your phone and in the desktop app, with the same account.

## Connect ChatGPT

On chatgpt.com, turn on **Developer mode** in Settings, create an app with the address, choose OAuth and
connect. The code works as above. OpenAI decides which plans have it.

## Other agents

Knode signs in public clients, with PKCE. An agent whose metadata document only allows a key
(`private_key_jwt`) or a secret is refused, and the page says so.

## Only type codes you asked for

A code is for the agent that opened the page. Type one only if you have just opened that page
yourself. If somebody sends you a code, do not type it: it would let them in.

The name shown is what the program says of itself, and letters of other alphabets can look the same.
Trust the site it belongs to, when Knode shows one, and the fact that you opened the page.

## What approving means

- **Read only stops changes, not leaks.** A note with hostile text can ask an agent to send what it
  reads elsewhere with its other tools. Share only the spaces it needs. A reader also sees the history
  of those spaces, with the names of the people and agents in it.
- **An agent that may write can leave instructions in notes** that an agent on your computer, which may
  have a terminal, reads later. Give write access only where you would trust that.

## See and remove agents

**Settings > Remote access** and `knode remote list` show each agent, its spaces and when it was last
used. Their names in Knode start with `remote-`, such as `remote-claude`, and no agent of your computer
can have such a name. The Claude on your computer and the one elsewhere are two agents, with their own
keys and spaces. **Revoke**, or `knode remote revoke remote-claude`, puts it out at once. Its changes stay in the history
under its name. You can change its spaces in **Settings > Agents and access**.

## Commands

| Command | What it does |
|---|---|
| `knode remote setup` | Explains, asks, and turns it on. `--url` for your own proxy, `--port` for another local port, `--yes` not to ask |
| `knode remote status` | Whether it is on, and the address |
| `knode remote on`, `knode remote off` | Turn it on as it was, or off. `off` takes the public port away, asks Tailscale whether it is gone and keeps the agents you approved. If it cannot tell, it says so and fails |
| `knode remote list` | Requests waiting for you, and agents connected |
| `knode remote approve <code>` | Lets an agent in. `--read <space>` and `--write <space>`, or it asks |
| `knode remote deny <code>` | Refuses a request. `--all` refuses all that wait |
| `knode remote revoke <agent>` | Removes an agent |

## What a remote agent cannot do

It has the same tools as a local one, except that it cannot attach a file by its path on your
computer, nor run the setup guide. It can attach a file by sending its content, up to about 6 MB.

## If it does not work

- **Claude cannot reach the server**: check that the computer is awake and that `knode remote status`
  says it is on. A new Tailscale address can take a few minutes to work everywhere.
- **"Agents cannot reach this address yet"**: Tailscale is not running. Open it; Knode tries again by
  itself.
- **"Its public port may still be there"**: Tailscale did not answer when you turned remote access off.
  Open it; Knode tries again, or see `tailscale funnel status`.
- **"No request shows that code now"**: codes last ten minutes. Start again from the agent.
- **You are asked to connect again**: the agent was not used for 60 days, was revoked, or a token was
  used twice, which Knode treats as stolen.
