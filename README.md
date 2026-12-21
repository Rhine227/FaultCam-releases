# FaultCam: test builds

FaultCam is a free Android camera app for troubleshooting machines. It records at the fastest frame rate your phone allows (up to 120 or 240 fps on some phones). **Fault Watch** keeps only the seconds before you press the button, and the slow-motion player steps through them frame by frame, so you can see exactly what jammed, slipped or sparked.

> **Early test version.** Most testing so far is on a Galaxy S24+, with a first check on a Galaxy Tab A9+, and some features haven't been tested on a real phone yet. That's what you're helping with. See [what works so far](FEATURES.md).

<p>
  <img src="screenshots/camera-video.jpg" width="240" alt="Camera screen in Video mode at 1080p 240 fps, showing about 462 MB a minute and room for 38 minutes">
  &nbsp;
  <img src="screenshots/camera-fault-watch.jpg" width="240" alt="Camera screen in Fault Watch mode: Last 5 s, +0 s after, machine label, Start watching button">
  &nbsp;
  <img src="screenshots/settings.jpg" width="240" alt="Settings: auto-delete after 30 days, storage limit, quality, HEVC, volume button action, darken screen while watching, camera report">
</p>

*Left to right: Video mode at 1080p 240 fps, which shows how much space a minute takes and how many minutes fit. Fault Watch, set to save the last 5 seconds (about 38 MB). Settings.*

## Download

**[⬇ Releases](https://github.com/Rhine227/FaultCam-releases/releases)**: open the newest one at the top, and under **Assets**, tap `FaultCam-X.Y.apk`.

Needs Android 10 or newer.

## Install

1. Download the APK on your phone. Or download it on a PC and copy it over.
2. Open it. Android will ask you to allow installs from your browser or file manager. Allow it for that app.
3. **Samsung phones:** if the install is blocked, turn off **Settings › Security and privacy › Auto Blocker**, install, then turn it back on.
4. Open FaultCam and allow **Camera** and **Microphone**. **Videos** is only needed for the "All phone videos" tab.

**Updating:** install the new APK over the old one. Your clips and settings are kept. Don't uninstall first: since 1.8 your clips live inside FaultCam, and uninstalling deletes them. To keep copies, use **Settings › Export all clips** first.

## What to test

1. **Camera screen:** pick the highest frame rate offered, then record about 10 seconds of something moving: a fan, a conveyor, a dropped object.
2. **Fault Watch:** set "Save the last…" to 10 seconds, start watching, wait a minute, then press stop. You should get a clip of about 10 seconds.
3. **Player:** play your clips at 1/8× and 1/16×, step frame by frame, try Trim and Slow-mo copy.
4. **Library and settings:** anything you like.

Pay attention to:
- Whether the frame rate you chose is the one you get. The player shows the clip's real frame rate.
- Brightness changing when recording starts. Fixed in 1.7 on the Galaxy S24+; please tell us if it still happens on your phone.
- Error messages, freezes and crashes. Note what you pressed just before.
- Anything confusing.
- **Budget phones and tablets:** since 1.11, 120 fps clips also play on devices whose video decoder refuses fast clips. Tested on a Galaxy Tab A9+. If a clip won't play on yours, please send a report.

## Report a problem or idea

**Email reports to rhine0227@gmail.com.** No account needed.

1. In FaultCam, open **Settings › Report a problem › Send a problem report**.
2. Type what you were doing and what went wrong.
3. Your email app opens with the address, subject and report file filled in (since 1.12). Tap send. On older versions, pick your email app and send it to **rhine0227@gmail.com**.

Use Send, not Copy: Copy only gives a short summary. The report holds FaultCam's log, your phone model, Android version and camera details. It contains no videos, photos or personal files.

Ideas and questions are welcome at the same address. If you have a GitHub account you can also [open an issue](https://github.com/Rhine227/FaultCam-releases/issues/new/choose).

## Privacy

FaultCam has **no internet permission**. It can't send anything anywhere. Your videos and problem reports stay on your phone unless you share them yourself. No ads, no accounts, no tracking.

## Documents

- [FEATURES.md](FEATURES.md): every feature and how far it's been tested
- [CHANGELOG.md](CHANGELOG.md): what changed in each version

The source code is private while the app is being tested.
