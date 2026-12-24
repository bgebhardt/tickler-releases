# tickler-releases

Release downloads and update feed for **Tickler for Reminders**, a fast, keyboard-driven
front end for Apple Reminders (macOS app and `tickler` command-line tool).

Requires macOS 14 or later.

## Install the app

1. Download `Tickler-<version>.dmg` from the [latest release](https://github.com/bgebhardt/tickler-releases/releases/latest).
2. Open the DMG and drag **Tickler for Reminders** to **Applications**.
3. Launch Tickler. When it asks for access to Reminders, click **Allow**.

Releases from 0.24.2 onward are signed with Developer ID and notarized by Apple. Older
non-notarized releases, including 0.24.1, may require you to open the app once and then choose
**System Settings → Privacy & Security → Open Anyway**, or clear its quarantine flag with
`xattr -cr /Applications/Tickler.app`.

### Reminders permission

Tickler can't see your reminders until you allow access. If you clicked *Don't Allow*, turn it on in
**System Settings → Privacy & Security → Reminders** and enable Tickler.

## Install the command-line tool (optional)

1. Download `tickler-cli-<version>.zip` from the latest release and unzip it.
2. Move it onto your `PATH`:

   ```bash
   mkdir -p ~/bin && mv ./tickler ~/bin/
   ```

3. Run `tickler` once. It asks for Reminders access separately from the app, and after you allow it,
   it works from any terminal, IDE or script.

The CLI in releases from 0.24.2 onward is notarized. For an older non-notarized download, clear its
quarantine flag once with `xattr -d com.apple.quarantine ./tickler` after unzipping it.

## Updates

The app checks this repo for new versions and offers to install them, so you only need to do the
steps above once. Update integrity is verified with a signing key built into the app.

## Verify a download (optional)

Each release includes `SHA256SUMS`:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```
