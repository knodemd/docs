# 19 - Move from ChatGPT to Claude without losing your memory or your chats

Two things move separately: what ChatGPT remembers about you, which Claude can import, and your past
chats, which it cannot. Knode keeps those chats where Claude, ChatGPT and other AIs can search them.

> Not released yet: arrives with v0.1.

## 1. What ChatGPT remembers about you

You do not need Knode for this. In Claude, open Settings, choose to import your memory and follow the steps: Claude
gives you a message for ChatGPT, and you paste back the answer. Read it first, and take out what you do not want
to bring.

## 2. Your past chats

1. In ChatGPT, open Settings > Data controls > Export data. A link comes by email.
2. [Install](01-install.md) the `knode` command, and give it the file as it comes:

   ```sh
   knode init Memory
   knode import ~/Downloads/chatgpt-export.zip
   ```

3. Connect Claude, and open a new chat:

   ```sh
   knode connect claude-desktop
   ```

   For Claude Code it is `knode connect claude-code`. For claude.ai and your phone, use
   [remote access](09-remote-access.md).
4. Ask it something only your old chats know, such as "which hotel did ChatGPT suggest in Lisbon?".

Keep the export until you have checked that what you need is there.

## If you keep using both

Connect both to the same memory, and what you tell one the other can find: see
[One shared memory](14-shared-memory.md). ChatGPT needs [remote access](09-remote-access.md), and OpenAI
decides which plans can add it.

## What does not move

- **Custom GPTs.** Copy their instructions into a Claude project.
- **Images and files of your chats.** Knode marks where they were, and does not bring them.
- **ChatGPT's memory** may not be in the export, so do step 1 before you close the account.

To go the other way, from Claude to ChatGPT, export from Claude in Settings > Privacy > Export data and
import that file with the same command.
