# Changelog

Each version's number and Android `versionCode`. To update, install the new APK over the old one: your clips and settings are kept.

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
