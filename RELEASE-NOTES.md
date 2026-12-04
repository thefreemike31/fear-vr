# F.E.A.R. VR v1.9.1

Hey everyone! This is the last time you'll need to download the F.E.A.R. VR launcher manually. Install v1.9.1 once, and future releases will appear in the launcher with an **Update** button and a short rundown of what's new.

## Launcher summary

- Install v1.9.1 once to get future updates in the launcher.
- Fixed the Classic Sticky weapon wheel and strengthened TactVisor head hits.

## Changes

- **Launcher updates.** Open **F.E.A.R. VR** to check GitHub for a new public release. When one is available, **Update** lights up. One click downloads and verifies the release, then runs the upgrade, including the launcher itself when needed. If Windows Security blocks or removes a file, the updater points you to Protection history and tells you whether it stopped early or restored the previous installation.
- **Classic Sticky weapon wheel.** The main campaign wheel shows up to three carried weapons plus **Unarmed** again. The fix also applies when loading older saves.
- **bHaptics TactVisor.** Head-hit feedback in the main campaign now uses a longer pulse so hits are easier to feel.

## Install v1.9.1

Download **fear-vr-v1.9.1.zip** from the [v1.9.1 release](https://github.com/thefreemike31/fear-vr/releases/tag/v1.9.1). Extract the full ZIP, close the game and launcher, then run **F.E.A.R. VR Setup.exe** and select your GOG or Steam base game folder. Choose **Upgrade** if you already have the mod. Setup preserves saves and settings.

The **.sha256** file is for an [optional download safety check](https://github.com/thefreemike31/fear-vr/blob/main/INSTALLATION.md#optional-verify-the-download). You can install and launch with the ZIP alone.

---

# F.E.A.R. VR 1.9

Hey everyone! Extraction Point joins the main game in the same installer, and I’ve reworked first-run setup so you can choose how physical you want F.E.A.R. VR to feel. Here’s what changed since 1.8.5.

## Main campaign and menus

### Play Style Setup

- Reworked first-run setup around **Immersive** and **Classic**. Immersive starts with manual reloads, body holsters, Physical Weapons, physical collection and weapon swapping, and manual ladder climbing. Holstering uses the hold-and-release grip behavior. The aiming indicator and repeat pickup, swap and interaction prompts start off. One-time lessons remain available.
- Classic starts with classic weapon handling, automatic reload and collection, conventional weapon swapping and the classic ladder mode. It starts with the aiming indicator and the pickup, swap and interaction prompts enabled. The setup suggests seated play for Classic and standing for Immersive. Either preset supports either position.
- Play position, height, turning, comfort vignette and Virtual Stock are presented in setup. Virtual Stock is offered on by default for new players. The card explains its effect when aiming a supported long gun with both hands. It can be changed separately from the preset.
- The final review screen describes the chosen play style and gives players a route directly into VR Settings. **Play Style Setup** can be reopened later. Existing profiles keep their configuration and tutorial history until the player applies the setup again.
- Renamed the mature **Physical Weapons (Prototype)** mode to **Physical Weapons** in the current settings UI. Mode help explains holding Grip to keep a gun, releasing near a compatible holster to store it, and releasing elsewhere to drop or throw it. It also explains the separate Grip & Holsters and Sticky choices.

### Tutorial cards and gameplay messages

- Expanded one-time lessons and their follow-up alternatives for manual versus automatic reload and collection, weapon handling and swapping, holsters and belt, ladder behavior, aiming, Virtual Stock and the related comfort and feedback options. Cards describe the active behavior and point players to **Options > VR Settings** to change it. Help text in Settings carries the same choices.
- **Replay Tutorial Cards** re-enables the cards and resets their one-time lessons. Card completion is recorded after the lesson shows through its lifecycle. Returning to menus, scene changes and disabled prompts are accounted for so the lesson queue does not prematurely consume a card.
- The updated onboarding, tutorials and settings help are available in all ten supported VR Settings languages.
- Added a stereo message composition path after upscaling for tutorial, interaction and other supported world-space text, including subtitles. The scene still uses the selected antialiasing or upscaling mode. The message overlay preserves depth ordering and respects fade-to-black, menu and view transitions.
- Fixed long tutorial and interaction cards so they render all their text, including the Virtual Stock lesson.
- The **Made by TheFreeMike** mark stays visible in menus. Authored cutscene views hide it, including cinematic views using the quad presentation.

### Sights, optics and calibration

- Updated **Improved Sights** to Eskess’s latest community geometry and glow maps. The stock meshes and material bindings remain the Stock choice. The glow update covers the single and dual AT-14s, RPL, G2A2, VK-12, HV Penetrator, Type-7, MOD-3 and MP-50 sight assets. The MP-50 front and rear glow are handled separately from its working ammo display.
- New profiles start with **Improved Sights**. Existing profiles keep their saved Stock or Improved choice and saved alignment. Switching versions uses the existing adjustment and may require a fresh alignment because the physical location of the sight changed. The setting is reversible.
- Each hand of the dual-AT-14 set can now be targeted for sight alignment. The adjustment is saved for the corresponding dual-pistol slot and reapplied when rebuilding or reequipping the gun. The true single AT-14 remains independent. The dual pair’s size remains a shared setting and now applies consistently when either gun is selected. Existing grip calibration remains available.
- The ASP scope view is fitted to the physical optic on the weapon. The glass aperture supplies its placement and the image belongs inside that optic. The Type-7 gains its original zoom function in VR with a floating scope view, matching the gun’s lack of a visible scope housing.
- Corrected the upside-down scope image in both optics.

### Campaign interaction and handling

- Both campaigns offer **Options > VR Settings > Cheats > Level Select**. The list follows the campaign's own mission order, including its individual levels. Starting a selected level requires confirmation before leaving the current session.
- Held data laptops no longer push the player through their attached monitor or similar solid pieces. The collision filter includes the relevant attached WorldModels during the hold and restores their original behavior afterward. Native data prompts and downloads retain their normal path.
- Corrected the right support hand on the left pistol of a dual set by using that pistol’s own model frame. This is separate from the per-hand sight calibration fix.
- Holstered guns, ammo pouches and idle gear previews follow body and authored camera state across cutscenes. They hide where the scene requires it and return when control comes back.
- Improved Virtual Stock engagement on supported shoulder-fired weapons. Users can tune a new saved **Aim Smoothing** slider in **Aiming & Crosshair**, from 0% for the existing direct response up to 100% for heavy damping.
- Added or refined authored manual reload contact poses for pistol magazines, rifle magazines, shotgun shells and SMG handling. The assault-rifle charging grab follows the exposed side of the bolt with a modest position correction and preserves the tracked wrist angle. The alternative ASP bolt contact retains its geometry fallback.
- Fixed Classic Sticky so the free off hand can reach and take a chest grenade while the firing hand continues firing.
- Added **One-Shot Headshots** as an opt-in single-player VR cheat. A direct, server-confirmed head hit can kill ordinary hostile Replica soldiers and ATC guards in one shot. Normal hits, scripted actors and campaign exceptions stay on their native damage paths.

## Main-game graphics and performance

### New display options

- **SMAA** adds a spatial antialiasing option. The main game also offers **DLAA**, **DLSS Quality**, **DLSS Performance** and **FSR Quality** in the same settings family. DLAA and DLSS require supported NVIDIA hardware. FSR is supplied through AMD FidelityFX.
- Added independently adjustable sharpness with a true zero setting. Players can tune the amount separately from the selected AA mode. Existing profiles keep their saved choice.
- Temporal input runs per eye and accounts for headset motion and supported moving geometry. Depth and motion data are aligned with the eye crop. Runtime setup and transitions can fall back safely when a temporal mode is unavailable.
- The ZIP includes the upscaling runtimes and their license notices. See [third-party notices](https://github.com/thefreemike31/fear-vr/blob/main/THIRD-PARTY-NOTICES.md).

### Rendering and performance

- Reused compatible lighting preparation across the stereo eyes while retaining their separate view-dependent draws. This reduces repeated light and volumetric preparation on the measured compatible path.
- Bounded repeated scene copies used by tracers.
- Preserved normal shadows, smoke, particles and authored effects. The broad heavy-combat and shadow-cost reports remain open, including the Alice Wade office/elevator interval and the reported Reverb G2/Oasis setup.

## Extraction Point Beta 4

### New to public 1.8.5 players

- Play the **Extraction Point** single-player campaign in VR through the same launcher. The launcher shows **F.E.A.R. (Main Game)** and **Extraction Point (Beta)** when a supported expansion is installed. Setup uses the games and archives already owned and installed by the player. The expansion keeps its own VR profile and save directory.
- Includes the private beta campaign’s carried-forward VR handling, body and weapon support, and the earlier performance work. Beta 3 brought in the main 1.8.5-era gameplay foundation, including body-following ammo pouches, holster/draw feedback and persistent stripped-magazine behavior.
- The earlier beta enabled Steam’s verified large-address memory profile for Extraction Point, backed up its exact original executable, and kept the original on GOG. The Beta 4 lineage retains restored player and enemy laser effects, corrected Shadow Creature shadow treatment, fallback labels and help for display-menu Text Size, and menu-only creator branding. The expansion menu drops the unsupported multiplayer entry.
- The laser carbine now aligns its beam with the authored firing direction and uses updated grip alignment. Insert its replacement battery at the fore-end for manual reload. It can be released, dropped, thrown, caught and reequipped. The support-hand latch works with the corrected weapon pose.
- Earlier private-beta updates also addressed specific Church 01 and Office 01 load failures and delayed controllers.
- Beta 3 Hotfix 1 handles Windows error 740 on Steam by requesting administrator approval and retrying startup if approved. Cancelling ends the attempt safely. That hotfix also allows the exact GOG Support DirectInput fix on supported GOG installs and preserves it.
- Beta 4 corrects display reset parameters passed to Direct3D when a fullscreen request turns into a windowed reset. This addressed the small black menu window.
- **Main-game features only in 1.9:** SMAA, DLAA, DLSS, FSR, the new Play Style Setup and tutorial cards, post-upscaling text, the scope changes, and the new glow-dot sight set. Extraction Point uses its Beta 4 renderer and sight assets. Both campaigns get Level Select under Cheats.

### Expansion issues still open

- The separate Steam startup failure reported after the Beta 3 elevation retry has no confirmed diagnosis or fix. Beta 4’s display-reset correction covers a different symptom.
- Minigun ammo handling and effects that continue after firing are still open in this build.
- Auto-turret deployment and use, the enemy stun from a melee door bash, and some warehouse rifle pickups remain open.
- Over-the-shoulder retrieval, blocked-space traversal and occasional combat judder still need work. This release covers the single-player F.E.A.R. and Extraction Point campaigns.

## Setup, upgrading and recovery

- One installer supports fresh GOG and Steam installs, base-game-only installs, and a combined upgrade when Extraction Point is present. Select the main F.E.A.R. folder containing `FEAR.exe`. The launcher detects the packaged expansion within it.
- Setup upgrades both campaigns and keeps your saves and VR profiles. It backs up edited managed files, such as wrapper INIs, under `FEAR-VR-Install/preserved-files` before replacing them.
- Setup creates Desktop and Start menu shortcuts aimed at the shared launcher. Upgrades reuse the appropriate links. Separate GOG/Steam roots can have separate links. Uninstall removes the shortcut Setup owns.
- Setup preserves the original GOG startup graphics and DirectInput wrappers. Steam keeps its own startup and input setup. Uninstall restores the original files that Setup manages.

## Download and install

Open the [1.9 release page](https://github.com/thefreemike31/fear-vr/releases/tag/v1.9.0) and download the ZIP from Assets. Extract everything, keep the setup-files folder beside **F.E.A.R. VR Setup.exe**, and select the folder containing **FEAR.exe**. You can upgrade directly from public 1.8.5 or Extraction Point Beta 4 on GOG or Steam. Setup builds the sight assets from your own installed game data automatically.

Thanks to everyone who tested the betas and sent feedback, and to **Eskess** for the updated sights and glow maps!

---

# F.E.A.R. VR v1.8.5

- **Disarm and fight:** snatch regular soldiers' firearms with an empty-hand
  Grip. Disarmed soldiers react, pursue or seek cover. Deliberate hand melee,
  held-firearm strikes and thrown-gun impacts have improved damage and reactions.
- **Better throws:** firearm release preserves wrist-rotation momentum and
  clears the player more consistently, including during slow motion.
- **Weapon handling:** improved third-pistol empty-hip storage, duplicate-SMG
  handoff and remote-charge/detonator transitions preserve native ownership.
- **Ammo collection:** see and hear the loose magazine fall while the original
  stays absent. Borrowed-gun magazines return when reloading or replenishing ammo.
- **Body and pouches:** ammo displays, reload/grab zones and calibration previews
  follow the body together. The throwable holster uses that same body frame.
- **Optional cheats:** God Mode, Infinite Ammo, Infinite Throwables, Infinite
  Slow Motion and unlimited Flashlight Battery. Infinite Ammo keeps reloading.
- **bHaptics:** stronger recoil/contact cues, a slower slow-motion wave and
  location-aware holster feedback with a pulse on the arm drawing the firearm.
- **Slow-motion presentation and lighting:** living enemies and attached guns
  retain improved smoothing; repeated identical light updates are avoided while
  preserving authored lighting, shadows, particles and image quality.

This release is for the original GOG and Steam campaigns. The public launcher
is unchanged from v1.8.3. Expansion support, the private launcher, experimental
visual cuts and profiling tools are excluded.

Heavy combat can still hitch, especially in crowded slow-motion encounters.
A locked 90 FPS is not guaranteed. The gameplay changes have owner acceptance
from development builds; that does not establish exhaustive scene, edition or
hardware coverage. Existing loading and late-Quit limits remain.

## Update

Download **fear-vr-v1.8.5.zip**, extract the complete ZIP, keep
**setup-files** beside Setup, and choose **Setup > Upgrade**. Saves, calibration
and wearable strengths are preserved. v1.8.3 remains the previous public release
and rollback. GitHub's automatic Source code archives are not the mod.

See [controls](CONTROLS.md), [installation](INSTALLATION.md),
[calibration](CALIBRATION.md) and [known limitations](KNOWN-LIMITATIONS.md).

## Included v1.8.3 improvements


- Fixes the delay before taking a support-hand grip after drawing or switching
  firearms, including when returning from Physical Weapons to ordinary holsters.
- Makes Physical Weapons holster returns more forgiving, with wider return
  areas, a brief allowance for small overshoots and a confirmation vibration.
  Deliberate throws and occupied-slot rules are preserved.
- Adds recovery for missing weapon models and late muzzle readiness. A failed
  firearm model or lost tracking can no longer silently turn shots into
  head-directed aim or consume ammunition without a valid shot.
- Adds a small weapon diagnostic log to help investigate remaining reports.
- VR Settings now follows the launcher's language: English, French, German,
  Spanish, Italian, Polish, Russian, Brazilian Portuguese, Simplified Chinese
  and Traditional Chinese. Includes setup questions, help and button remapping.
  Restart the game after changing the launcher language.

The handling changes have owner headset acceptance. The affected player has
confirmed that the invisible weapon and headset-directed firing are fixed.
This confirms the reported symptoms on that setup, not every headset or cause. Physical Weapons remains a
prototype. Existing loading, performance and late-Quit limitations remain.
Menu translations passed build, catalog and Windows font checks; they have not
yet received a separate headset or native-language editorial review.

## Included v1.8.2 weapon and bHaptics improvements

## Physical weapon fixes

- Held pistols no longer disappear when collecting ammo or selecting another
  weapon. Stow or release a held physical gun before switching.
- Chest ammo intake works while the matching owned gun is held, including the
  SMG. Full reserves preserve the pickup; partial intake leaves unused rounds.
- Pair a found pistol with your holstered pistol. With two originals already
  stored, borrow a third and draw either original while the unused one stays
  holstered. You can swap which original you use without losing the third gun.
- Individual magazines survive stowing, switching and save/load. Rapid drops,
  delayed replies, failed pickups and ammo-cap transitions preserve ownership
  and ammunition. Release a borrowed pistol before reloading or switching.

## bHaptics improvements

- Helicopter feedback, corrected effect maps and improved Player position
  compatibility.
- A gentle heartbeat starts at **40 displayed health**, grows stronger as health
  falls and stops above 40. Health upgrades do not change the threshold.
- Experimental Tactosy hand/foot and TactGlove DK2/DK3 effects are included:
  **software-tested, physically untested, expected to work**. Hands/gloves share
  Sleeve controls and feet share Vest controls. Physical feel/orientation remains
  unverified; no finger tracking, new footstep/grabbing feedback or recorder
  overlay display of these extra outputs is added.

The weapon fixes and heartbeat/helicopter feel have owner headset acceptance;
this is not an exhaustive edition, scene or wearable-device matrix. Physical
Weapons remains a prototype. Existing loading/performance/Quit limitations remain.

## Included v1.8.1 compatibility fixes


- Adds software support for TactSuit X40, X16, Air and legacy Tactot vests, plus
  legacy Tactosy arm and Tactal head devices alongside the existing kit.
- Fixes connected models being excluded by the Pro-only vest filter. An old,
  disconnected pairing no longer hides a connected replacement.
- Adapts effects to the supported command layouts and improves connection and
  device diagnostics. Existing Pro, TactSleeve and TactVisor effects are retained.
- These compatibility fixes from v1.8.1 remain included.

The additional devices passed software and real SDK packet checks, but were
not physically tested by the author. See [wearable setup](INSTALLATION.md#bhaptics-wearables).

## Included v1.8.0 features — new wrist HUD, weapon handling and bHaptics

## New features

- **Redesigned wrist HUD.** A larger, clearer display sits closer to your hand and uses F.E.A.R.'s own artwork and digits. Ammo is prominent, with health, armor, grenade and medkit counts together. The new slow-motion meter shows your remaining charge, when it is ready to use, and when it is actively being consumed.
- **Sticky & Holsters handling mode.** Tap Grip at a body holster to draw, then relax your grip while carrying the gun. Tap that hand's Grip again to return it from any position. Each dual pistol has its own toggle; the free hand still handles support grips, reloads, ladders, grenades and props. Classic Sticky and Grip & Holsters remain available.
- **Physical Weapons (Prototype).** This separate optional mode supports all nine firearms: hold Grip to retain a gun, release at a compatible free holster to store, or release elsewhere to drop/throw. Catch and use supported guns in either hand. With three weapons stored, you can temporarily borrow a world/enemy gun without replacing one. Mixed firearm dual wielding remains unsupported.
- **Optional bHaptics wearables.** Feel directional hits, gun recoil, melee impacts and nearby explosions through TactSuit Pro, TactSleeve and TactVisor. Low-health heartbeat, healing/armor cues and slow-motion feedback add to the experience, with independent device and effect strengths in bHaptics settings.
- **More control over feel.** Remap Jump and Crouch, set Controller Vibration from 0–200%, and adjust individual Weapon Weight & Lag settings from 0–200%, with separate resets.

## Handling, reloads and body improvements

- **More flexible holsters.** Either pistol can crossdraw or return to either free hip socket. Long guns can use compatible empty shoulder/back sockets, with occupancy and holster feedback kept consistent.
- **Pistol reloads and discarding.** An empty single pistol now needs a slide pull after the magazine; dual pistols retain hip reloads. In nonphysical modes, hold Reload for 1.25 seconds to discard one pistol. Physical mode uses Grip release. Tutorials explain the selected mode's gestures.
- **Body fit and sleeves.** Improved physical body fitting, arm/leg extension, sleeve seating and body/holster alignment. More natural near-face arm placement and wrist bending make checking your wrist HUD more comfortable visually.
- **Weapon presentation and audio.** Refined either-hand firing/support/reload poses, dropped-weapon presentation, and shotgun shell/pump sounds. Native headset projection is retained; optional View Width remains an experimental framing control.

## Important fixes

- **Doors at close range:** touching the same door with a second hand no longer immediately reverses the first hand's opening action. A stopped door can still be retried by withdrawing and pushing again.
- **Close-contact vents:** corrected a grounding-state rejection that could make the Bishop vent ignore punches when standing right next to it. Native locks, collision and scripted interactions remain authoritative.
- **Jump/body clipping:** body, hands and holsters now follow the same collision-resolved eye height, correcting the chest rising into view during the reported jump/railing case.
- **Sleeve twisting:** corrected the unnecessary sleeve unwind during small turns with your hands held near your chest or hips.
- **Slow-motion ragdolls:** improved interpolation and turn handling to reduce snapping during rotating-body motion; this is not a guarantee that every spin or hitch is eliminated.
- **Physical-weapon edge cases:** corrected first-pickup firing, duplicate/borrowed-gun ammunition accounting and dropped-weapon save/presentation behavior. Excess ammunition stays in its source magazine rather than disappearing at the cap.
- **Cleaner normal play and support:** diagnostic timing/trace collection is disabled during normal play, launcher errors identify the actual log-folder action, and player guides have been consolidated around the current setup and controls.

## Updating

Download **fear-vr-v1.8.3.zip** from Assets below, extract the complete ZIP and use **Setup > Upgrade**. Keep **setup-files** beside Setup. Saves and calibration are preserved; no blanket profile reset is required. GitHub's automatic Source code downloads are not the mod.

Improved Sights by **Eskess** remain optional and off by default; recalibrate sight alignment after switching.

See [installation](INSTALLATION.md), [controls](CONTROLS.md), and [known limitations](KNOWN-LIMITATIONS.md). Residual hitches, slow Steam loading and the pre-existing late Quit cleanup fault remain open; the latter can be recorded by Windows after the game window closes normally. Physical Weapons remains a prototype, and not every headset, weapon/scene combination or bHaptics device model has been tested.
