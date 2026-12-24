<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Tickler for Reminders app icon">

# Tickler for Reminders

**Process your reminders at the speed of thought.**

A fast, keyboard-driven Mac app and command-line tool for Apple Reminders.
No account, no database, no sync service. It works on the reminders you already have.

[**Download for macOS**](https://github.com/bgebhardt/tickler-releases/releases/latest) ·
[Install](#install) ·
[Quick start](#quick-start) ·
[Keyboard shortcuts](#keyboard-shortcuts) ·
[Command line](#command-line)

![macOS 14+](https://img.shields.io/badge/macOS-14%2B-blue)
![Notarized](https://img.shields.io/badge/signed-notarized%20by%20Apple-success)
[![Latest release](https://img.shields.io/github/v/release/bgebhardt/tickler-releases?label=latest)](https://github.com/bgebhardt/tickler-releases/releases/latest)

</div>

---

## Why Tickler?

Apple Reminders syncs everywhere and has great Siri support, but clearing an inbox in it means a lot of
clicking. Tickler keeps Reminders as your store and replaces the slow part: **getting through your list.**

Select a reminder. Press `d`, type `fri 3pm`, press Enter. Press `l`, type `nw`, press Enter, and it moves to
*Next Week*. Press `x`. Done. Every action is one or two keys, and every one can be undone.

Because Tickler reads and writes Reminders through Apple's own EventKit, **everything you do shows up in
Reminders.app and on your iPhone immediately**, and the other way around. You can stop using Tickler any day
and lose nothing.

## Highlights

- **⌨️ Keyboard first.** Set dates, priority and lists, rename, complete and delete without touching the mouse.
  A cheat sheet is always one `?` away.
- **🗓 Dates in plain English.** `fri 3pm`, `+3d`, `next mon morning`, `eom`, `jan 5`, `in 2 weeks`.
  A live preview shows how Tickler read what you typed.
- **🔍 Smart views.** Combine several lists with filter rules, like smart playlists in Music. Put *Inbox + Now*
  in a single **Process** view, or build *Overdue*, *This Week*, *Important*, or anything else you like.
- **⚡ Quick capture from anywhere.** Press **⌃⌥N** in any app to open a small floating window. Paste, type,
  press ⌘↩, and you're back to work.
- **🔀 Move in one step.** A fuzzy list picker (`nw` finds *Next Week*) or drag rows onto a list in the sidebar.
- **↩️ Undo everything.** ⌘Z and ⇧⌘Z work on every edit, including moves, dates and adds. Edits apply to the whole
  multi-selection.
- **🙈 Notes stay out of the way.** Hidden until you press Space. A details pane (`i`) shows every field when
  you want it.
- **✅ Finished items stay in view.** Completed reminders remain visible, struck through, so a slip is one `x`
  away from being fixed. A *Recently Completed* list keeps the rest.
- **📐 Sortable, resizable columns** that remember how you like them, per view and per list.
- **🤖 A real CLI.** The same features from Terminal, with `--json` output and stable exit codes, ready for
  scripts and AI agents.
- **🔄 Automatic updates.** The app checks this repo and installs new versions with a signature check.

## Install

Requires **macOS 14 (Sonoma) or later**.

1. Download `Tickler-<version>.dmg` from the [**latest release**](https://github.com/bgebhardt/tickler-releases/releases/latest).
2. Open the DMG and drag **Tickler for Reminders** to **Applications**.
3. Launch it and click **Allow** when it asks for access to Reminders.

Releases from 0.24.2 onward are signed with Developer ID and **notarized by Apple**, so they open without
warnings. Older non-notarized releases, including 0.24.1, may need **System Settings → Privacy & Security →
Open Anyway**, or `xattr -cr /Applications/Tickler.app`.

If you clicked *Don't Allow* by mistake, enable Tickler under **System Settings → Privacy & Security →
Reminders**.

### Command-line tool (optional)

The app includes the `tickler` command: open **Settings → Advanced** and click **Install**. On a machine
without the app, download `tickler-cli-<version>.zip` from the latest release, unzip it, and put it on your
`PATH`:

```bash
mkdir -p ~/bin && mv ./tickler ~/bin/
```

Run `tickler` once to grant it Reminders access. The CLI holds its own permission, so after that it works from
any terminal, IDE or script.

## Quick start

Tickler leaves your Reminders lists alone and adds **views** on top of them. The defaults suit a time-horizon
setup (*Inbox / Now / Soon / Next Week / Someday*), but they work with any lists.

| View | Shows |
|---|---|
| **Process** | Inbox + Now, newest first: everything to sort out, in one place |
| **Today** | Everything in Now, plus anything due today or overdue |
| **Overdue** | Past-due reminders from every list |
| **This Week** | Due in the next 7 days, including overdue |
| **Important** | Medium and high priority |

A typical session: open **Process**, select the top item, then triage with one key at a time.

```
d  →  fri 3pm  →  ↩     schedule it
l  →  now      →  ↩     move it to Now
x                       mark it done
n                       add a new reminder
```

After each move or completion, the selection jumps to the next item, so clearing a list is a steady rhythm of
keystrokes. Make a mistake? **⌘Z**.

Create your own views with the **+** next to *Views* in the sidebar. A view is a name plus rules (list, due date,
priority, text, has notes) matched by *any* or *all*, with a live count as you build it.

## Keyboard shortcuts

Select one or more rows (⇧-click or ⌘-click for several). Everything below applies to the whole selection.

| Key | Action | Key | Action |
|---|---|---|---|
| `d` | Set a date | `x` or ⌘↩ | Done / reopen |
| `t` / `m` | Due today / tomorrow | `n` or ⌘N | New reminder |
| `]` `[` | Due ±1 day | `g` | Go to a list |
| `}` `{` | Due ±1 week | `w` | Move to your Waiting list |
| `p` then `0`–`3` | Priority: none, low, medium, high | `Space` | Show or hide notes |
| `l` | Move to another list | `i` | Show or hide details pane |
| `e` | Rename | ⌘F | Search the current view |
| `⌫` | Delete (asks first) | ⌘⇧F | Search all reminders |
| ⌘Z / ⇧⌘Z | Undo / redo | `?` | Full cheat sheet |

**Quick add from any app:** ⌃⌥N (change it in **Settings → General**).

### Dates

| You type | You get |
|---|---|
| `tom`, `fri`, `next fri` | Tomorrow, the next Friday, the Friday of next week |
| `+3d`, `2w`, `in a week` | Three days, two weeks, a week from now |
| `jan 5`, `1/5/27`, `2027-01-05` | Exact dates; no year means the next one |
| `3pm`, `15:30`, `noon`, `eod` | Times; a time that's passed means tomorrow |
| `fri 3pm`, `tomorrow at 9`, `next mon morning` | Combined |
| `none`, `clear`, `-` | Remove the date |

A reminder with a time also gets a matching alert, so a notification fires.

## Command line

Everything the app does, from the terminal:

```bash
tickler                              # the default view
tickler list Process                 # a saved view
tickler list Now Soon                # several lists combined
tickler list --all --due overdue     # filter across everything
tickler lists                        # lists with open counts

tickler add "Send Alex my resume" --due "fri 9am" -p high --list Now -n "PDF in Drive"
tickler edit 627c08 --due tom        # IDs: the 6-character code shown by `list`
tickler move 627c 1a2b --to Now
tickler done 627c                    # --undo reopens it

tickler date next fri 3pm            # test the date parser
```

Add `--json` to any command for machine-readable output. Exit codes are stable (`0` OK, `2` bad input, `3` no
Reminders access, `4` not found, `5` ambiguous ID), which makes `tickler` a safe tool for scripts and AI agents.

## Your data and privacy

- Tickler has **no database, no account and no server.** It reads and writes Apple Reminders directly, through
  the same system API other Reminders apps use.
- Nothing about your reminders leaves your Mac through Tickler. Syncing is done by iCloud, exactly as it is today.
- Settings and views live in `~/.config/tickler/config.json`, shared by the app and the CLI. They can optionally
  sync between your devices through iCloud.

## Good to know

Apple's EventKit API doesn't expose a few Reminders features, so Tickler can't see or change them: tags, flags,
subtasks (they appear as ordinary reminders), sections, list groups, Apple's own smart lists, manual sort order
and attachments.

**Delete is permanent**: EventKit has no *Recently Deleted*. Tickler asks first, and `x` (done) or moving to a
*Someday* list is almost always what you want.

## Updates and verification

The app checks this repo for new versions and offers to install them; updates are verified against a signing key
built into the app. Every release includes `SHA256SUMS` if you'd like to verify a download by hand:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

---

<div align="center">

**[Download the latest release →](https://github.com/bgebhardt/tickler-releases/releases/latest)**

</div>
