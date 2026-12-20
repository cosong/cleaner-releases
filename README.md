# Cleaner

A junk cleaner for Windows 10 and 11. It finds temporary files, caches and old
logs, shows what takes up disk space and removes only what you confirm.

## Download

**[Download the latest version](https://github.com/cosong/cleaner-releases/releases/latest)**

On the release page, under **Assets**, pick one file:

- `Cleaner_<version>_x64-setup.exe`: the regular installer, recommended.
- `Cleaner_<version>_x64_en-US.msi`: an MSI package, for managed installs.

The installers are not code signed yet, so Windows SmartScreen may show
"Windows protected your PC". Choose **More info**, then **Run anyway**.

## Updates

Cleaner checks this repository for a newer version, downloads it in the
background and shows **Restart to update** in the title bar. Updates are
signed, and the app installs only the ones whose signature matches.

What changed in each version is on the
[Releases](https://github.com/cosong/cleaner-releases/releases) page and in the
app under **About**.

## What it does

- Cleans Windows temporary files, browser and app caches, developer caches,
  old logs, the previous Windows installation and the Recycle Bin.
- Shows every file before it is removed and asks for confirmation.
- Never touches personal folders, and lets you exclude any file or folder.
- Shows what takes up space on each drive.
- Cleans on a schedule, even when the app is closed.
- Turns programs that start with Windows off and on.
- Comes in 12 languages.

## Problems and ideas

Open an [issue](https://github.com/cosong/cleaner-releases/issues/new). In the
app, **About → Copy problem report** copies the app and Windows versions and
the recent errors, without any personal files; paste it into the issue.

## Support

Cleaner is free. If it helps you, you can support its development at
<https://ko-fi.com/tonyholiday>.

This repository holds only the installers. The source code is not public.
