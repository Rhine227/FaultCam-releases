# FaultCam features

FaultCam is a camera app for troubleshooting machines. Point it at a jam, a misfeed or a sticking valve and it records at the fastest frame rate your phone lets apps use. Fault Watch records all the time and keeps only the last few seconds, so you press one button right after the fault happens. The player then steps through the clip frame by frame, or plays it at down to 1/16 speed, so you can see what happened.

- Android 10 or newer.
- No internet permission. Nothing you record leaves the phone unless you share it yourself.
- No ads, no accounts, no tracking.

## How far each feature has been tested

FaultCam is in early testing. Each feature below is marked with how far it has been checked:

- ✅ **Works**: tested on a real phone (Galaxy S24+).
- 🧪 **Built, not yet tested on a real phone**: the code is written, and some of it has passed automated tests on a PC. Please try it and report what happens.
- ⚠️ **Known problem**: see the note under that feature.

## Camera screen

The camera screen was redesigned in 1.13, which is not yet tested on a phone. The camera pictures on this page are from an earlier version.

<img src="screenshots/camera-video.jpg" width="240" alt="Camera screen in Video mode"> &nbsp; <img src="screenshots/camera-lenses.jpg" width="240" alt="Camera chips scrolled to show the lenses Front, Front 2 and the Light setting">

| Feature | Status |
|---|---|
| Live preview, with a **lens pill** over the bottom of the picture: each back lens (**Wide 1×** and **Ultra-wide 0.6×** on the S24+) and the front cameras (**Selfie**, **Selfie wide**) | ⚠️ Works. The S24+'s 3× telephoto has no button of its own: it sits inside the 1× camera and is reached by zooming 1× to 3× or more (at 30 and 60 fps). Once, after switching lenses many times, the preview showed a different lens from the one selected; restarting fixed it |
| **Video** and **Fault Watch** modes, switched in the strip under the shutter. The **thumbnail** of the last clip opens the library, and **Flip** switches between back and front cameras | ✅ New look in 1.13 used on the S24+ (Dec 23) |
| While capturing, a **red dot and the time** in large type at the top, readable from a distance. The dot turns into a grey ring when nothing new is being kept | ✅ New in 1.13. Works on the S24+ at 1080p 240 |
| A **No picture** card when the camera sends nothing for 2 s, and a **Paused** card while Fault Watch waits on an earlier clip that is still saving | 🧪 New in 1.13. Seen on an emulator |
| A press within ½ s of Stop doesn't start a new recording (button and volume keys) | 🧪 New in 1.13. Seen on an emulator |
| The real frame rate shows in amber next to the time when the phone delivers less than 90% of what you asked for ("118 fps"), and the Saved line says "Phone delivered 118 fps, not 240" | 🧪 New in 1.13. Seen on an emulator |
| **Machine label** just above the shutter: shows the label clips get ("No machine" when none), tap to change it. Fades while capturing | 🧪 New in 1.13 (round 4). Seen on an emulator |
| **Top bar**: torch and sound at the left, quality in the centre, the **Settings** gear at the right. Each shows what is set and opens a small picker under it. The **four-dot button** opens a grid with Length, After the press and Brightness (only Length while watching, nothing while recording a video). The picture fills the screen's width and the buttons lie over it, like Samsung's camera | ✅ New in 1.13. Used on the S24+ at 1080p 240 |
| **Zoom stops** 2 and 3 on the lens pill for the back 1× lens, where the phone can zoom that far | 🧪 New in 1.13 (round 4) |
| The **Saved** line under the picture: 8 s with Review and Delete when stopped, 4 s without buttons while still watching | 🧪 New in 1.13 (round 4). Seen on an emulator |
| **Video mode recording** | ✅ Fixed in 1.4 and working on the S24+ (not every resolution and frame rate tried yet). In 1.3 it failed with "The camera delivered no video" |
| Shows how much space recording takes and how long will fit, for example "About 462 MB a minute, room for 38 min" | ✅ Shown on the S24+ |
| Lists only the resolutions and frame rates this phone lets apps use: 30, 60, 120 or 240 fps where available | ✅ 120 and 240 at 1080p and 720p appear on the S24+ |
| 1080p and 720p at 120 fps | ✅ Records at 117 to 119 fps |
| 1080p and 720p at 240 fps | ✅ Records at 236 to 240 fps (short Fault Watch clips, and a 15.7 s Video clip at 720p) |
| The picture keeps the same brightness when recording starts at 120 and 240 fps (the preview shows what will be recorded) | ✅ Fixed in 1.7. Before, dark areas went darker as soon as recording started |
| Recording starts on the button press, with no delay | ✅ From 1.7. 🧪 1.13 fixes a late start of up to ½ s that could happen at 120 and 240 fps |
| **Brightness slider** (four-dot grid), from −2 to +2 in nine steps, with **Auto** to go back to 0. Darker also means less motion blur | 🧪 |
| Tap to focus and set exposure on a spot. "Focus held ✕" releases it | 🧪 |
| Pinch to zoom | ✅ 1×: 1× to 10× at 30 and 60 fps, going through the 3× telephoto. 0.6×: up to 8× at every frame rate. ⚠️ 1× can't zoom at 120 and 240 fps: the S24+ blocks it for apps, so from 1.6 FaultCam says so when you pinch |
| Torch (flash on constantly) | 🧪 |
| Sound on or off | 🧪 |
| Machine label: tag clips with the machine or line they came from | 🧪 |
| The machine picker lists the machine used last first, marked "(last used)" | ✅ Works on the S24+ (1.10) |
| Labels with dots or odd characters ("Pump 3...", emoji, no-break spaces) give clips that show in the list, with tidy file names | ✅ Works on the S24+ (1.10): "Pump 3..." clips from 1.9 show and play again |
| Each fresh start begins with no label. Pressing Record or Start watching without one asks for it first: a saved label, a new one, or Skip (Settings: **Ask for a machine label before recording**, on by default) | ✅ From 1.7 |
| Settings › **Manage machine labels**: rename or remove saved labels. Clips keep their label | ✅ From 1.7 |
| Settings › **Open in**: Fault Watch (default), Video, or the mode used last | ✅ From 1.7 |
| Auto-stop: stop recording on its own after a set time (**Stop by itself after…** under Length in the four-dot grid, in Video mode) | 🧪 |
| Stops you starting a recording when less than 400 MB is free | 🧪 |
| While Fault Watch runs, warns when the phone is nearly full (less than about one clip plus 200 MB). A clip that doesn't fit waits for space to be freed: up to 10 minutes, but on Android 14+ at most 2½ minutes after leaving FaultCam. A newer clip never waits behind an older one | 🧪 New in 1.13. Seen on an emulator |
| A long "Save the last…" that doesn't fit next to its own clip is made shorter, and the screen says so at the start | 🧪 New in 1.13. Seen on an emulator |
| Warns when the phone is hot enough to drop frames | 🧪 |
| **Problem cards**: low storage, a very hot phone, the camera stopped (**Try again**), a camera mode that failed, and a recording that stopped early stay on a red card just above the controls (over the picture in landscape) until you tap OK or the problem is fixed (No picture and Paused have no OK: they go when the problem does) | ✅ The camera-stopped card and Try again work on the S24+. 🧪 The other cards |
| **Undo** after **Delete** on the Saved line: the clip is kept for 6 s in case you change your mind | ✅ Works on the S24+ (1.10) |
| If storage runs out during a recording, what was already recorded is kept and you're told how many seconds were saved | 🧪 New in 1.10. Passes PC tests |
| Volume buttons and Bluetooth camera remotes can start and stop recording (your choice of action) | 🧪 |
| Home-screen shortcuts: long-press the icon for **Fault Watch** or **Clips** | 🧪 |

