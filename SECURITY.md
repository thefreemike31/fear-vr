# Security and privacy

F.E.A.R. VR runs locally inside the 32-bit F.E.A.R. process and submits frames
to the active OpenXR runtime. The mod and launcher have no telemetry,
advertising, account system, background service, driver, firewall changes, or
antivirus exclusions.

## Launcher updates

Starting with v1.9.1, opening the **F.E.A.R. VR** launcher checks GitHub over
HTTPS for the latest public release. Choosing **Update** downloads the release
ZIP from the project's GitHub repository. The launcher checks its SHA-256
against the digest in GitHub's release metadata before extracting it and
starting Setup. Setup then checks the included payload again before installing.

## What runs when you start the game

The modded game client loads `fearvr_bridge.dll` inside F.E.A.R. The bridge
hooks Direct3D 9 presentation in the game process to send VR frames to OpenXR.
Setup runs separately when you install, upgrade, recover, or uninstall.

On the first normal Steam VR launch, the launcher prepares the supported
`FEAR.exe` for up to 4 GB of address space on 64-bit Windows. It verifies the
original and prepared hashes and keeps the original beside the game as
`FEAR.exe.fearvr-memory-original`. The uninstaller can restore that backup.
GOG already supports the larger address space. The player guide explains how
to restore the original and opt out. [Steam memory recovery](TROUBLESHOOTING.md#steam-memory-preparation)

## Setup and recovery

The included native **F.E.A.R. VR Setup.exe**:

- accepts only verified GOG or original Steam `FEAR.exe` files, preserving the
  original game executable and GOG graphics loader;
- verifies the package manifest against the identity compiled into Setup and
  checks every payload file against that manifest;
- stages and re-verifies files before installation;
- backs up every replaced file and records exact hashes;
- rolls back a failed install and retains recovery snapshots if rollback cannot
  finish; and
- preserves modified managed files under `FEAR-VR-Install/preserved-files`
  before an upgrade or uninstall, then restores original files or removes files
  created by the mod. Saves and profiles are kept;
- installs the included graphics bootstrap and exact-hash input polling fix on
  Steam. GOG does not receive the Steam input DLL. Other conflicting loaders
  remain rejected.

An update can reopen the launcher after Setup finishes. Start the game from the
launcher when you're ready. For a protected game folder, you can run Setup
as administrator. If setup is interrupted, reopen it for the same game folder
and choose **Recover interrupted setup** before retrying. Keep its recovery
backups until recovery succeeds.

## Package verification

The v1.9.1 Setup and launcher are unsigned. You can compare the ZIP against
the SHA-256 published with the release to verify that it matches the official
download. Antivirus results are a separate check. The bridge, launcher, and
DxWrapper are PE32/x86 binaries with ASLR and DEP/NX enabled. GameClient and
GameServer retain the original Visual C++ 7.1 compatibility toolchain and do
not advertise those modern PE mitigations; do not mix this mod with untrusted
mods, maps, archives, or saves.

## Antivirus blocks

If your antivirus blocks a file, keep protection enabled and report the mod
version, exact filename, antivirus product, and detection name. Include the file
SHA-256 if it's available. The v1.9.1 Setup is the exact sample shown in the
[VirusTotal report for v1.9.1 Setup](https://www.virustotal.com/gui/file/5569859aa2472854d760b3127c2d7c15ffb57e669299f3edcb4b03170499cec0/detection).
See [download troubleshooting](TROUBLESHOOTING.md#download-or-antivirus-problem)
for help finding the detection details.

## Diagnostics

Normal player launches keep verbose developer diagnostics disabled. Read
**TROUBLESHOOTING.md** for the logs to provide when reporting a problem.
Logs can contain local filesystem paths. If support separately requests a crash
dump, it can also contain process memory and player names. Review diagnostic
files and share them privately only when requested.

Report suspected security problems privately and include the exact release name
and ZIP checksum. Do not attach crash dumps or private filesystem paths to a
public issue.
