<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/logo-liggende-mork.svg">
    <img src="logo/logo-liggende-lys.svg" alt="Avanto" height="96">
  </picture>
</h1>

**Your notes, tasks and calendar in one calm, local-first app.**

[Download for Mac and Windows](https://github.com/OTMosti/avanto-releases/releases/latest) · [Norsk](README.no.md)

> [!NOTE]
> Avanto works fully on your own machine for everyone. Sync, sharing and Google, Outlook and iCloud calendars run on a private server and are invite-only for now. You can join the waitlist from the app.

![Avanto with Upcoming, a note in reading view with an embedded note, and the inbox with a notification from Claude](images/overview.png)

Most people keep notes in one app, tasks in another and their calendar in a third, and the day falls apart in between. Avanto puts them on one timeline. Your notes stay plain Markdown files on your own disk, and sync between devices is end-to-end encrypted.

## Why Avanto

**One timeline for everything.** Events, tasks and dated notes sit side by side in Upcoming and the week view. Meeting notes link to the meeting, and tasks written in a note show up on the right day.

**Your real calendars, both ways.** Connect Google, Outlook and iCloud, or the Calendar app on your Mac. What you change in Avanto lands in the real calendar, and what changes there shows up in Avanto.

**Your files, not a database.** A space in Avanto is an ordinary folder, and every note is a `.md` file you own. Existing Obsidian vaults open as they are: wiki links, embedded notes, aliases, daily notes, callouts, properties, Tasks-style due dates and simple Dataview lists. Avanto doesn't add its own fields to your notes. Move or rename a note in Finder or File Explorer, and it keeps its comments, icon and color.

**Built to look after your text.** Almost everything can be undone or brought back. Every note has versions you can compare and restore, deleted notes wait in **Recently deleted**, and on Mac and Windows Avanto makes restore points and a daily zip copy of each space you open. If many files are added or moved at once in a synced space, sync pauses and asks you first.

**Works alongside git.** Clone a repository as a new space, or connect a single folder to one under **Folder settings**. Avanto tells you when there is something new, and you pull when you want, with a restore point made first. What you change yourself, you still commit and push with git.

**Sync that can't read your notes.** Spaces, attachments and note history sync between devices end-to-end encrypted. The server can see who is in a space, and when and how much is stored, but not what you write. A folder marked **Only this device** is never sent to sync at all.

**Share a space, not your whole life.** Invite people as editors or readers, write in the same note at the same time, comment right on the text and mention people with `@`. For each folder you can choose who sees it: everyone in the space, only you, or the people you pick. Replies to your comments land under **Inbox → Notifications**.

**Reminders that arrive.** On Mac and Windows, Avanto keeps running in the background when you close the window and shows reminders for events and tasks as system notifications. On a phone, reminders come as push notifications (this needs a sync sign-in), with the text encrypted on your own devices.

**Read, not just edit.** Switch a note to reading view to see it as finished text without Markdown symbols. Tables can hold Excel-style formulas, templates give new notes a starting point, and **Linked from** shows every note that points here. Choose between several light and dark themes, and set the text size per device (`⌘+` / `⌘−`).

**Let Claude help, on your terms.** Claude Desktop and Claude Code can work in your spaces through a local MCP server. Under **Settings → Claude and AI** you choose Off, **Can read** or **Can read and change** for each space, and folders marked **Hidden from AI** stay out of sight. What Claude changes or comments is logged for 30 days and can be undone one change at a time. The server runs on your own computer, and what Claude reads is only sent to Claude when you ask it to do something.

**Type it the way you'd say it.** “Lunch with Sara tomorrow at 12”, “Gym every mon and thu”, “Review thursday in 2 weeks”. Avanto finds the date, time and repetition, and you can undo the guess. It works in English and Norwegian, like the rest of the app.

**Built for the keyboard.** `⌘K` searches or creates anything, `/` inserts blocks, `G T` opens today's daily note, and focus mode hides everything but the text. `?` lists every shortcut, and you can change them. On Windows, use `Ctrl` for `⌘`.

![The week view with events from several calendars and tasks](images/calendar.png)

![Claude replying to a comment on a sentence in a note](images/comments.png)

![Settings → Claude and AI with access per space and the log of changes from Claude](images/ai-access.png)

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

Avanto also runs in the browser at **[app.avanto.page](https://app.avanto.page)**, with its own layout for phones. Spaces there are stored in the browser, and folders on your disk, git and Claude access need the Mac or Windows app. On iPhone and iPad, tap **Share → Add to Home Screen** and open Avanto from there to get reminders as push notifications and so that Safari doesn't clear data you haven't used for a while.

## Updates

Avanto checks for new versions at startup and every six hours, and asks before installing. You can also check under **Settings → About Avanto → Check for updates**. After an update, **What's new** shows what changed. If you use several computers with sync, update them all around the same time. Updates are signed, and the app only installs files signed with Avanto's own key.

## Your data

- Everything is stored on your machine first. Avanto works without an account and without a network.
- The daily copy goes in the folder “Avanto backups” in your home folder. You can move it or turn it off, export a space as a zip and restore a whole space under **Settings → Backup**.
- Sync, sharing and calendar connections go through a private sync server and need a sign-in. New accounts are let in from the waitlist. The server address can be changed under **Settings → Advanced**.
- Avanto is an early personal project, and the encryption hasn't been reviewed by an outside party yet. Keep your own copy of anything important.

The source code is private. This repository only holds the installers.