## Fault Watch

<img src="screenshots/camera-fault-watch.jpg" width="240" alt="Camera screen in Fault Watch mode">

Fault Watch records continuously but only holds on to the last few seconds. Press the button right after the fault and FaultCam saves just that part. You can't miss it, and the phone doesn't fill up with hours of video.

| Feature | Status |
|---|---|
| **Save, keep watching** right after starting a new Fault Watch, while a long clip from the last one is still saving | 🧪 Fixed in 1.13. Passes PC tests |
| Continuous recording into a rolling buffer, saving the last N seconds when you press stop | ✅ At 1080p 120, saved 15 s at 118.5 fps. Working as intended in further testing |
| Change "Save the last…" straight from the camera screen in three taps: the four dots, Length, then the length. While watching it can go up to the length you started with. The screen shows the clip size, for example "about 38 MB a clip" | 🧪 New way in 1.13. Works on an emulator |
| **After the press** in the four-dot grid (**No extra time** when off): carry on recording for a few seconds after the press, to catch what happens next | 🧪 |
| **Save, keep watching**: save a clip without stopping the watch. If the clip can't reach the moment of the press, it says how much is missing and why | ✅ Works on the S24+ at 1080p 240 (1.13). 🧪 The warning |
| **Hold to discard**: while watching, hold the left button for 1 second to stop without saving. A red ring fills while you hold. A tap only shows a hint | ✅ Works on the S24+ (1.10) |
| Darken the screen while watching, to save battery and heat. Recording carries on, and the dark screen shows only the dot, the time and a low frame rate | 🧪 |
| Leaving the app while watching saves the buffer, so nothing is lost | ✅ Works on the S24+: swiped away at 1080p 240, 30 s saved |
| **Save service**: swiping FaultCam away, or the phone closing it, while a clip is still saving no longer cuts the save off. A "Saving fault clip" service finishes it (the notice may stay hidden on Android 13 and newer) | ✅ Works on the S24+ (1.10): Fault Watch and Video mode at 1080p 240, swiped away while saving |
| Short buffers stay in memory, so watching for hours doesn't wear the storage. Long ones use a temporary file | 🧪 Passes PC tests |
| Saving copies the video without re-encoding it, so it's fast and loses no quality. A clip can start up to ½ s earlier than asked | 🧪 Passes PC tests |

