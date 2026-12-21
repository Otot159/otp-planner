# OtP – a personal planner for projects, tasks and notes

OtP is a desktop app for keeping track of several projects at once: what is happening today, what each project is waiting for, and the notes that go with it. Everything is stored locally on your computer; nothing is sent to a server (except note text you explicitly send to Claude with **Claude Improve**).

![Overview](docs/images/02-overview.png)

## Contents

- [Install and run](#install-and-run)
- [First start](#first-start)
- [Features](#features)
  - [Overview: projects by day](#overview-projects-by-day)
  - [Task statuses](#task-statuses)
  - [Project status](#project-status)
  - [Daily Focus](#daily-focus)
  - [Tasks and Notes sidebar](#tasks-and-notes-sidebar)
  - [Folders and subfolders](#folders-and-subfolders)
  - [Rich-text editor](#rich-text-editor)
  - [Claude Improve](#claude-improve)
  - [Voice dictation](#voice-dictation)
  - [Export PDF](#export-pdf)
  - [Pomodoro timer](#pomodoro-timer)
  - [Manage projects](#manage-projects)
  - [Backup: Export and Import](#backup-export-and-import)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Where your data is stored](#where-your-data-is-stored)
- [Good to know](#good-to-know)

## Install and run

You need [Node.js](https://nodejs.org) (current LTS version) and Git.

```bash
git clone https://github.com/Otot159/otp-planner.git
cd otp-planner
npm install
npm start
```

### Build a real app (macOS)

To get an app you can keep in your Applications folder and open without a terminal:

```bash
npm run build
```

This creates `dist/OtP-1.0.0-arm64.dmg` (and `dist/mac-arm64/OtP.app`). Open the DMG and drag **OtP** into Applications.

The app is not signed with an Apple developer certificate, so the first time macOS may say it can't check the app. Right-click **OtP** in Applications, choose **Open**, then **Open** again (or allow it in **System Settings › Privacy & Security**).

Windows and Linux builds are configured (`npm run build-win`, `npm run build-linux`) but have not been tested.

## First start

On the first start OtP creates three example projects (**Client A**, **Client B** and **Intern**) so the screen isn't empty. Rename them or add your own (see [Manage projects](#manage-projects)).

![First start](docs/images/01-first-start.png)

## Features

### Overview: projects by day

The **Overview** shows one card per project for the selected day.

- Pick a day in the week bar, or use **‹ ›** to change week and **Today** to jump back.
- Each card shows how many tasks are still open, the project's [status](#project-status) and its tasks for that day.
- Click **+** on a card to add a task, type it and press **Enter**.
- Tasks can have sub-tasks (shown indented, like *Team photos* under *Book photo shoot*).
- Drag cards to change their order. The **⋯** menu on a card lets you edit, archive or delete the project.

### Task statuses

Click the box in front of a task to cycle through its status:

| Box | Status | Meaning |
|---|---|---|
| ☐ | Open | Still to do |
| ✓ green | Done | Finished (crossed out) |
| → orange | Moved | Marked as moved to another day |
| ✕ red | Canceled | No longer needed (crossed out) |

### Project status

Every card has a **Status** field: a short line on where the project stands, e.g. *"Waiting for final copy from marketing."* Click it, type, and click anywhere else to save.

The status is saved for the day you wrote it and **carries forward** to the following days until you write a new one. The card shows when it was last updated (*updated Dec 20*).

### Daily Focus

Below the project cards, **Daily Focus** holds your personal list for the day:

- **To-Do**: small personal to-dos for today (**+ Add**), with a done counter.
- **Supplements**: a daily checklist that repeats every day (vitamins, water, habits). Click **Manage** to set the list once.

### Tasks and Notes sidebar

The sidebar has two areas:

- **Tasks**: larger pieces of work that deserve their own page (a plan, a checklist). Each one can be linked to a project and has a **Mark Done** button. Done tasks are crossed out in the sidebar.
- **Notes**: knowledge you want to keep (meeting notes, research, how-tos). Notes have no done state.

Create one with the **✎** button next to **Tasks** or **Notes**, or with the **+** that appears when you hover a folder.

![Task page](docs/images/04-task-note.png)

### Folders and subfolders

- Click **+** next to **Tasks** or **Notes** to create a folder.
- **Notes folders can contain subfolders**: right-click a notes folder and choose **New subfolder**.
- Right-click a folder to **Rename** or **Delete** it. Deleting a folder never deletes its notes: they move up one level.
- Drag a task or note onto a folder to move it there.

![Folders and subfolders](docs/images/03-sidebar-folders.png)

### Rich-text editor

Every task and note opens in an editor with a toolbar for:

- Headings and text styles, **bold**, *italic*, underline, strikethrough
- Alignment, bullet and numbered lists, indent
- Links, horizontal lines, code blocks, text colour and highlight
- Images (insert, paste or drag in), tables, icons and emoji
- **Focus mode** (full-width writing, `Cmd+Shift+F`)

Changes are saved automatically ("Saved" appears top right).

![Note editor](docs/images/05-note-editor.png)

### Claude Improve

**Claude Improve** sends the current note to Claude (Anthropic's AI) to clean up wording, structure and formatting. You can add your own instructions (e.g. *"make it shorter"* or *"translate to German"*). Claude's version is shown as a proposal, and you decide whether to keep it.

- The first time, OtP asks for your **Anthropic API key** (get one at [console.anthropic.com](https://console.anthropic.com)). It is stored only on your computer.
- Using the API costs a small amount per request, billed by Anthropic.
- Only the note you improve is sent; nothing else leaves your computer.

![Claude Improve](docs/images/07-claude-improve.png)

### Voice dictation

The **microphone** button in the editor records your voice and types it into the note. It uses macOS speech recognition, so it works on **macOS only**, and macOS asks for microphone and speech-recognition permission the first time.

### Export PDF

**Export PDF** in the editor saves the current task or note as a PDF.

### Pomodoro timer

Click **Pomodoro** at the bottom of the sidebar to open a small timer that stays on top of other windows: 25-minute focus blocks with breaks, plus restart and skip buttons.

![Pomodoro](docs/images/08-pomodoro.png)

### Manage projects

**Manage** (bottom left) lists all projects. From there you can:

- **+ New**: add a project with a name and a colour
- **Edit**: rename it or change its colour
- **Archive**: hide a finished project without deleting its history (archived projects can be restored)

![Manage projects](docs/images/06-manage-projects.png)

### Backup: Export and Import

- **Export** saves everything (projects, tasks, notes, folders, daily focus) into one JSON file. Do this regularly as a backup.
- **Import** loads such a file. **Import replaces all current data**, so export first if you want to keep what you have.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `←` / `→` | Previous / next day (when not typing) |
| `T` | Jump to today (when not typing) |
| `Esc` | Close a dialog |
| `Cmd+\` | Show / hide the sidebar |
| `Cmd+Shift+F` | Focus mode in the editor |
| `Cmd+B` / `Cmd+I` / `Cmd+U` | Bold / italic / underline |

## Where your data is stored

All data lives in one file on your computer:

| System | Location |
|---|---|
| macOS | `~/Library/Application Support/otp-planner/dashboard-data.json` |
| Windows | `%APPDATA%\otp-planner\dashboard-data.json` |
| Linux | `~/.config/otp-planner/dashboard-data.json` |

Your Claude API key is stored next to it in `.api-key`. Neither file is part of this repository. **Never commit them**, and don't put an Export file into the project folder.

## Good to know

- **Tasks belong to a day.** Open tasks don't carry over to the next day automatically, and **Moved** only marks a task; it doesn't copy it. Re-add a task on the new day if you still need it.
- **No sync.** Data stays on one computer. Use Export/Import to move it to another machine.
- **Claude Improve** needs internet access and an API key; everything else works offline.
