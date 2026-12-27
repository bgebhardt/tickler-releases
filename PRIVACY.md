# Privacy Policy

**Tickler for Reminders** (the Mac app, the `tickler` command-line tool, and the Tickler app for iPhone and iPad)

Effective December 27, 2026

Short version: **Tickler does not collect your data.** It has no accounts, no analytics, no advertising and no
tracking, and the developer never receives anything about you or your reminders.

## Who is responsible

Tickler is made by Bryan Gebhardt, an individual developer, and is not affiliated with Apple Inc. Questions about
this policy: open an issue at <https://github.com/bgebhardt/tickler-releases/issues>.

## What Tickler works with

Tickler reads and edits the reminders and lists in Apple Reminders. It does this through Apple's EventKit
framework, after you grant access when the app first asks. That data stays on your device, and the developer does
not receive it. Tickler has no server of its own and keeps no copy of your reminders outside Apple Reminders.

You can revoke access at any time in **System Settings → Privacy & Security → Reminders** (Mac) or
**Settings → Privacy & Security → Reminders** (iPhone and iPad).

## What Tickler stores

- **Settings and smart views** (which lists a view combines, its rules, column and sort choices). On the Mac and
  in the command-line tool they live in `~/.config/tickler/config.json`. On iPhone and iPad they live in the app's
  own storage.
- **Small preferences** such as window layout, kept in the app's standard preferences.

None of this is sent to the developer.

## Where data can leave your device

Tickler does not send your data to the developer. These are the only network activities, and each goes to a
party you or Apple control.

1. **iCloud sync of your reminders.** Apple Reminders syncs through iCloud. Tickler is not part of that. It uses
   the same system storage as the Reminders app.
2. **iCloud sync of your Tickler settings.** If you are signed in to iCloud, your settings and smart views are
   kept in Apple's iCloud key-value storage, so they follow you between your own devices. This is stored in your
   iCloud account and is not readable by the developer. You can turn iCloud off for Tickler in your system
   settings.
3. **Web page titles.** When you add a link through the Share extension, Tickler may fetch that web page to read
   its title. This is a plain request to the website you shared, with no cookies and no account. Like any web
   request, the site sees your IP address. Tickler does not do this for private network addresses.
4. **Update checks (Mac only).** The Mac app periodically asks `github.com/bgebhardt/tickler-releases` whether a
   new version exists. GitHub sees the request, as with any download from GitHub, and receives no information
   about your reminders. The App Store and TestFlight handle updates on iPhone and iPad.
5. **Optional AI server.** Tickler has an optional feature that connects to an AI assistant server **that you set
   up and run yourself**. It is off unless you enter a server address in Settings. If you do, Tickler sends the
   reminder details needed for that feature, such as reminder titles, notes and your requests, to the server you
   chose, and shows what comes back. The developer does not operate such a server and receives none of this. What
   that server does with the data is governed by whoever runs it. Tickler stores your access tokens for it in the
   system Keychain.

## What Tickler does not do

- No analytics, crash reporting or usage tracking.
- No advertising and no sharing or selling of data.
- No user accounts or sign-in.
- No contact lists, location, photos, microphone or camera.

## Children

Tickler does not collect personal information from anyone, including children.

## Changes to this policy

If this policy changes, the new version will be posted here with a new effective date, and the change will be
noted in the release notes.

## Contact

<https://github.com/bgebhardt/tickler-releases/issues>
