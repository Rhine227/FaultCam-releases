# Changelog

Each version's number and Android `versionCode`. To update, install the new APK over the old one: your clips and settings are kept.

## 1.13 (versionCode 14), December 23, 2026

**Tested on a Galaxy S24+ at 1080p 240** (Fault Watch, save and keep watching, auto-clean). Not yet tested on a phone: what happens when the phone is full, the Android 14 time limit after leaving FaultCam, TalkBack, and the layout on a tablet.

A new camera screen, laid out like the phone's own camera.

- **The picture fills the screen's width** (its height when the phone is sideways). The shutter, the thumbnail and Flip lie over the bottom of the picture, with FAULT WATCH and VIDEO under them.
- **The top bar:** torch and sound at the left, the quality ("1080p / 240 fps") in the middle, and the Settings gear at the right. Tap one to change it. While recording, the bar shows the torch, a red dot with the time, and **Dark** in place of the gear.
- **The machine name sits just above the shutter.** Tap it to change it. It says "No machine" when none is set, and it fades while recording.
- **Lens buttons and zoom stops** over the picture: 0.6, 1, 2 and 3 on the back camera where the phone can zoom that far. Lenses have clearer names: Wide 1×, Ultra-wide 0.6×, Selfie, Selfie wide.
- **The four-dot button** beside them opens Length, After the press and Brightness. Each opens a small picker with just that setting. While watching, only Length can be changed, up to what the running buffer holds. While recording a video, the four dots are hidden.
- **Brightness is now a slider** with nine steps, and Auto to set it back to 0.
- **If the phone delivers clearly fewer frames than you asked for, the screen says so while you record:** "201 fps" in amber next to the time.
- **Nothing jumps around.** Buttons that don't apply right now fade out but keep their place.
- A **Saved** line shows briefly after each clip, with Review and Delete. Undo and problem cards sit just above the controls.
- The dark screen shows the time large.
- If the microphone or camera is not allowed, there is a button that opens the permissions.
- Holding "Hold to discard" just after pressing Stop no longer says "Discarded" when the clip is in fact being saved. Discarding the buffer while an earlier clip is still being written says that clip is kept.
- **The screen no longer looks ready when it isn't.** If the camera sends no picture for 2 seconds, a card says so and for how long; it goes by itself when the picture returns. While Fault Watch is held up by an earlier clip that is still saving, a card says it is paused.
- **A clip that can't reach the moment of the fault says so,** for example "This clip holds 5 s and ends 22 s too early", with the reason, and saves what there is.
- **A clip that ends in the extra time keeps the countdown.** The countdown after the press no longer disappears when an earlier clip finishes saving.
- **A second press within half a second of Stop is ignored,** with the button and the volume keys, so a double press doesn't start a new recording. Stop always works.
- A custom length must be whole seconds from 1 to 600. Anything else is refused with a message, instead of being read wrongly.
- Card buttons are no longer cut off on small phones held sideways: they stack when they don't fit side by side.
- With TalkBack, the words under a button no longer select the whole row, and the Saved line is read out.

Recording fixes:

