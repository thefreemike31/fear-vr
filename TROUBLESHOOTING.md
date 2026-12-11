# Troubleshooting F.E.A.R. VR v1.9.1

Start with the checks below, then use the section matching the actual symptom.
Current [installation](INSTALLATION.md), [controls](CONTROLS.md),
[calibration](CALIBRATION.md) and [known limitations](KNOWN-LIMITATIONS.md) are
maintained separately. Old release notes describe historical behavior.

[Start with these checks](#start-with-these-checks) · [Download or antivirus problem](#download-or-antivirus-problem) · [Launcher error or game only on the monitor](#launcher-error-or-game-only-on-the-monitor) · [Weapon, reload, holster, or interaction problem](#weapon-reload-holster-or-interaction-problem) · [No bHaptics feedback](#no-bhaptics-feedback) · [Collect logs without Discord](#collect-logs-without-discord)

## Start with these checks

1. Use the verified GOG or Steam base game on Windows 10/11. Confirm it works without
   the VR mod. The verified Extraction Point expansion is available in beta when installed in the main game folder.
2. Download the official ZIP and extract the entire archive into a new
   folder. Keep **setup-files** beside Setup. See [the download steps](INSTALLATION.md#download).
3. Open **F.E.A.R. VR** from the Desktop or Start menu shortcut created by Setup,
   or open **F.E.A.R. VR.exe** in the installed game folder.
4. Connect and wake the headset and both controllers before launching. Choose
   either VDXR or SteamVR using [the connection instructions](INSTALLATION.md#connect-the-headset).
5. For a clean baseline, remove independently added overlays/wrappers using
   their own uninstall instructions. Do not delete DLLs from the official mod
   package. Keep optional Flashlight Shadows off while isolating a problem.

| Symptom | Start here |
| --- | --- |
| Launcher reports a blocked or missing update file | [Launcher update was interrupted](#launcher-update-was-interrupted) |
| Defender blocks the mod, or Setup says a file is missing | [Allow the official mod](#download-or-antivirus-problem) |
| Install/upgrade/recovery error | [Setup](#setup-stops-or-recovery-fails) |
| Steam memory preparation or VR startup handoff error | [Steam startup](#steam-startup-or-handoff-failure) |
| Launcher error or monitor-only game | [Startup](#launcher-error-or-game-only-on-the-monitor) |
| SteamVR: headset audio, picture only on monitor | [VIVE OpenXR layers](#steamvr-audio-in-the-headset-game-only-on-the-monitor-vive-layers) |
| Always starts flat despite correct VR setup | [ReShade OpenXR conflict](#always-starts-flat-reshade-openxr-conflict) |
| Black, frozen, boxed, or distorted image | [Headset image](#black-frozen-boxed-or-distorted-headset-view) |
| Missing controller input or pause | [Controllers](#controllers-menus-or-pause) |
| Bad fit or missing calibration room | [Calibration](#calibration-or-player-height) |
| Reload, draw, ladder, or interaction failure | [Interactions](#weapon-reload-holster-or-interaction-problem) |
| Stutter or low frame rate | [Performance](#performance-and-recurring-stalls) |
| Game exits unexpectedly | [Crashes](#crash-or-repeatable-campaign-failure) |
| Missing/wrong audio | [Audio](#audio) |
| Still stuck | [Logs and report template](#collect-logs-without-discord) |

## Download or antivirus problem

**Some players have had Windows Defender block or remove mod files. Allowing
the mod resolved one reported installation failure.** This does not happen on
every PC; a detection still needs to be checked against the official download.

Typical symptoms include a disappearing ZIP or launcher, or Setup reporting
**Cannot verify file** / **Expected a regular file** for **F.E.A.R. VR.exe**.
Antivirus can interfere with both the extracted package and the temporary copy
Setup creates inside the game folder. These errors alone do not prove antivirus
is responsible.

### Launcher update was interrupted

If the updater says a file was blocked or disappeared during an update, open
**Windows Security > Virus & threat protection > Protection history** and check
for a detection at the same time with the matching filename. A missing-file
message can have other causes. Keep protection enabled and save the exact error
text. The updater explains whether it stopped before installing or rolled back
changes. If there is no detection and retrying fails, use the verified ZIP and
Setup from the official release page.

### Allow the official mod in Windows Defender

1. Use only [the official GitHub release](https://github.com/thefreemike31/fear-vr/releases/latest).
   [Compare the ZIP's SHA-256](INSTALLATION.md#download-and-verify) with the
   published checksum. A match verifies the download's identity, not an
   antivirus verdict. Do not allow a mismatched or unofficial download.
2. Open **Windows Security > Virus & threat protection > Protection history**.
   Expand the event and check that **Affected items** names the official mod
   ZIP or a file in its extracted package or your F.E.A.R. game folder.
3. If you trust that verified download and choose to allow it, use **Actions >
   Allow on device**, when offered. If it is quarantined, choose **Restore**;
   Defender may detect it again, in which case review that event and choose
   **Allow on device**. Button names depend on the event's current status.
4. Close Setup and **extract the entire ZIP again into a fresh folder**, keeping
   **setup-files** beside **F.E.A.R. VR Setup.exe**. If the ZIP itself was removed,
   download it again and verify it first. Rerun Setup. Allowing a detection does
   not automatically repair an already incomplete extraction.

If Defender keeps removing verified mod files during extraction or installation,
you can use a **targeted folder exclusion**: **Virus & threat protection > Manage
settings > Exclusions > Add or remove exclusions > Add an exclusion > Folder**.
Choose the dedicated folder where you will extract this mod; if the blocked
path is inside the installed game, also choose that specific F.E.A.R. game
folder. Then extract again and retry Setup. Excluded folders are not scanned
by Defender's real-time protection, so use them only for trusted files. Never
exclude an entire drive, all Downloads, or every EXE/DLL, and leave protection
enabled. Remove the temporary extraction-folder exclusion after installation;
you can remove any exclusion from the same screen when it is no longer needed.

Manual checksum comparison is an optional download check. The `.sha256` file and `Get-FileHash` verify the ZIP; they do not restore
missing files. An unsigned-publisher/SmartScreen warning is a separate issue.
If you are still stuck, the threat name and affected path are useful in a
GitHub issue, but no extra report is needed once your problem is solved.

Microsoft help: [Protection history and restoring files](https://learn.microsoft.com/en-us/defender-endpoint/restore-quarantined-files-microsoft-defender-antivirus)
and [antivirus exclusions](https://support.microsoft.com/en-us/defender/antivirus-and-antimalware-software-faq).

## Setup stops or recovery fails

Read the complete error. Close F.E.A.R., check the selected folder contains the
base game's **FEAR.exe**, verify the archive, and extract it again into a new
folder if its contents are incomplete. Use the new Setup's **Upgrade** action
for an existing installation. Unsupported executable errors require a verified original GOG or Steam
base-game executable, not bypassing the check.

For access-denied errors in a protected folder, close Setup and run that same
Setup as administrator. For a locked-file error, close the game and any tool
using the named file before retrying. Do not repeatedly overwrite it by hand.

If Setup reports an interrupted operation, select **Recover interrupted setup**
for the same game folder, then retry. If recovery says a file changed afterward
or a backup is damaged, preserve the error and **FEAR-VR-Install** folder and
open a GitHub issue. Do not delete state/receipt files or recovery snapshots.

## GOG: Setup says another mod loader is present: dinput8.dll

The original GOG input wrapper is required and is preserved by the current
installer. Its presence does not mean another mod is installed. An obsolete
installer may reject it; use the complete **v1.9.1** package.

If you moved your original file to bypass that warning, close F.E.A.R., restore
that same `dinput8.dll` to the GOG game folder and install v1.9.0. If it is lost,
repair the game through GOG, then reinstall the VR mod. Do not substitute a DLL
from a download site or the Steam edition. Unknown or modified loaders still
need their own uninstall instructions or a clean supported installation.

If frame times still worsen after restoring the original wrapper and updating,
report that separately with your mod version, runtime and logs. A performance
fix has not been confirmed for that report.

## Launcher error or game only on the monitor

1. Confirm you launched **F.E.A.R. VR.exe** beside the installed game.
2. Check that the headset and controllers track in your connection software.
3. With **Virtual Desktop + VDXR**, select VDXR in Streamer and close SteamVR.
   With **Steam Link/SteamVR**, start SteamVR first and use a build with Win32
   OpenXR support. If discovery fails, set SteamVR as OpenXR runtime and restart it.
4. Preserve **FEARVR-Launcher.log** and **FEARVR-Startup.log**, if present, from
   the game folder. Read the last error and selected runtime. A flat view can
   mean module/bridge initialization failed; it does not prove a wrong runtime.
5. If it mentions a missing/invalid JSON manifest or runtime DLL, repair/update
   the selected runtime and reselect it in the runtime's own settings. Do not
   edit the JSON or point the game at an arbitrary DLL.
6. Remove any custom launch shortcut/environment override that you knowingly
   added for an old beta, then retry the normal executable. Do not change
   machine environment variables or registry keys you do not recognize.

Normal and administrator launcher startup are supported with the matching
bridge. An error requesting a matching bridge means reinstall/upgrade the
complete package; mixing older DLLs will not repair it. Meta Link and Air Link
remain unsupported even if SteamVR is running.

### SteamVR: audio in the headset, game only on the monitor (VIVE layers)

A Valve Index player confirmed that disabling conflicting VIVE OpenXR API
layers restored VR. The game had appeared on the monitor with audio in the
headset, but OpenXR initialization failed before headset detection. This was
a software-layer conflict on that PC, not evidence that the Index cannot work.
It does not establish official Index validation or explain every monitor-only launch.

**Try this if VIVE layers are installed:**

1. Close F.E.A.R. and preserve **FEARVR-Launcher.log** and **FEARVR-Startup.log**
   from the failed attempt.
2. Open **SteamVR Settings > OpenXR > Manage OpenXR API Layers**.
3. Note their current settings, then temporarily disable **VIVE hand tracking**,
   **VIVE facial tracking**, and **VIVE SRWorks**, if listed.
4. Restart SteamVR, then launch **F.E.A.R. VR.exe** again.

These layer settings can affect other OpenXR applications too. Restore the
previous settings if the test does not help, or when another application needs
those features. If the entries are absent or VR still fails, report that and
share the new logs with personal paths removed. Do not delete DLLs or registry
keys to follow this fix.

For reference, the affected player's launcher selected SteamVR's Win32 runtime
and loaded the VR bridge, but reported the three VIVE layer DLLs as
`missing or not Win32`. The startup log stopped at `xrCreateInstance` with
error `-32` (`XR_ERROR_FILE_ACCESS_ERROR`). That error alone does not identify
the offending file; the successful retry after disabling the layers confirmed
the workaround for this player. ReShade was already bypassed in that run.

### Always starts flat: ReShade OpenXR conflict

**If you launch F.E.A.R. VR.exe and the game always stays on the monitor despite
a working headset/runtime setup, check for a ReShade OpenXR layer left by another
game or tool.** A player reported that disabling its 32-bit registration fixed
this problem. It is one possible cause, not a fix for every flat launch.

1. Close F.E.A.R. and any other running VR games.
2. Press **Windows + R**, type **regedit**, and press Enter. Approve the Windows
   administrator prompt.
3. Paste this exact path into Registry Editor's address bar and press Enter:

   ```text
   HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Khronos\OpenXR\1\ApiLayers\Implicit
   ```

4. In the right pane, look for a **REG_DWORD** entry named:

   ```text
   C:\ProgramData\ReShade\ReShade32_XR.json
   ```

   The installation path can differ; identify the **ReShade32_XR.json** entry.
   If the key or that entry is absent, stop here and return to the startup
   checks above. Do not create it or change other layers.
5. Right-click the **Implicit** key in the left pane and choose **Export** to
   save a backup. Note the ReShade entry's original value. Double-click that
   entry in the right pane and set **Value data** to **1**, then click **OK**.
   **0 enables the layer; 1 disables it.** If it is already 1, it is already
   disabled and this particular workaround adds nothing.
6. Close Registry Editor. Fully exit **Virtual Desktop Streamer** from its PC
   system-tray icon, reopen it, and reconnect the headset. If using SteamVR,
   restart SteamVR instead. Launch **F.E.A.R. VR.exe** again.

This disables that ReShade OpenXR layer for **other 32-bit OpenXR applications
on this PC too**. To undo it, restore the entry's original value (normally
**0**) and restart your VR connection software. If it does not help, undo the
change before trying another fix. Change the registry value only; do not delete
the JSON file or the whole registry key, and do not change **ActiveRuntime**.

The enable/disable values follow the [Khronos OpenXR loader specification](https://registry.khronos.org/OpenXR/specs/1.1/loader.html#windows-manifest-registry-usage).

## Steam startup or handoff failure

**“Steam memory preparation could not verify the game.”** The launcher recognized
the Steam installation. It stopped before changing **FEAR.exe** because it never
received a verified result from the game's input component.

**“Steam did not complete the VR startup handoff.”** The launcher asked Steam to
start F.E.A.R. and waited for the mod inside the game to acknowledge its VR
settings. That acknowledgement never arrived. If Steam showed a prompt, include
its exact text in your report.

For either error, save the logs **before pressing Play again**. In the normal
**F.E.A.R. VR** launcher, click **Open log folder**, or open the game folder directly.
Copy **FEARVR-Launcher.log** and **FEARVR-Startup.log** from that attempt. Send
the copies with the error and the mod version, even if the startup log contains
only launcher messages. If you saw both errors on different attempts, say which
one the saved logs are from.

If the launcher specifically says the folder is **not registered with Steam**,
open the base game's installed folder through Steam and select that folder in
Setup. If Setup names a conflicting loader, follow that mod's removal instructions.
Steam file verification can leave extra mod DLLs in place.

## SteamVR runtime-selection edge case

Some startup environments supply SteamVR's 64-bit OpenXR runtime to this
32-bit game. In **v1.9.0 and later**, the launcher checks that selection and uses a valid neighboring 32-bit
SteamVR runtime. Missing or invalid counterparts produce a repair message before
the game starts; repair/update the SteamVR installation and retry. Do not point
the game at a 64-bit runtime or change global settings just to work around this.

The maintainer accepted this correction after affected-user confirmation.
This does not establish every headset/runtime combination. Other valid custom 32-bit runtime selections remain selected.
If startup still fails, preserve the same-run launcher/startup logs and report the
headset, connection method, selected runtime and exact error. This fix does not
resolve every possible SteamVR launch problem.

## Steam memory preparation

The first normal launch of the Steam main game prepares the verified original executable
for up to 4 GB of address space on 64-bit Windows, then starts VR automatically.
Allow that one-time process to finish. Keep **FEAR.exe.fearvr-memory-original**
beside FEAR.exe; it is the original backup. No separate 4 GB patch or EchoPatch
installation is required. GOG's executable stays unchanged.

If preparation fails, follow the [Steam startup log steps](#steam-startup-or-handoff-failure).

The current uninstaller restores the original when its verified backup exists.
Before downgrading to a pre-memory-support installer, uninstall the current mod
with its own uninstaller, then install the older package. Steam Verify Files can restore the original; normal
VR startup will prepare it again unless the disabled flag is present.

Point of Entry passed owner tests on Virtual Desktop and SteamVR, but this is
not a universal memory fix. Keep render resolution reasonable and report the
level, settings and repeat rate for remaining failures. The game stays 32-bit.
A known native cleanup crash after choosing Quit predates this change and is
still unresolved; report it separately from an in-game crash or loading failure.

### Optional rollback to the original Steam executable

Use this only if you want to turn off automatic memory preparation for future
launches. Close the game and launcher, open PowerShell in the installed game
folder and run this once.

```powershell
& '.\F.E.A.R. VR.exe' --restore-memory
```

If the executable was prepared, the launcher restores it from the verified
backup. If it is already original, it stays in place. On success the launcher
creates **fearvr-memory-disabled.flag** and exits. For the next play session,
open **F.E.A.R. VR** normally. To enable preparation again, remove just
**fearvr-memory-disabled.flag** from the game folder.

## Black, frozen, boxed, or distorted headset view

First note whether audio and the game process continue and whether the runtime
dashboard still works. If the dashboard also fails, restore the headset/runtime
connection before relaunching the game. A lost runtime session may require a
full game restart.

Restore **Options > VR Settings > Headset Display** to **100% View Width**,
or use **Restore Display Defaults**. Projection follows the headset automatically. Turn
off optional Flashlight Shadows while isolating the issue. If it began after
a resolution change, quit and relaunch; render-resolution settings apply next launch.

If opening a SteamVR dashboard caused it, close the dashboard and allow focus
to return. Persistent black imagery after focus returns needs a report with
the runtime version, transition, and logs. Do not repeatedly change unrelated
calibration settings. Include the exact mod version in the report; older builds
may still show a Projection Mode selector.

## Controllers, menus, or pause

Wake both controllers before launching. Check tracking in the runtime first,
then open **Controller Layouts.html** from the ZIP or **FEAR-VR-Install**. The
runtime can emulate a different mapping profile from the controller's name.

Use **Controls & Layout > Button Layout / Remap > Restore This Layout** to undo
an accidental remap. Check **Weapon Hand** and **Movement Stick** separately.
Runtime/system buttons may never reach the game. For SteamVR Touch pause,
press **Right A + Left X together**. The suggested Index equivalent is
**Right A + Left A together**.

If tracking works but the game reports no usable controller profile, provide
the exact headset, controller, runtime, and detected profile. Non-Touch profiles
have not all been tested on physical hardware.

## Stuck at Press any key to continue

Release both triggers, then press either trigger once the continue prompt is
ready; pointing at it is unnecessary. If an old build loses its pointer or
controller updates here, upgrade to **v1.9.0**. In a current build, report the
runtime/controller profile and preserve the same-run logs if the problem remains.

## Weapon, reload, holster, or interaction problem

**Slow support grip after drawing/switching:** upgrade to v1.8.3. Support can
engage during the draw, including after switching away from Physical Weapons.
Reloads and hands already holding another object still take priority.

**Invisible held gun or aiming that follows your head:** upgrade the complete
v1.8.3 package. This adds model/muzzle recovery and prevents invalid firearm
shots from falling back to head aim. If it persists, preserve
`FEARVR-Weapons.log` from the game folder alongside the launcher/startup logs.
Include the handling mode, weapon, whether it is visible while holstered, and
whether changing modes helps. A hardware name alone does not identify the cause.

**Grip & Holsters** intentionally disables weapon-button cycling and the wheel.
Draw from the body slots, or select **Classic Sticky** if you want tap/wheel
selection. A stowed gun does not respond to Reload in Grip & Holsters.

In **Sticky & Holsters**, release Grip after drawing; the weapon remains held.
Press that hand's Grip again from any position to store it. In **Physical Weapons**,
releasing Grip away from a compatible free holster deliberately drops the gun.
Returns now accept a wider approach and brief small overshoots, with a pulse
confirming stow. Check the selected mode first if a weapon drops unexpectedly. An occupied or
incompatible slot cannot accept it. Mixed firearm dual wielding is not supported.

For an empty single pistol, complete the magazine step and pull the slide using
the free hand. Dual pistols use hip reloads. In the other modes, a long Reload
hold can discard one pistol from a pair; use a short tap for ordinary reload.

For invisible body weapons, set **Immersion & Interaction > Visible Holstered
Weapons** to Yes. No hides the models; slots and reload interactions still exist.
If a draw/pouch is uncomfortable, adjust its location in calibration.

Check reserve ammo and whether the current weapon is waiting for a chamber,
bolt, or rack action. Keep the support grip held while completing a physical
pull, and move relative to the gun. Follow the weapon's tutorial card. A full,
stowed, or reserve-empty gun may correctly have no reload card. Enable tutorial
hints if needed; starting New Game resets lesson progress, but loading does not.

If a second hand used to reverse a door on first touch, upgrade to the complete
1.8 package. For a stopped-door retry, withdraw and deliberately push again;
resting contact does not retrigger it. Locks and scripts still apply.

For pickups and grip-based ladders, clear occupied hands and try a fresh Grip
close to the interaction. In Joystick ladder mode, use the movement stick and
center it before re-engaging. Sustained tracking loss can release a ladder anchor; brief recovery
does not guarantee every headset avoids the original issue. Decorative props
are not all interactive. If a particular grate, enemy, door, ladder endpoint,
or weapon fails consistently, report that exact object/location and whether
save/reload or a turret/cutscene transition changes it.

## Improved Sights look different or aim feels offset

Improved Sights by **Eskess (`.eskess`)** are **off by default** because their
changed sight picture needs recalibration. Try **Aiming & Crosshair > Weapon
Sights > Improved**, then **Calibration & Body Fit > Advanced Sight Alignment**.
Calibration displays the selected version. Switch live without a game restart;
finish an active reload/pump if the change is waiting. Sight alignments are shared
between versions, so changing back also merits an aim check. Do not reset all
calibration just to change sight models. [Full guide](CALIBRATION.md#stock-and-improved-sights).

The missing-weapons bug from preview live-toggle builds is fixed in the current release.
If it recurs, report the weapon, Stock/Improved direction, held/holstered state
and whether a reload was underway.

## Calibration or player height

Follow [Calibration](CALIBRATION.md). Choose the correct **Play Position**, check
the runtime floor, and adjust one feature at a time. Hand fitting, weapon grip,
and sight direction are separate settings. Use their individual resets before
discarding all calibration.

The main-menu calibration room, required material, and references are included.
If the room fails to load, reinstall/upgrade using the complete official ZIP;
do not use an old developer shortcut. Calibration during a campaign stays in
that level. If Continue or a campaign save behaves incorrectly afterward,
preserve the saves and report the exact steps rather than repeatedly saving over them.

## Full body, calibration, kick and slide

Install or upgrade with the complete v1.8.2 package so all body meshes are installed. If the
body is hidden, check **Immersion & Interaction > Visible Body**; a saved Off is
preserved. Use **Calibration & Body Fit > Fit Visible Body** for proportions and
reach. The calibration mirror includes the head. Exit fitting with X on
Touch to restore normal weapon selection. See the [fitting guide](CALIBRATION.md#full-body-ik-and-fit-visible-body).

Kick uses a second up flick during a real jump; holding up or walking off a ledge
does not qualify. Slide requires forward movement held and two down flicks within
about half a second while grounded. Use the jump/turn stick, which changes with
Movement Stick/Southpaw. A single down remains crouch; ease the stick back between
flicks. See [controls](CONTROLS.md#flying-kick-and-slide). Report the exact gesture,
handedness, movement-stick setting, terrain and whether slow motion was active.

Padlock/glass strikes and close door touch follow physical contact; native locks and
unbreakable story objects still apply. Report the level and exact object if a
strike fails. Auto Pickup and red-ladder follow-ups have offline coverage but
remain without a focused headset result; do not assume every ladder is fixed.

## Tutorial cards repeat or will not disappear

Cards finish after their action succeeds or ten seconds of
visible gameplay; you do not need to spend a grenade, medkit or ammunition.
Continue, loading and settings preserve progress. An older lost completion flag
can cause a one-time repeat after updating. New Game and tutorial replay reset
progress intentionally; Tutorial Cards can disable the cards entirely.

## Physical gun disappears, chest ammo is rejected, or pistol pairing fails

Upgrade to **v1.8.2**. Ammo pickup now preserves the physically held gun, and
ordinary weapon selection requires you to stow or release it first. For chest
intake, hold or holster an owned matching firearm and release a separate spare
gun at the chest. A slotless borrowed gun alone does not qualify. A full reserve
leaves the spare intact; unused rounds remain after partial intake.

For found-plus-owned dual pistols, grab the found pistol and draw your stored
one. If you already own two, the unused original stays holstered while you borrow
the third. Release the borrowed pistol before reloading or switching weapons.
If an issue remains, report handling mode, hand, held/holstered guns, reserve and
magazine counts, and whether it followed save/load or rapid releases.

## No bHaptics feedback

Check that bHaptics Player is running and your supported wearable is connected,
then enable **VR Settings > bHaptics > Wearable Feedback**. Check Master, the
device switch/strength and the relevant Effect Strength. Resume gameplay with
the game focused; pause/loading deliberately suppress output. Controller
Vibration does not control the wearables.

For X40, X16, Air or older supported arm/head devices, upgrade to **v1.8.2**.
v1.8.0's device filter could exclude a connected wearable that Player recognized.
The heartbeat starts at 40 displayed health; heal above 40 to stop it. For
experimental hands/gloves, check the matching Sleeve control; feet use Vest.
The recorder overlay does not display these additional peripheral outputs.
Use one connected device per body region; an old disconnected pairing can stay.
See the [supported families and testing limits](INSTALLATION.md#bhaptics-wearables).

Install the complete update so `fear-vr/haptics` and its runtime dependency are
present. If feedback remains absent,
share the same-run startup log privately through the launcher's **Open log
folder** action. Never include account credentials or personal keys.
The log now distinguishes Player connection, readiness, unsupported layouts and
multiple devices at one position, and includes the outgoing motor-array sizes.
An initial readiness message while starting does not by itself mean gameplay
feedback has failed; include the later lines from the same run too.

## OBS capture window

Choose **16:9 - cropped view** or **Native - full view** in the launcher,
then **Play in VR**. In OBS use **Game Capture > Capture specific window >
F.E.A.R. VR Capture (FEARVR-Capture.exe)**. There is no separate OBS checkbox.
Follow the [step-by-step guide](INSTALLATION.md#recording-with-obs).

- **No mirror/source:** Off is headset-only. Select Cropped or Native before the
  next launch. Closing the mirror requests normal game shutdown; restart through the launcher.
  If the helper is missing, upgrade the complete package.
- **Side bars:** Native preserves the full eye, whose aspect may differ from
  16:9. Use Fill for a centered widescreen crop, or match your OBS canvas to Native.
- **Unexpected crop/stretch:** reset the source transform, remove old cropping,
  then Fit to Screen. Fill intentionally crops the eye to 16:9 without stretching;
  select Native if you need the whole eye. Neither changes headset framing.
- **Alt-Tab or control problem:** update all launcher/bridge/helper files together.
  The mod retains VR activity while Windows focus moves. Report edition, runtime,
  mirror mode and the action that fails if it persists.
- **Blank window after quitting:** The current release fixes the hidden original game window
  reappearing at shutdown. A separate native exit crash has previously been
  observed and is not claimed fixed. If it recurs, include the launcher log and
  Windows Application error details; distinguish it from the blank-window issue.
- Make a short recording, including audio, before a long take. Compare a fresh
  launch with **Off - headset only** if investigating capture-related performance.

## Desktop mirror resize and fullscreen

Use resize/maximize, **F11** or **Alt+Enter**, and **Escape** to restore.
**16:9 - cropped view** controls framing, not fullscreen. **Native - full view**
keeps the full eye; Off remains headset-only. Closing the mirror requests normal
game shutdown. The separately observed native exit crash is not fixed by this update.

## Performance and recurring stalls

1. Turn off optional Flashlight Shadows and separately added capture/injection overlays.
2. Use a comfortable refresh rate your PC can sustain; 90 Hz is a useful baseline
   where supported. In SteamVR, begin with per-application resolution at 100%.
3. Check **Headset Display** for the mod's render resolution and actual per-eye
   target. Runtime scaling and mod scaling compound. Lower mod resolution if
   GPU/memory pressure is high, then restart the game to apply it.
4. On a laptop, connect power and verify that the game uses the discrete GPU.
5. Note whether the stall coincides with saving/loading, happens at regular
   intervals, or worsens over time. Compare one changed setting per run.

Desktop mirror resolution is not the per-eye render size. The game is 32-bit;
more system RAM does not remove its process address-space limit. Capture guards
bound some application polling, but do not establish that every periodic stall
is fixed. Report CPU, GPU/VRAM, RAM, resolutions, refresh rate, and timing.

## Steam input fix

Setup installs the mod's own `dinput8.dll` only on Steam. It reduces legacy HID
device polling while keeping keyboard, mouse and OpenXR input available. The
owner reported smoother gameplay, including slow motion; it does not fix long
Steam level loads or promise a particular frame rate on every PC.

Legacy flat-game gamepads/joysticks are filtered while this fix is enabled.
If you need them or want to compare behavior, close the game and create an empty
file named `fearvr-hid-off.flag` beside **FEAR.exe**. Check that Windows has not
added `.txt`. Remove that flag to re-enable the fix on the next launch. No Windows
device needs disabling. `FEARVR-Input.log` records the selected mode and limited
enumeration counts; it does not list device names.

Do not copy this DLL to GOG or replace it with another input wrapper. Setup and
the launcher accept only this release's verified Steam input fix; other loader
conflicts still require a clean installation. Uninstall restores the original
files or removes the input DLL when Setup created it.

## Language import and reset

Follow the [complete tutorial](INSTALLATION.md#import-game-text-and-voices).
Use the current **v1.9.1** package; obsolete import restrictions do not apply.
Use your original language DVD/ISO and the **1.08 patch in that same language**.
All language editions are intended to work in theory; only Spanish is officially
tested. Other languages are not rejected merely for being non-Spanish.

Mount one F.E.A.R. ISO as a DVD drive before importing; the file picker asks for
the updater EXE, not the ISO. Eject other F.E.A.R. discs. All cabinet files must
be available. Damaged/incomplete archives, missing update archives and unsupported
cabinet formats are refused before replacing game language data. A valid checksum
does not identify the spoken language: choose a matching disc and patch yourself.

Keep **FEAR-VR-Language** and its backups. Close the game and use **Reset language**
before switching languages. Existing Spanish-import backups remain restorable.
If import was interrupted or reset is refused, keep the backups and exact error;
do not delete the recovery folder or manually mix archives. Report edition,
source media, patch version and the shortest reproduction steps.

Import/reset preserves saves and calibration. Launcher UI language is independent.
Spanish GOG gameplay was officially tested; Steam Spanish VR, other real-language
media and full-campaign coverage remain unverified.

## Quit looks normal but Windows records a crash

A known native cleanup fault can be recorded after the visible game window has
closed. It predates 1.8 and remains unresolved. A normal-looking exit and a
Windows crash record can therefore describe the same run. Report the faulting
module/exception and same-run logs; distinguish this from an in-game crash,
stuck process, blank leftover window or failure to save.

## Crash or repeatable campaign failure

A crash means **FEAR.exe** exits unexpectedly. Before restarting, copy the
same-run logs. On Windows, search Start for **View reliability history**, select
the F.E.A.R. failure, then open its technical details. Record the faulting module,
exception code, and offset when shown. Do not assume the GPU brand identifies
the cause.

For a repeatable save/cutscene/gameplay problem, retain a backup of the affected
save and give the shortest reproduction: level/checkpoint, action, and result.
Say whether it also occurs without VR on the same supported game copy. Do not
upload original game files or a whole game installation.

## Audio

Select the intended Windows playback device before starting the runtime and
game. Check volume/mute in Windows and the headset software. Confirm whether
the base game has audio. The package includes its audio runtime; do not add an
extra DSOAL/OpenAL/EAX replacement on top. If you changed audio DLLs/configuration,
preserve your files and reinstall the official package for a clean comparison.

## Collect logs without Discord

Open the installed game folder and copy these files into a separate folder
before another launch. Not every log exists in every failure:

| File | What it helps identify |
| --- | --- |
| FEARVR-Launcher.log | Launch arguments, runtime selection, and launcher errors |
| FEARVR-Startup.log | Bridge initialization and the runtime failure detail |
| FEARVR-Weapons.log, if present | Weapon model creation, fallback and muzzle readiness |
| dxwrapper-fear.log, if present | Wrapper/device initialization details |

For a launcher preflight that does **not** start the game, open PowerShell in
the installed game folder and run:

```powershell
& '.\F.E.A.R. VR.exe' --diagnose
```

Preserve the failing launch logs first; preflight can replace the launcher log.
This checks launcher setup only, not headset rendering or every installed file.
When specifically needed for a reproducible issue, the launcher also supports:

```powershell
& '.\F.E.A.R. VR.exe' --debug
```

**That command starts the game** with extra diagnostic logging/crash capture
and may automatically continue your existing campaign save.
Quit normally after the short reproduction, copy the resulting diagnostic
files, and return to the normal launcher for everyday play. No separate debug
EXE, CMD wrapper, compatibility collector, or developer Level Select is required.
The old `--compatibility` mode is not available in this release.

Logs may include personal folder paths; review/redact them before public posting.
Crash dumps contain process memory and should be shared only through an agreed
private channel. A GitHub issue with the sanitized error and template below is
enough to start; Discord membership is not required.

## Mission and save/load shortcuts

Use the physical pairs in [the control guide](CONTROLS.md#mission-screen-quick-save-and-quick-load).
Release all face buttons before starting another pair. Save/load requires
eligible single-player gameplay outside menus, calibration and scripted cameras;
quick load uses the quick-save slot rather than the latest checkpoint.

## Report template

Search [existing GitHub Issues](https://github.com/thefreemike31/fear-vr/issues),
then open one issue per distinct problem:

```text
F.E.A.R. VR version and ZIP checksum result (optional):
Fresh install or upgrade (from which version):
Edition (GOG or Steam), and unmodified base game works without VR: yes / no / not checked
Headset and controllers:
Connection route and OpenXR runtime/version:
Windows, CPU, GPU/VRAM, driver version, RAM:
Refresh rate, mod render resolution, runtime scale, actual per-eye size:
Exact level/checkpoint and shortest steps:
Expected result and actual result:
Repeat rate; FEAR.exe exits or remains running:
Launcher error / faulting module / exception code, if any:
Logs present or missing (redact private paths):
Other mods/overlays and changes already tried:
```

[Discord](https://discord.gg/NtAnbK6z9B) is also available for community discussion.
Responses depend on availability; neither a report nor a donation guarantees
individual troubleshooting or a response deadline.

[Main guide](README.md) · [Installation](INSTALLATION.md) · [Controls](CONTROLS.md) · [Calibration](CALIBRATION.md) · [Troubleshooting](TROUBLESHOOTING.md)

## Crowded slow-motion combat hitches

v1.9.0 keeps a lighting-update optimization and all normal effects. It does not
eliminate every combat stall or guarantee a locked 90 FPS. If reporting a hitch,
include the level/save, action, whether slow motion was active and your runtime
and headset settings. Enemy pose smoothing and whole-frame stalls are separate.
The temporary profiling capture shortcuts and effect-disable modes do not ship.

## Ammo-strip magazine or body pouch feedback

Upgrade to v1.9.0 if collecting ammo drops a magazine while leaving an immediate
copy on the source gun. The source stays absent; reload or replenished ammunition
restores a borrowed gun's normal magazine. Shotguns use shell feedback.
Pouch visuals and grab zones now follow the same body frame. Saved calibration
is preserved; adjust the pouch location if it remains uncomfortable.

## Extraction Point and temporal upscaling

If the launcher does not offer **Extraction Point (Beta)**, confirm that the
expansion launches in flat mode and run Setup against the main game folder.
For expansion startup problems include `FEARVR-XP-Launcher.log` and the exact
popup. Beta 4 addresses a display reset that could leave a black menu.

In the main game, choose SMAA if a temporal mode is unavailable on your GPU.
Sharpness is adjustable independently of DLSS or FSR. If the view falls back
to a different mode after a change, include the main-game log and selected
mode in the report.
