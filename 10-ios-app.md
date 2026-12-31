# 10 - iPhone and iPad app

> Not released yet: this page describes the app as it is in the code.

Read, search and write your spaces on an iPhone or iPad with iOS 26 or later, save into them from any app, and record voice notes and meetings that become text on the device. The app is in English and Spanish, with one interface that follows light and dark and the size of text you set in iOS.

A space stays on its device until you turn on sync in **Settings > Devices**: with a code that your Mac shows, through iCloud, or through a server, which also lets you share a space. See [Sync and teams](11-sync-and-teams.md).

## Start

The first time, Knode explains what it does and asks for your name. It is optional, and it is written in the history of every note you change. You can change it later in Settings.

Then you choose where your notes start:

- **Start a new space**: give it a name. It is on this device.
- **Bring mine from my Mac**: for a space you already have on another device.
- **Someone invited me**: for a link to a space of someone else.

Knode makes an empty space, **Personal**, on a new device. If you bring another one where you can write, the empty one goes, unless you wrote in it or changed its name or icon.

The name of the space at the top is a menu: change space, make a new one, or open Settings.

Knode opens where you left it, on the same note. Hold its icon to start a note, a search or a voice note.

## Write

- Tap the pencil for a new note, or tap the text of a note to start writing there.
- Notes are Markdown. The bar over the keyboard has headings, bold, lists, tasks, links and attachments. The marks of the lines you are not in turn quiet, and pictures show under the line that names them.
- Type `[[` to link another note: Knode offers titles as you write.
- Without a title, a note takes one from its first line, and it follows the line until you leave the note or write a title.
- Notes save by themselves, also while you type without a pause.
- A short line stays a line when you read the note; text wrapped by hand flows again. Lists inside lists keep their level.
- Tapping a link to a note that does not exist starts it. It is kept once you write something in it.
- Add files from the bar over the keyboard. Knode shows while it adds them, and says which ones could not be added. To take one out, hold it and choose **Remove**.

### If a note can't be saved

When the space can't take a change, for example because the device is full, Knode tells you, keeps your text on the device and tries again by itself, also after you close the app. A bar at the top shows how many notes are waiting, with **Try Again**.

If something else wrote to the note while you were typing, such as the transcript of a recording, both are kept.

## Find

Search looks at titles and text in the whole space. Accents and capitals don't matter, and the last word can be half typed. Search by meaning is off until you turn it on. When nothing is found, Knode offers to create a note with that title.

Recent groups notes by day. Projects and tags are in the sidebar: on an iPhone, go back from the list to reach it.

Pull the list down to sync now.

### Projects

- **Move a note**: open its menu and choose **Move to Project…**. Pick a project, make a new one, or choose **No project**. The note leaves the project it was in. **Undo** takes it back.
- **Rename or delete a project**: hold it in the sidebar. Deleting a project does not delete its notes: they stay in the space, outside it.

### Search by meaning

Search finds notes by their words from the first moment. Turn on search by meaning and it also finds
notes by what they are about: look for "dinner ideas" and find a recipe that never says dinner, also
when the note is in another language. Both searches are ranked together, as on the Mac.

It works on the device. What you write and what you search never leave it.

**Turn it on** in **Settings > Search by meaning > Turn On and Download**. Knode downloads a search
model once, 488 MB, from huggingface.co: the same one the Mac app uses, checked before it is used. It
takes about 250 MB on the device and is not in your backups.

- The download waits for Wi-Fi unless you turn on **Use mobile data too**.
- It goes on with Knode closed. You can stop it and continue later from where it was.

**Your notes are indexed** while Knode is open, and now and then while the device charges, when iOS
allows it. Until a note is indexed it is found by its words, and the results say how many still wait.
**Settings > Search by meaning** shows how far each space is. Indexing pauses in Low Power Mode, when
the device is hot or short of memory, and while you record.

Each device indexes its own copy: sync does not carry the index, so a new device starts from zero.

**Turn it off** with **Turn Off and Delete the Model**. It frees the space of the model; your notes
stay as they are and search is by words again.

Saving from other apps with Share does not use the model: what you save is indexed the next time
Knode opens.

## Save from any app

Tap Share in any app and choose **Knode**. Pick the space and the project, and add a note if you like.

| What you share | What it becomes |
|---|---|
| Text or a link | One note, with where it came from |
| A photo | A photo of its own, with its date and place; the text in it is read on the device |
| Audio or video | A recording of its own, turned into text on the device |
| Any other file | An attachment in a note |

