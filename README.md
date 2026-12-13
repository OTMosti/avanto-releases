# Avanto

**Your notes, tasks and calendar in one calm, local-first app.**

[Download for Mac and Windows](https://github.com/OTMosti/avanto-releases/releases/latest) · [Norsk](README.no.md)

> [!NOTE]
> Avanto works fully on your own machine for everyone. Sync, sharing and Google, Outlook and iCloud calendars run on a private server and are invite-only for now.

![Avanto with Upcoming, a note in reading view with an embedded note, and the inbox with a notification from Claude](images/overview.png)

Most people keep notes in one app, tasks in another and their calendar in a third, and the day falls apart in between. Avanto puts them on one timeline. Your notes stay plain Markdown files on your own disk, and nothing leaves your machine unencrypted.

## Why Avanto

**One timeline for everything.** Events, tasks and dated notes sit side by side in Upcoming and the week view. Meeting notes link to the meeting, and tasks written in a note show up on the right day.

**Your real calendars, both ways.** Connect Google, Outlook and iCloud, or the Calendar app on your Mac. What you change in Avanto lands in the real calendar, and what changes there shows up in Avanto.

**Your files, not a database.** Open any folder as a room, and every note is a `.md` file you own. Existing Obsidian vaults open as they are: wiki links, embedded notes, aliases, daily notes, callouts, properties, Tasks-style due dates and simple Dataview lists. Avanto doesn't add its own fields to your files.

**Safe when files change from outside.** If a room folder is a git repository, Avanto shows **Pull changes** when there are new commits, and you can clone a repository straight into a new room under **Settings → Git**. Before a pull, and whenever several notes change from outside, Avanto makes a restore point. **Changes in the room** shows what changed since then, note by note, and lets you undo one note or everything. Folders and notes you mark **Make read-only** can't be edited, moved or deleted until you unlock them.

**Sync you don't have to trust.** Rooms, attachments and note history sync between devices end-to-end encrypted, so the server only stores data it can't read. Your settings and layout can follow your account the same way. Anything marked “Only on this device” never leaves the machine at all.

**Share a room, not your whole life.** Invite people to a single room, comment right on the text, and see who's responsible for what. Replies to your comments land under **Inbox → Notifications**. Every note keeps its history, so you can compare and restore earlier versions, and notes and folders can be moved or copied between rooms.

**Reminders that arrive.** On Mac and Windows, Avanto keeps running in the background when you close the window and shows reminders for events and tasks as system notifications. On a phone, reminders come as push notifications (this needs a sync sign-in), with the text encrypted on your own devices.

**Read, not just edit.** Switch a note between **Edit** and **Read** to see it as finished text without Markdown symbols. Tables can hold Excel-style formulas, **Linked from** shows every note that points here, and the text size can be changed per device (`⌘+` / `⌘−`).

**Let Claude help, on your terms.** Claude Desktop and Claude Code can work in your rooms through a local MCP server. Under **Settings → AI access** you choose Off, **Can read** or **Can read and change** for each room, and **Hide from AI** keeps chosen folders out of sight. Everything Claude changes or comments is logged and can be undone, and **Install in Claude Desktop** sets it up with one click. It all runs on your own computer, and nothing is sent to Claude until you ask.

**Type it the way you'd say it.** “Lunch with Sara tomorrow at 12”, “Gym every mon and thu”, “Review thursday in 2 weeks”. Avanto finds the date, time and repetition, and you can undo the guess.

**Built for the keyboard.** `⌘K` searches or creates anything, `/` inserts blocks, `?` lists every shortcut, `G T` opens today's daily note, `⌥⌘E` switches to reading view, and focus mode (`⌥⌘F`) hides everything but the text. On Windows, use `Ctrl` for `⌘` (reading view is `Ctrl+Alt+R`).

![The week view with events from several calendars and tasks](images/calendar.png)

![Claude replying to a comment on a sentence in a note](images/comments.png)

![Settings → AI access with access per room and the log of changes from Claude](images/ai-access.png)

_Screenshots use made-up demo data._

## Install

Get the latest version from **[Releases](https://github.com/OTMosti/avanto-releases/releases/latest)**.

| System | File |
| --- | --- |
| Mac (Apple Silicon and Intel) | `Avanto_x.y.z_universal.dmg` |
| Windows 10 and 11 | `Avanto_x.y.z_x64-setup.exe` (or `.msi`) |

The other files (`.sig`, `.tar.gz`, `latest.json`) are used by automatic updates and aren't needed to install.

### Mac

1. Open the `.dmg` and drag Avanto to Applications.
2. The first time, macOS says the app can't be opened because it isn't signed by Apple. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
3. If macOS says the app is “damaged”, run this in Terminal and try again:

   ```sh
   xattr -cr /Applications/Avanto.app
   ```

### Windows

1. Run the `setup.exe`.
2. If Windows shows “Windows protected your PC”, click **More info** and then **Run anyway**. The warning appears because the app isn't signed with a paid certificate.

### Browser and phone

Avanto also runs in the browser at **[app.avanto.page](https://app.avanto.page)**, with a simpler layout on phones. Rooms there are stored in the browser. On iPhone and iPad, tap **Share → Add to Home Screen** and open Avanto from there to get reminders as push notifications.

## Updates

Avanto checks for new versions at startup and every six hours, and asks before installing. You can also check under **Settings → About Avanto → Check for updates**. Updates are signed, and the app only installs files signed with Avanto's own key.

## Your data

- Everything is stored on your machine first. Avanto works without an account and without a network.
- You can export a room as a zip, with attachments and optionally versions, under **Settings → Data**.
- Sync, sharing and calendar connections go through a private sync server and need a sign-in. Only invited accounts can sign up for now. The server address can be changed under **Settings → Sync**.
- Avanto is an early personal project. Keep a copy of anything important.

The source code is private. This repository only holds the installers.