- **Fault Watch warns before the phone is full.** It checks the free space every few seconds and shows a card when there is less than about one clip plus 200 MB. The card goes when space is freed.
- **A clip that doesn't fit waits for room instead of being lost.** A card asks you to free some space; the clip is saved as soon as there is room. It waits up to 10 minutes. On Android 14 and newer that is only while FaultCam is open (Clips too): after you leave FaultCam it waits at most 2½ minutes, because Android then stops protecting the save. A clip is written only when there is room for it plus a little to spare (5% and 32 MB), so it can't run out before the end, where the fault is. If the buffer itself can't be written, Fault Watch stops and saves what it had.
- **A newer clip never waits behind an older one that has no room,** even after FaultCam was closed and opened again. If the older clip still doesn't fit, it isn't written and you're told it couldn't be saved, also when FaultCam was closed in between (the message shows the next time it's open).
- **A long "Save the last…" leaves room for its own clip.** If the phone hasn't room for both the running buffer and the clip, the buffer is made shorter and the screen says so at the start, for example "Only room for the last 6 min 13 s, not 10 min". While watching, the lengths offered go no higher.
- Problems about storage are said plainly ("the phone is full"), without file paths or error codes.
- **Auto-clean and the clip list cope with storage that isn't ready,** for example just after the phone starts. Nothing is forgotten or deleted then, and FaultCam no longer closes with an error.
- **Auto-clean writes what it did to FaultCam's log,** so a problem report shows it: what started it (app start, the daily job, a change in Settings), the settings, how many clips it looked at, and each clip it deleted with its age, size and the reason. It also notes when it is off or skipped.

- **Leaving FaultCam while two recordings are still being written now protects both.** Before, only the newest was protected, so the phone could cut the older one off.
- **"Save, keep watching" works straight away in a new Fault Watch,** even while a long clip from the previous one is still saving. Before, that fault could be lost with "Nothing to save yet".
- **At 120 and 240 fps, recordings no longer start up to half a second late.** They can now start a moment before you press the button.

## 1.12 (versionCode 13), December 20, 2026, hot fix

- **Reports go to the right inbox.** Send a problem report now addresses rhine0227@gmail.com. 1.11 filled in an old address.
- Tested on a Galaxy S24+ (1080p 240: record, play, trim) and a Galaxy Tab A9+ (480p 120: smooth playback, thumbnails show). Reports sent from both arrived.

## 1.11 (versionCode 12), December 20, 2026

Tested as part of 1.12, which replaced it the same day.

- **Clips that wouldn't play on some budget phones and tablets now play.** On a Galaxy Tab A9+, 120 fps clips recorded fine but the player said the device couldn't decode them. The player now tries a less demanding decoder, then Android's own software decoder, before giving up. Slow motion and frame stepping are unchanged.
- **Sending a report is one tap to an email.** Settings › Report a problem › Send a problem report opens your email app with the address, subject and report file filled in. Type what happened and press Send. If there's no email app, the share sheet opens as before.
- **Copy now copies a short summary** that fits the clipboard (phone, version, camera modes and the latest problems). Use Send for the full report.

## 1.10 (versionCode 11), December 19, 2026

**Tested on Galaxy S24+:** labels with dots, last-used machine first, hold to discard, Undo, the camera-stopped card, trim on a Samsung video, and smooth slow motion all work. Swiping FaultCam away while it saved a 1080p 240 clip, in Fault Watch and in Video mode, still saved the whole clip. Not yet tested: an hour-long heat run.

This release is about never losing a clip. It also includes the 1.9 changes below.

- **Clips with dots in the machine label are back.** A label like "Pump 3..." made clips that saved but never showed in the list. They show and play again, and new ones are saved with a tidier name. Copies saved to the phone go to a folder without the trailing dots ("Pump 3"), so a PC can copy it.
- **Leaving FaultCam while a clip is saving no longer cuts the save off.** Swiping FaultCam away, or the phone closing it, while Fault Watch is saving or a recording is still being written: a "Saving fault clip" service finishes the clip first. The notice may not show on Android 13 and newer; the save still runs.
- **If storage runs out in the middle of a recording, what was already recorded is kept** and you're told how many seconds were saved. Before, the whole clip was lost.
- **Clips are no longer deleted by mistake at start-up.** FaultCam only clears away files that can't be played (a recording cut short by a crash or a flat battery) and that haven't been written to for an hour. A playable clip that was missing from FaultCam's list is added back, starred as Keep, so auto-clean can't remove it. You can unstar it.
- **Discarding the Fault Watch buffer takes a 1 second hold** on the left button ("Hold to discard"). A red ring fills while you hold. A tap only shows a hint, so a bump can't throw away a fault.
- **Delete on the Saved card can be undone** for 6 seconds.
- **Problems stay on screen until you dismiss them or they're fixed,** on a red card under the top bar: low storage, the phone very hot, the camera stopped (with Try again), a camera mode that failed, and a recording that stopped early.
- **The machine picker lists the machine you used last first,** marked "(last used)".
- **Trim never offers to replace another app's video.** For videos from the phone's own camera or other apps, only "Save as a new clip" is offered.
- **Slow motion no longer skips frames** at ¼ speed and slower.
- **Fixed: a blank machine label** could appear in the label list after FaultCam restarted. Old blank entries are cleared away by themselves.
- **Fixed: odd characters in file names.** Emoji such as ⚠️, no-break spaces and other invisible characters no longer leave hidden characters or double underscores in clip names.
- Changing auto-clean in Settings no longer freezes the screen while FaultCam checks the clips.
- Wording: **Brightness** (was Light), **No extra time** (was +0 s after), **No machine**, **Clips** (was All clips), **Torch** for TalkBack.

## 1.9 (versionCode 10), December 18, 2026, test build

Not yet tested on a phone.

- **The player's red flag now says "Fault"** under it. It jumps to the moment you pressed the button in Fault Watch, which is also the red flag on the timeline. Long-press it for a reminder of what it does.
- **Messages at the top of the camera screen no longer get cut off.** They can now use two lines. The zoom message is also shorter: "1× camera can't zoom at 240 fps".

## 1.8 (versionCode 9), December 18, 2026

**Tested on Galaxy S24+:** clips stay out of the gallery; Keep, Share, Save a copy, Export all (with Stop, and skipping clips copied before), trim and slow-mo copies all work. Recording unchanged: 240 fps Fault Watch saved at 239.7 fps.

- **Private storage.** New clips stay inside FaultCam, apart from the phone's gallery, so work videos no longer mix with personal ones. Deleting a clip removes it straight away.
- **Keep** (the star) protects a clip from auto-clean, as before. The clip stays in FaultCam.
- **Share › Save a copy to the phone**, in the player and the library: copies clips to DCIM › FaultCam › the machine's folder (or Unlabelled), where a PC or phone backup can reach them. The clip stays in FaultCam. Copying the same clip again is skipped.
- **Settings › Export all clips:** copies every clip out the same way, for a PC, a new phone, or before uninstalling. Clips exported before are skipped.
- **Clips are deleted if FaultCam is uninstalled** or its storage is cleared, and they don't move to a new phone by themselves. Export first. The library explains this the first time you open it, and so does Settings › Where clips are kept.
- Clips from before 1.8 stay where they are, in DCIM › FaultCam, and still show in FaultCam's list.
- Pictures saved from the player go to DCIM › FaultCam › the machine's folder.
- Recordings cut short by a crash or a flat battery no longer leave broken files behind.

## 1.7 (versionCode 8), December 18, 2026

**Tested on Galaxy S24+:** no darkening when recording starts. Fault Watch saved at 720p and 1080p, at 120 fps (117–119 fps) and 240 fps (236–240 fps). Recording now starts on the press: the first saved frame is from about 50 ms before it (1.4 took about 340 ms after). Opens in Fault Watch, and the label flow works.

Also includes the 1.5 and 1.6 changes below, which were only released as test builds.

- **The picture no longer darkens when recording starts at 120 and 240 fps.** In those modes the camera now runs at the fixed recording frame rate from the moment the preview opens, with the video encoder attached and its frames thrown away until you press Record. Preview and recording now use the same exposure limit, so the preview shows how dark the clip will really be. In dim light the preview may look darker than before, and the phone may run a little warmer while the camera screen is open. Recording starts sooner.
- **Opens in Fault Watch** by default. Settings › Starting up › Open in: Fault Watch, Video, or the mode used last.
- **Machine labels:** a fresh start of FaultCam begins with no label. With **Ask for a machine label before recording** (on by default), pressing Record or Start watching without a label first asks which machine it is: pick a saved label, add a new one, or skip. Skip holds until FaultCam is started fresh.
- **Settings › Manage machine labels:** rename or remove saved labels. Clips keep the label they were saved with. Up to 50 labels are kept (was 12).

## 1.6 (versionCode 7), December 18, 2026, test build

- **No zoom on the 1× camera at 120 and 240 fps.** Tested in 1.4 and 1.5: the S24+ ignores both the zoom ratio and cropping on that camera in slow-motion modes, while reporting the zoom as done. Pinching now shows "The 1× camera can't zoom at 240 fps on this phone" instead of a zoom number that does nothing. Zoom still works on 1× at 30 and 60 fps (up to 10×, through the 3× telephoto) and on 0.6× at every frame rate.
- Removed the 1.5 test switch "zoom by cropping" and the automatic crop fallback, since neither helped.

## 1.5 (versionCode 6), December 18, 2026, test build

Tested on the S24+: neither the zoom ratio nor cropping zooms the 1× camera at 120 or 240 fps. Superseded by 1.6.

- **Zoom on the 1× camera:** if the camera ignores the zoom ratio, FaultCam now falls back to cropping the picture. **Settings › Test: zoom by cropping** forces cropping, for comparison. The log now records which physical lens the 1× camera is using after each zoom.
- **Copy the report** now keeps FaultCam's own log. In 1.4 the clipboard cut kept only system messages. The system log in the shared file now has warnings and errors only, and FaultCam's log comes last.
- Trim and slow-mo copy log the range they copy. (The reported whole-clip slow-mo copy turned out to be correct: 5 s at 240 fps plays for 40 s at 30 fps.)

## 1.4 (versionCode 5), December 17, 2026

**Tested on Galaxy S24+:** Video mode records and saves again (not every resolution and frame rate tried yet). Copy the report works.

**Known problems**
- Pinch zoom does nothing on the 1× camera at 120 and 240 fps (the zoom number changes, the picture doesn't). At 30 and 60 fps it zooms from 1× to 10×. On 0.6× it works at every frame rate, up to 8×. The 1× camera contains all three back lenses, so at 30 and 60 fps zooming it to 3× or more should use the telephoto.
- The picture still darkens when recording starts at 120 and 240 fps.

**Fixed**
- **Video mode records again.** Sound reached the file writer before the first video key frame. The writer then started, found no video, and stopped with "The camera delivered no video". Sound from before the first key frame is now dropped (the clip starts at that frame anyway), and the writer waits for a key frame. The simulator now reproduces the 1.3 failure and passes with the fix.
- Switching lenses quickly could open the next camera while the last one was still opening or closing, a likely cause of the preview showing the wrong lens. FaultCam now waits until the previous camera has closed, for up to 2 seconds.

**New**
- **Settings > Report a problem.** "Send a problem report" opens the share sheet with a report file attached. It holds FaultCam's own log, the phone model and Android version, the camera report, and FaultCam's lines from the system log. "Copy the report" puts it on the clipboard instead. FaultCam still has no internet access, so you choose where the report goes.
- FaultCam keeps its own log file (about 1 MB, oldest lines dropped), so problems can be looked at without a PC or ADB. Crashes are written to it too.
- **Zoom check:** after you pinch, FaultCam checks whether the camera really zoomed. If the camera ignores zoom in that mode, it says "This camera doesn't zoom at N fps" and stops showing a zoom number.
- The camera report now lists the physical lenses behind each camera, to find out how the 3× telephoto can be reached.

**More logging** around Video mode (first frame after Record, skipped frames, key frames, Stop), lens opening and switching, and zoom.

## 1.3 (versionCode 4), December 17, 2026

**Fixed**
- Undid the 1.2 preview change, which made the camera fail with "The camera stopped (error 4)" at 120 and 240 fps.

**Tested on Galaxy S24+**
- 1080p at 120 fps records: Fault Watch saved a 15 s clip at 118.5 fps, and it plays back in FaultCam.

**Known problems**
- **Video mode records nothing.** Pressing Record shows "The camera delivered no video". Use Fault Watch for now.
- Pinch zoom shows a zoom number but doesn't zoom, at least at 240 fps. The 3× telephoto lens isn't offered.
- Switching lenses many times in a row can leave the preview on a different lens from the one selected. Restart the app if this happens.
- At 120 and 240 fps the picture darkens when recording starts. Before you record, the phone can expose each frame for up to 1/30 s. While recording, each frame gets at most 1/120 s, so dark areas get darker. A fix is planned. For now, add light or raise Brightness.
- With version 1.0, the logs showed the preview running at only about 14 fps in 120 and 240 fps modes. Testing 1.3 showed no obvious problem, but nobody has measured it.

**Under the hood**
- First build made on Windows with Gradle (`gradlew.bat assembleRelease`). Earlier builds were made on Linux.

## 1.2 (versionCode 3), December 17, 2026, withdrawn

- Tried to stop the picture darkening when recording starts, by running the preview at exactly 120 fps. Samsung's camera rejects that unless the video encoder is also attached, so the camera stopped with error 4. Don't install this version.

## 1.1 (versionCode 2), December 17, 2026

**Fixed**
- 120 and 240 fps modes were missing. Version 1.0 compared the camera session it received with the one it had opened. Android wraps high-speed sessions, so they never matched, and after 5 seconds every high-speed mode was ruled out.
- Ignores the list of "failed" modes that 1.0 saved, so the wrongly removed modes come back after updating.

## 1.0 (versionCode 1)

First version. Built and installed. Its screens, permissions and settings open on a Galaxy S24+, but no recording was tested.

- Camera screen: lens picker, resolutions and frame rates the phone allows, brightness, tap to focus, zoom, torch, sound, machine label, auto-stop.
- Fault Watch: rolling buffer, "Save the last…", "Keep going for…", "Save, keep watching", darkened screen while watching.
- Slow-motion player: speeds 1/16× to 2×, frame stepping, jog wheel, loop, trim, slow-mo copy, save a frame as a picture, labels and notes.
- Clips library: FaultCam clips and all phone videos, filters, sorting, bulk delete, Keep.
- Auto-clean by age and by a storage limit. Never deletes clips marked Keep or other apps' videos.
- Settings: quality, HEVC, volume-button actions, camera report, bring back removed modes.
- No internet permission and no third-party libraries.
