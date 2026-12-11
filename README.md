# Avanto

**Your notes, tasks and calendar in one calm, local-first app.**

[Download for Mac and Windows](https://github.com/OTMosti/avanto-releases/releases/latest) · [Norsk](README.no.md)

> [!NOTE]
> Avanto works fully on your own machine for everyone. Sync, sharing and Google, Outlook and iCloud calendars run on a private server and are invite-only for now.

![Avanto with Upcoming, a note and the inbox side by side](images/overview.png)

Most people keep notes in one app, tasks in another and their calendar in a third, and the day falls apart in between. Avanto puts them on one timeline. Your notes stay plain Markdown files on your own disk, and nothing leaves your machine unencrypted.

## Why Avanto

**One timeline for everything.** Events, tasks and dated notes sit side by side in Upcoming and the week view. Meeting notes link to the meeting, and tasks written in a note show up on the right day.

**Your real calendars, both ways.** Connect Google, Outlook and iCloud, or the Calendar app on your Mac. What you change in Avanto lands in the real calendar, and what changes there shows up in Avanto.

**Your files, not a database.** Open any folder as a room, and every note is a `.md` file you own. Existing Obsidian vaults open as they are: wiki links, callouts, properties, Tasks-style due dates and simple Dataview lists. Avanto doesn't add its own fields to your files.

**Sync you don't have to trust.** Rooms sync between devices end-to-end encrypted, so the server only stores data it can't read. Anything marked “Only on this device” never leaves the machine at all.

**Share a room, not your whole life.** Invite people to a single room, comment right on the text, and see who's responsible for what. Every note keeps its history, so you can compare and restore earlier versions.

**Type it the way you'd say it.** “Lunch with Sara tomorrow at 12”, “Gym every mon and thu”, “Review thursday in 2 weeks”. Avanto finds the date, time and repetition, and you can undo the guess.

**Built for the keyboard.** `⌘K` searches or creates anything, `/` inserts blocks, `?` lists every shortcut, and focus mode (`⌥⌘F`) hides everything but the text.

![The week view with events from several calendars and tasks](images/calendar.png)

![A comment thread on a sentence in a note](images/comments.png)

![The same note in focus mode](images/focus.png)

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

## Updates

Avanto checks for new versions at startup and every six hours, and asks before installing. You can also check under **Settings → About Avanto → Check for updates**. Updates are signed, and the app only installs files signed with Avanto's own key.

## Your data

- Everything is stored on your machine first. Avanto works without an account and without a network.
- Sync, sharing and calendar connections go through a private sync server and need a sign-in. Only invited accounts can sign up for now. The server address can be changed under **Settings → Sync**.
- Avanto is an early personal project. Keep a copy of anything important.

The source code is private. This repository only holds the installers.
