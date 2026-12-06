# Lumina 0.15.9

Scripture presentation for Windows and macOS. This repository holds the installers
and the update manifest only — the source code is private.

Lumina updates itself: **Settings → Updates → Check now**. The downloads below are
for a first install, or for a machine you would rather update by hand.

## Download

- **Windows** — [Lumina_0.15.9_x64-setup.exe](https://raw.githubusercontent.com/AGerman-Dev/lumina-releases/main/Lumina_0.15.9_x64-setup.exe)
- Windows, MSI installer — [Lumina_0.15.9_x64_en-US.msi](https://raw.githubusercontent.com/AGerman-Dev/lumina-releases/main/Lumina_0.15.9_x64_en-US.msi)
- **macOS**, Apple Silicon and Intel — [Lumina_0.15.9_universal.dmg](https://raw.githubusercontent.com/AGerman-Dev/lumina-releases/main/Lumina_0.15.9_universal.dmg)

The builds are not signed with a paid developer certificate yet, so the first open
needs a nudge: on macOS right-click the app and choose Open, and on Windows choose
"More info" then "Run anyway". Updates installed from inside Lumina are verified
against its own signing key instead, and a download that does not match is refused.

## What changed in 0.15.9

Books with a single chapter can be looked up by verse alone. Obadiah, Philemon, 2 John, 3 John and Jude have only one chapter, so they are usually cited without it. Typing "Jude 3" or "3 John 14" used to open verse 1. It now opens the verse you typed.

- A range works too: "Jude 3-5" puts up verses 3 to 5.
- "Jude 1" still opens the whole book, and "Jude 1:3" works as it always did.
- The Romanian names work the same way: "Iuda 3", "3 Ioan 14".

Lumina now checks for updates and downloads translations from the new home of its download site. Nothing changes on screen, and the old address keeps working for copies that have not updated yet.

## Files

- `Lumina_0.15.9_universal.app.tar.gz` — 7.4 MB
- `Lumina_0.15.9_universal.dmg` — 7.7 MB
- `Lumina_0.15.9_x64-setup.exe` — 3.0 MB
- `Lumina_0.15.9_x64_en-US.msi` — 4.0 MB
