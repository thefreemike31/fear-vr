# Controls and weapon handling

Current guide for **v1.9.0**. Open **Controller Layouts.html** from the ZIP or
installed **FEAR-VR-Install** folder for diagrams and default buttons for your
detected controller profile. The launcher’s **Controls** button opens that guide.
An emulated runtime profile can differ from the controller’s product name;
non-Touch hardware remains experimental.

[Choose a weapon-handling mode](#choose-a-weapon-handling-mode) · [Reloading and interactions](#reloading-and-interactions) · [Handedness and remapping](#handedness-and-remapping) · [Flying kick and slide](#flying-kick-and-slide) · [Mission screen, quick save and quick load](#mission-screen-quick-save-and-quick-load) · [bHaptics wearable feedback](#bhaptics-wearable-feedback)

## Menus and pause

Use the controller pointer and trigger to select menu items. Runtime/system
dashboard buttons are owned by the headset software and may never reach the game.
For SteamVR Touch, press **Right A + Left X together** to pause. The suggested
Index mapping uses **Right A + Left A together**. Press simultaneously; holding
one button first can perform its normal action.

## Handedness and remapping

Open **Options > VR Settings > Controls & Layout**:

- **Weapon Hand** selects your weapon hand.
- **Movement Stick** selects the locomotion stick.
- **Tap to Walk** controls the optional utility-button run/walk toggle.
- **Weapon Button Tap** selects the tap behavior used in Classic Sticky.
- **Button Layout / Remap** reassigns gameplay button roles. Assigning an
  occupied button exchanges the two roles; menu controls remain fixed.
- **Jump** and **Crouch** can use buttons or the turn-stick up/down inputs.
- **Controller Vibration** adjusts ordinary controller feedback from 0–200%.
  Zero disables it; the controller's maximum still limits stronger settings.
  This is independent of bHaptics wearable feedback.

Layouts are saved per reported controller profile and weapon hand. Use
**Restore This Layout** on the remap page, or **Restore Defaults for This Hand**
on the controls page, to undo changes. Check the displayed role labels after
changing handedness; references to left/right defaults may no longer apply.

## Movement and comfort

You start in run mode. With default Touch controls and **Tap to Walk** enabled,
tap the left stick to walk, and tap again to run. **Hold** that utility control
for a medkit; tapping and holding are different actions.

Use **Options > VR Settings > Comfort & Movement** for play position, turning, turn speed, and comfort
options. Smooth turning defaults to 180 degrees/second; lower it or choose snap
turning to suit you. Review vignette and camera-driven-scene options before play.

**Movement Direction** on this page defaults to **Head**. Choose **Controller**
to follow the hand assigned to your movement stick. If that hand loses tracking
or points almost vertically, movement falls back to the head direction.

Jump needs a deliberate upward stick push. After stick-crouching, briefly return
the stick to center before pushing up to jump. A double tap is not required.

**Damage Camera Motion** and **Explosion / Effects Shake** are independent.
Keep explosion shake while disabling damage motion, or turn each off separately.
The effects option also controls authored environmental camera shake.

## Play Style Setup

**Immersive** starts with physical weapons, body holsters, manual reloads,
physical item pickup and swapping, and hand-over-hand climbing. **Classic**
starts with simpler handling and is a good fit for seated play. Either preset
can be used seated or standing. Reopen **Play Style Setup** or select
**Replay Tutorial Cards** under **Options > VR Settings**.

From **Options > VR Settings > Cheats**, choose **Level Select** to revisit a level in the current campaign. Confirm the selection to start it. Save any progress you want to keep before switching levels.

## Choose a weapon-handling mode

Open **Options > VR Settings > Immersion & Interaction > Weapon Handling**.

**Grip & Holsters:** reach to a body slot and use Grip to draw a weapon. Weapon-
button taps and the selection wheel are intentionally unavailable. Reload acts
on a held firearm; pressing it while the gun is stowed does nothing. Adjust the
slot locations in calibration if reaching a holster is uncomfortable.

**Classic Sticky:** keeps conventional tap switching and hold-to-open weapon
selection, according to the selected layout. Locomotion is blocked while the
world-anchored weapon selector is open. Release the selector to resume movement.

**Sticky & Holsters:** press Grip at a body slot to draw, then release Grip while
continuing to hold the weapon. Press that hand's Grip again to stow from any position.
Use body slots for selection; weapon-button cycling and the wheel are unavailable.

**Physical Weapons:** hold Grip to keep a firearm in your hand.
Release at a compatible free holster to store it; release elsewhere to drop or
throw it. Catch with either hand and fire. The mode supports nine firearm types;
mixed-weapon dual wielding is not supported. Native ammunition and damage rules
still apply. This is optional; other handling modes remain available.

Holster returns allow a wider approach and a brief small overshoot. Feel for the
return cue and release near a compatible free slot; a short pulse confirms stow.
Move clearly away from the holster for a deliberate drop or throw. Occupied
slots still cannot accept another gun.

With all three inventory slots full, you can temporarily borrow a world firearm
without replacing a stored gun. A duplicate does not overwrite the stored gun's
ammunition. Chest ammo intake needs a matching owned firearm held or holstered;
a slotless borrowed gun alone does not qualify. Full reserves leave the spare gun
intact, and partial intake leaves unused rounds in it.

Stow or release a physically held gun before selecting another weapon. Ammo
pickup does not silently switch away from your held gun.

You can pair a found pistol with a holstered owned pistol. If you already own a
pair, borrow a third and draw either original: the unused original stays in its
hip holster. Stow the drawn original and draw the other to swap them. Individual
magazine counts are preserved. Dropping one active pistol leaves a normal pair;
dropping both leaves the unused original holstered. Release the borrowed pistol
before reloading or switching weapons. A borrowed pistol cannot replace an
occupied holster. Follow the borrowing/unloading cards.

With a third pistol already stored, either held single pistol can use the
remaining empty hip holster. Each pistol keeps its own ammunition.

### Disarming, throwing and collecting ammunition

Reach for a regular soldier's firearm with an empty hand and press Grip to
snatch it. The soldier flinches and may pursue you or seek cover. Eligibility,
free-hand and weapon-ownership rules still apply; not every enemy is disarmable.

Deliberately thrown firearms can hit and damage enemies, with contact reactions
and rebound. Release direction and momentum include your wrist rotation; a
slow-motion release should clear your body rather than immediately catching it.

Use the ammo-collection action on a held world gun (default Touch **B**) to strip
eligible spare ammunition. A loose magazine falls with an audio cue, and the
source magazine stays absent instead of immediately appearing again. A borrowed
gun's normal magazine presentation returns when reloading or replenishing ammo.
Shotguns retain shell feedback. Native ammunition limits still apply.

An empty single pistol needs its slide pulled after inserting a magazine. Dual
pistols retain hip reloads. In the nonphysical modes, holding Reload for 1.25
seconds discards one pistol from a pair; release early to cancel. Physical mode
uses the actual Grip release instead.

Under **Immersion & Interaction**, **Visible Holstered Weapons** controls passive
body weapon/belt models. Setting it to No hides their presentation; the body
draw/reload locations still work. Calibration references remain visible.

**Wrist HUD** on the same page hides or shows the wrist display. It defaults
to Yes and is saved independently; immersion presets do not change it. The native
wrist display includes weapon ammunition and a slow-motion charge meter.

### Remembered weapon holsters

unrelated pickups, inventory reordering and weapon selection keep
existing weapons in their assigned body slots. Drawing a weapon does not free
its holster. A new ordinary long gun uses a free shoulder; a compatible swap
inherits the outgoing gun's place, including a physical drop followed by pickup.
Removing a weapon does not shuffle the remaining ones.

Pistols keep their hip slots. Heavy weapons and three-long-gun loadouts still
apply the normal back-slot rule, so the involved weapons can move when necessary.
The layout is saved with your game. Old saves use the normal default arrangement;
New Game resets it. No calibration reset or button change is needed.

## Reloading and interactions

At the post-loading continue prompt, release and press either trigger; you do
not need to point at the panel. Holding a trigger through loading does not skip
the prompt. Normal readiness delays still apply.

The new **Slow Motion** tutorial card displays your mapped button once the
ability is available and charged. Activate it normally to complete the lesson.
Existing tutorial progress is preserved; the usual Tutorial Cards setting and
reset action apply.

For ASP and G2A2, a tactical magazine change with a round still chambered does
not need another bolt pull. Empty reloads still need racking. Keep the ASP scope
close to your selected eye to acquire the view; it remains usable while tilting.

Support hands use native weapon grip poses and can engage during the draw.
An early close-hand Grip press is briefly retained while the pose becomes ready. If an older custom alignment
feels wrong, revisit grip calibration. The shotgun support hand follows the moving
fore-end during pumping. [Weapon Size Calibration](CALIBRATION.md#weapon-size-calibration)
adjusts the size of individual guns separately from grip and sight alignment.

For the shotgun, reach toward the ammo pouch to reveal a shell and use Grip to
pick it up, without pressing Reload. This also works when passive holster models
are hidden. The shell hides when the tube is full. Load at the underside opening.

Shell loading retains control while you carry or insert a shell;
the shotgun support grip cannot take over that action. To finish a partial
reload, insert a shell, release Grip, then freshly grab and pump the fore-end.

Reload lessons follow the actual stage: inserting a magazine or seating a cell
completes that lesson, and charging guidance appears only when required. G2A2/ASP
tactical reloads do not need a bolt pull; Type-7 still uses cell then hammer.
Existing lesson progress is preserved, with no reset needed.

To put a grenade back, release it near its calibrated holster. The return region
is more forgiving than the grab region; move away from the holster to throw.

After throwing a remote charge, its detonator returns to your dominant hand
while a charge is active. You can still draw a firearm with that hand: the
detonator hides while the firearm is held and returns when you release it.
This also works across repeated grabs and releases.

Nearby eligible pickups take priority over hip holsters. Release Grip and reach
away from the pickup to draw from a body slot deliberately. In Physical Weapons, a world firearm can be borrowed with all three slots full;
storing a replacement still follows the inventory and compatible-slot rules.

Manual reload uses weapon-specific actions and contextual cards. Hold the gun,
use the reload/ammo-pouch interactions shown by the current lesson, and complete
any required chambering/racking step. Different weapons do not all reload in
the same way. For a rack or bolt pull, keep the support grip engaged and pull
along the mechanism relative to the gun, not relative to your head. A release
or tracking loss cancels an incomplete pull. Use the reload-mode option if you
prefer button reloads.

If a reload seems stuck, check the held weapon, reserve ammo, chamber/racking
state, and selected reload mode before repeatedly pressing buttons. Recalibrate
the pouch if its position is the problem. See [Troubleshooting](TROUBLESHOOTING.md#weapon-reload-holster-or-interaction-problem).

Empty-hand melee works with either an open hand or a closed fist on enemies
and breakable glass/planks. Keep the striking hand free: holding a prop,
supporting a weapon, reloading, or climbing takes priority. Firing a held gun
does not also add physical weapon-strike damage. Hits need deliberate motion;
merely brushing an enemy is insufficient. Held-firearm strikes have stronger
impact feedback and damage than incidental contact.

Physical pickups, weapon exchange, melee, and ladders depend on eligible objects
and free hands. A decorative prop is not necessarily grabbable. Clear held
objects/weapons when an interaction requires an empty hand.

## Optional single-player cheats

Open **Options > VR Settings > Cheats** for **God Mode**, **Infinite Ammo**,
**Infinite Throwables**, **Infinite Slow Motion**, and **Flashlight Battery**.
Infinite Ammo replenishes reserves; you still reload and operate the weapon.
These are optional profile settings for the single-player campaign.

## Ladder modes

Under **Comfort & Movement**, choose **Ladder Mode**:

- **Manual** (default): hold Grip at the ladder and move your hand to climb; releasing lets go.
- **Auto (Both Grips)**: engage both grips for automatic climbing.
- **Joystick**: use the assigned movement stick. Approach from below with forward input, or from the upper platform with backward input. Forward climbs up, backward climbs down and neutral holds position. Jump releases the ladder; return the stick to neutral before engaging again.

Joystick entry supports straight, off-center and angled approaches within the
ladder's normal reach and obstruction checks. Top-out suppresses immediate
re-grabs. Not every campaign ladder or reported pushback case has been verified.

## Flying kick and slide

With the default layout, use the **jump/turn stick**: normally the right stick, or the opposite stick when
Movement Stick/Southpaw changes your locomotion hand. Weapon handedness alone does
not select it. Jump and Crouch can also be remapped in Controls & Layout;
use the assigned Jump/Crouch input for the same press, release and repeat actions.

- **Flying kick:** flick up to jump, let the stick retreat, then flick up again
  while still airborne. One kick per jump. You do not need to reach the exact
  center or meet a tiny double-tap deadline. Holding up does not repeat it.
- **Slide:** hold the movement stick forward and flick the jump/turn stick down
  twice in quick succession (within about half a second), easing it back between
  flicks. Start on the ground. The first down is ordinary crouch; the second starts
  the slide. Afterward, tap crouch normally to stand if toggle-crouch remains on
  and there is room overhead.

Single up still jumps; single down still crouches. Kick/slide work with Visible
Body off too. They follow normal collision and native melee rules; an enemy hit
is not guaranteed. Slow motion slows the attack. Menus, calibration and invalid
movement states prevent activation. Landing ends kick damage; jumping or losing
stable ground cancels a slide. Your tracked view remains under headset control.

A flying kick can open a closed door when the boot makes contact.
Normal locks, scripted progression and opening direction still apply; it does
not break locks or close an already open door.

## Flashlight gesture

Use **either free physical hand**, including while the opposite hand
holds a gun. Bring the free hand to your forehead with **Grip released**, then
squeeze Grip once to toggle the flashlight. Release before repeating; holding
Grip does not repeatedly toggle it. This is independent of dominant-hand settings.
Hands holding a gun, prop or grenade, supporting a weapon, climbing or reloading
keep their existing interaction priority. The game's battery rules still apply.

## Mission screen, quick save and quick load

| Touch button combination | Action |
| --- | --- |
| **Y + B** | Open or close the mission/objectives screen |
| **Y + A**, held together for **2 seconds** | Quick save |
| **X + B**, held together for **2 seconds** | Quick load the quick-save slot |
| **A + X** on SteamVR | Existing pause shortcut |

These are physical buttons, unchanged by left-handed mode, Southpaw or action
remapping. Release both buttons before repeating the mission toggle, and release
all face buttons before another shortcut. Holding a completed pair does not repeat.
For save/load, a progress bar shows the two-second real-time hold, including in
slow motion. Release either button early to cancel. Quick load uses the quick-save
slot, **not the latest checkpoint**; its deliberate hold is the confirmation.
Save first before relying on quick load. A request message acknowledges dispatch,
not completed disk writing. Native save/load eligibility still applies.

Save/load works only in eligible single-player gameplay, outside menus, dialogs,
chat, calibration, weapon selection and scripted camera control. Y+B closes only
the mission screen, not other menus. Avoid pressing three/four face buttons at once.
You may add the second button later; the save/load timer begins when both are down.
If a button was held alone first, its normal mapped action may already have fired.

On the suggested Index profile: **Left B + Right B** toggles missions,
**Left B + Right A** holds quick save, and **Left A + Right B** holds quick load.
Other profiles: use the per-profile combinations in **Controller Layouts.html**.
Profiles without both required face inputs cannot use that combination. Touch/GOG
received owner testing; other hardware and separate Steam headset coverage remain open.

## Aiming

**VR Aiming** provides aim-indicator and brightness options. **Dual Pistol Colors**
defaults to On to distinguish the two pistols; Off uses the shared main color.
Use **Weapon Grip Calibration** to change how the gun sits in your hand, and
**Advanced Sight Alignment** only when its aiming direction needs adjustment.
These are different calibrations with separate resets.

## Improved Sights and calibration resets

**Options > VR Settings > Aiming & Crosshair > Weapon Sights** selects Stock or
Improved, without restarting. Improved Sights by **Eskess (`.eskess`)** are off
by default to preserve existing sight calibration. We encourage you to try them,
then recalibrate in **Calibration & Body Fit > Advanced Sight Alignment**.
The calibration view follows the selected sights as you cycle weapons. Aim
alignments are shared between sight versions; recheck them after switching.
Grip/support-hand/reload controls are unchanged. Reset tools now have their own
**Reset Calibration...** page; [see the calibration guide](CALIBRATION.md).

## bHaptics wearable feedback

Open **Options > VR Settings > bHaptics** after connecting supported wearables
in Player. **Wearable Feedback** is the master switch. Master and individual
device strengths apply to every effect; **Effect Strengths** adjusts Incoming
Damage, Weapon Recoil, Low Health Heartbeat, Armor Pickup, Medkit Use, Slow Motion,
Explosions, Melee Impacts and Environmental Effects independently.

Low Health Heartbeat begins gently at **40 displayed health** and grows stronger
as health falls. Healing above 40 stops it; health upgrades do not move the threshold.
Helicopter feedback follows supported helicopter events.

Drawing from a hip, shoulder or back holster gives a cue at that location on
the vest and a short pulse on the drawing arm. Cross-body draws use the arm
that actually grabbed the gun. Recoil/contact cues are stronger and the
slow-motion wave is slower; existing strength controls still apply.

Experimental Tactosy hand and TactGlove DK2/DK3 effects follow the matching
left/right Sleeve switch and strength. Tactosy feet follow Vest controls. Master
and the relevant Effect Strength still apply; the parent vest/sleeves need not be
connected. These devices are software-tested but physically untested. There is
no finger tracking or new footstep/grabbing feedback, and the recorder's wearable
overlay does not display these additional outputs.

Effects follow confirmed gameplay events. Environmental feedback covers nearby
blasts, authored rumbles and supported visible character scares; it does not
promise feedback for every sound, video, hidden scare or scripted event. Pause,
loading, focus loss and disabled feedback suppress output. Older queued impacts
are discarded instead of replayed when you return. [Setup](INSTALLATION.md#bhaptics-wearables).

## Subtitles

For dialogue subtitles, open **Options > VR Settings > Guidance Cards** and
set **Subtitles** to **Yes**. **Subtitle Size** adjusts readability from 75% to
150% (default 100%). This uses the same setting as the game's subtitle option.
Long captions scroll within the panel.

## Interaction hints

Use **Options > VR Settings > Guidance Cards > Tutorial Cards** to enable or disable cards. a
Card retires when its action succeeds or after **ten seconds of visible gameplay**.
Menus, cinematics and hidden cards do not consume that time. You do not need to
throw a grenade, use a medkit or spend ammunition to dismiss a lesson.

Completed cards stay completed across Continue, loading and settings changes.
**New Game** or intentionally replaying tutorials resets progress. If an older
version already lost a completion flag, that lesson may appear once more, then
retire normally; no profile reset is needed.

Cards follow your current mappings, handedness and pickup/reload options. The
early kick/slide cards explain the stick gestures, and pickup reminders reflect
your selected interaction mode. Reload cards appear only when actionable and
withdraw when the weapon is full, stowed or has no reserve ammunition. You can
switch weapons during an unfinished reload.

For supported pickups and belt magazines, grab at the visible hand contact you
want to keep. Close contact preserves the object's pose; nearby grabs retain
bounded assistance. Saved hand fitting also applies to held props and the
manual-reload utility hand. This is not individual finger tracking.

## Doors, vents and turrets

Touch a door with a free hand to activate it. A second hand touching the same
door no longer reverses the first hand’s opening action. For a stopped-door
retry, withdraw and deliberately push again. Resting contact does not repeatedly
activate it; native locks, scripts, opening direction and obstructions still apply.

For scripted vent covers, withdraw between distinct empty-hand strikes,
including after a cover bends. Native scripts decide when it breaks.
Remote turrets use your configured weapon hand for aiming and firing; pitch/yaw
follow changes from your settled entry direction, while wrist roll does not steer.


[Main guide](README.md) · [Installation](INSTALLATION.md) · [Controls](CONTROLS.md) · [Calibration](CALIBRATION.md) · [Troubleshooting](TROUBLESHOOTING.md)