## Slow-motion player

| Feature | Status |
|---|---|
| Plays FaultCam clips | ✅ |
| Speeds 1/16×, 1/8×, 1/4×, 1/2×, 1× and 2× | 🧪 |
| Slow motion shows every frame: at ¼ speed and slower no frame is skipped, even when the phone is busy | ✅ Smooth on the S24+ (1.10) |
| Step one frame back or forward, and a jog wheel for fine scrubbing | 🧪 |
| Plays on budget phones and tablets whose video decoder refuses fast clips: falls back to a plainer decoder, then a software one | ✅ Tested on a Galaxy Tab A9+ (1.12): 480p 120 clips play smoothly and show thumbnails |
| Timeline scrubbing | 🧪 |
| Jump to the moment the Fault Watch button was pressed | 🧪 |
| Loop a marked section ("Loop from here" and "Loop to here") | 🧪 |
| Sound plays at ½ speed and faster | 🧪 |
| Zoom into the frame | 🧪 |
| Trim to the marked part, saved as a new clip or replacing the original | ✅ Works on the S24+. From 1.10, other apps' videos only offer "Save as a new clip" (checked on a Samsung video) |
| Slow-mo copy: export a slowed-down copy that any player or messaging app shows in slow motion. The copy has no sound | ✅ Works with and without loop marks on the S24+ |
| Save the current frame as a picture, into the FaultCam album | 🧪 |
| Label and note on each clip | 🧪 |
| Share, and delete | 🧪 |
| Opens videos from other apps: **Open with** or **Share to** FaultCam's "Slow-motion player" | 🧪 |

## Clips library

| Feature | Status |
|---|---|
| **FaultCam clips** and **All phone videos** tabs | 🧪 |
| Filter by machine, by "Over 100 MB" or by "Older than 30 days" | 🧪 |
| Sort by newest or by largest | 🧪 |
| Select many clips and delete them together | ✅ Deletes work. Before 1.8 the Samsung gallery could keep showing deleted clips for a while; new clips are no longer in the gallery |
| **Private storage** (1.8): clips stay inside FaultCam, apart from the phone's gallery | ✅ |
| Star a clip as **Keep**: auto-clean never deletes it | ✅ Starring works, and auto-clean ran on the S24+ (1.13) |
| **Share › Save a copy to the phone** (1.8): copies clips to DCIM › FaultCam › the machine's folder. The clip stays in FaultCam | ✅ |
| Settings › **Export all clips** (1.8): copies every clip out, for a PC, a new phone or before uninstalling | ✅ |
| Clips are deleted if FaultCam is uninstalled or its storage is cleared. Export first | By design (1.8) |

## Keeping the phone from filling up

| Feature | Status |
|---|---|
| Auto-clean: delete FaultCam clips after a set number of days, checked once a day and after a restart | ✅ Works on the S24+ (1.13) |
| Auto-clean writes each run, and each clip it deletes with the reason, to FaultCam's log (in problem reports) | 🧪 New in 1.13. Seen on an emulator |
| Storage limit: over the limit, the oldest clips go first. Clips from the last few days are spared | 🧪 Rules pass PC tests |
| Never deletes clips marked Keep, copies saved to the phone, or videos from other apps | 🧪 Rules pass PC tests |
| Deletes leftovers of recordings cut short by a crash or a flat battery: only files that can't be played and haven't been written to for an hour, never a file still being written | 🧪 Built in 1.8, made safer in 1.10. From 1.13, nothing is deleted while storage isn't ready or a file can't be read |
| **Recovered clips come back starred**: a playable clip missing from FaultCam's list (after a crash or a reset of the list) is added back, starred as Keep, so auto-clean can't remove it | 🧪 New in 1.10. Worked on an emulator |
| Changing auto-clean in Settings doesn't freeze the screen | 🧪 New in 1.10 |

## Settings

<img src="screenshots/settings.jpg" width="260" alt="Settings screen">

| Feature | Status |
|---|---|
| Quality: Smaller files, Standard or More detail | 🧪 |
| Space-saving format (HEVC): files about a third smaller. Turn it off if an older PC can't play your clips | 🧪 |
| Camera report: every mode the phone's cameras report to apps. Use it if a frame rate you expect is missing | 🧪 |
| Bring back removed camera modes. FaultCam stops offering a mode after it fails twice | 🧪 |
| Shows a notice the next time you open the app after a crash | 🧪 |
| **Report a problem** (1.4): send a report with FaultCam's log, the phone model and Android version and the camera report. From 1.11 Send opens an email to the tester inbox with everything filled in, and Copy copies a short summary. FaultCam keeps its own log file for this | ✅ Sending works, with the email filled in (1.12, phone and tablet). 🧪 The short summary |