Files over 100 MB are not kept, except video and audio, of which Knode keeps the sound. If some of the items can't be saved, the form says how many were, for example "3 of 4 saved", and offers only the others again.

If Knode is not in the list, tap **More** at the end of the row of apps and turn it on.

## Record

Tap the microphone and choose a voice note or a meeting. The first time, Knode explains that you must ask everyone before recording them. Nothing is recorded until you start it, and a red bar shows for as long as it records, over every screen.

- Recording goes on with the screen locked or another app in front.
- The Lock Screen and the Dynamic Island show that Knode records and for how long, with buttons to pause, go on, and stop and save.
- A control starts a voice note: add it to Control Center or to the Lock Screen.
- With Knode away, a notification tells you when a recording stopped by itself, could not be saved, or has its text ready.
- A call pauses it. It goes on afterwards when iOS allows it; if not, a notification tells you it is paused.
- The sound and the text stay on the device. The first time, Knode may need to download the language from Apple.
- You can't play audio in a note while you record.
- If you record with Granola on your phone, you can keep doing it: [connect Granola on your Mac](04-mac-app.md#meetings-from-granola), and with [sync](11-sync-and-teams.md) its meetings are on your iPhone too.
- If a recording can't go into its space, its sound stays on the device. It is listed under **Record**, where you can share it, try again or delete it.
- If the app ends in the middle, what was recorded is saved the next time you open it.

Where the device can't turn a recording into text, the note stays with its sound.

### Better transcripts

You need to download nothing: Apple's speech recognition, on the device, writes your recordings. When you record a meeting, Knode offers a download of about 21 MB that tells the voices apart, as **Speaker 1**, **Speaker 2** and so on. If you record often, **Better transcripts** makes fewer mistakes and knows about 100 languages, for about 575 MB. Both come once, from huggingface.co, and run on the device: what is said never leaves it.

- The large download goes on with the app closed, over Wi-Fi unless you turn on **Use mobile data too**. What you record meanwhile is written down when it is ready.
- A long meeting takes a while. Keep Knode open, or leave the device charging: it goes on where it was.
- **Settings > Better transcripts** turns it on or off and deletes the models.

### From an Apple Watch

Knode on an Apple Watch with watchOS 26 or later records without taking out the iPhone. It comes with the iPhone app: if it is not on the watch, install it from the **Watch** app.

Tap **Voice note** or **Conversation** to start. The first time, Knode reminds you to ask everyone. Recording goes on with your wrist down, and **Stop** saves it. If the space has projects, choose one before you start.

- **It goes to your iPhone by itself**, and there it becomes text like any other recording. With the iPhone far away or off, it waits on the watch and goes when they meet again. The watch deletes it only once the iPhone has it.
- **Where it goes**: choose the space on the iPhone in **Settings > Apple Watch**.
- **Faster**: add Knode to your watch face to open it, or its control to Control Center to start a voice note at once. In Shortcuts it is **Record a voice note**.
- A long recording takes some minutes to arrive over Bluetooth, and iOS decides when it is turned into text with Knode closed. Open Knode on the iPhone to have it sooner.
- It records what the microphone of the watch hears. It cannot record phone calls.

## Undo and history

Swipe a note to delete it, and tap **Undo** to take it back. **Recently Deleted** keeps the others: tap one to read it, and **Bring Back** to have it again. To erase one for good, swipe it, or open it and tap **Erase for good**; Knode asks first, because nothing brings it back. On your other devices, and on those of the people in the space, it moves to Recently Deleted for 30 days. In a space with other people, only its owners and admins can erase for good. In a note, **More > History** shows every version, who wrote it and when, and brings any of them back.

## With a keyboard on iPad

| Keys | |
|---|---|
| Command-N | New note |
| Shift-Command-N | New space |
| Shift-Command-R | Record |
| Command-F | Search |
| Command-E | Read or edit |
| Command-1, 2, 3 | Recent, All Notes, Recently Deleted |
| Command-, | Settings |

## Privacy

Knode for iPhone and iPad needs no account and sends nothing anywhere by itself. With sync, your spaces leave the device encrypted. Search by meaning only downloads its model. Pictures in a note that point to a web address are shown as links and never loaded. Agents, capture and Knode Service are not on iPhone and iPad.
