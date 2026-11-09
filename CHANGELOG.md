# Changelog

## 0.2.17

- Show the print countdown on the right side of the caption in the enlarged camera view.

## 0.2.16

- Retry a failed camera after one minute, with up to three additional retries at one-minute intervals.
- Reset the retry budget on live status or manual camera toggles; cancel retries when disabled.
- Keep the red border after all four retries fail, including streams stuck connecting.

## 0.2.15

- Outline the camera in red when its stream ends, stops or becomes unavailable, including in the expanded camera view.
- Clear the warning when retrying or when the stream reports live again.

## 0.2.14

- Hide the Next Filament Change card until the printer reports a positive filament-change countdown.
- Keep pending changes in their existing layout position, including a due change awaiting the next printer update.
- Let the remaining-time card use the available width when no filament change is scheduled.

## 0.2.13

- Add DEFAULT_LAYOUT to Docker, Compose and the UNRAID template (desktop, compact, mobile or large).
- Apply the configured layout once when the page receives settings; phones and tablets retain automatic Mobile layout.
- Preserve manual layout choices during the current page session, including choices made before settings finish loading.

## 0.2.12

- Remove the Back to status button. Double-click/double-tap the camera again or press Escape to return from camera focus mode.

## 0.2.11

- Double-click/double-tap the camera to show a camera-focused view at the selected layout's full width, keeping the normal header, sound notice and footer controls.
- Return by double-clicking again, pressing Escape or using Back to status; the live camera stream is preserved.
- Hide Enable sounds after successful enabling and show it again if audio is interrupted or blocked.

## 0.2.10

- Add a live local-time clock to the header, updated every second.
- Silently unlock Web Audio on tap instead of playing the actual alarm as a test.
- Use fresh alarm sources for repeat playback, and request another tap when browser audio is interrupted.

## 0.2.9

- Bundle four MP3 alerts and copy missing files into the writable /sounds folder at container startup, preserving existing files.
- Add a Sounds Folder host mount plus a Sound File selector, defaulting to /mnt/user/appdata/prusa-print-monitor/sounds/AlarmSoundEffect.mp3.
- Seed sounds before dropping startup privileges to the monitor user; retain playback compatibility with older single-file mounts.
- Document obtaining the local PrusaLink credential through the printer's Settings tab in Prusa Connect.

## 0.2.8

- Show the ready-sounds notice in green; keep muted, disabled, pending and error notices orange.
- Add the original large application illustration to the top of the README.
- Use the simplified logo for the web header, UNRAID icon and browser favicon. The UNRAID template now points to assets/app-icon.png.

## 0.2.7

- Place the conditional Acknowledge button in its own row above the Layout controls.
- Show Mute only after browser sounds have been enabled; show the muted/unmute status immediately.
- Add a simplified printer logo and a multi-resolution favicon.ico served locally for browser tabs.

## 0.2.6

- Alphabetize layouts: Across the Room, Compact Corner, Desktop, Mobile.
- Place Acknowledge beside Layout and show it only for a pending state-change alert.
- Automatically start phones and tablets in Mobile layout, including iPads using desktop-style identification.
- Hide Full screen on mobile devices while keeping manual layout selection available.

## 0.2.5

- Place the camera to the right of Printer Status in Desktop and Across the Room layouts on wide screens.
- Use a smaller Desktop preview (up to 360px wide) and a larger Across the Room preview (up to 640px wide).
- Preserve the existing Compact Corner and Mobile camera placement. Narrow screens continue to stack the feed.
- Change layout through CSS without restarting the camera stream.

## 0.2.4

- Fix RTSP camera startup by using the RTSP timeout option without the incompatible rw_timeout option. Retain rw_timeout for HTTP/HTTPS cameras.
- Wait for FFmpeg's exit status before logging a stream failure.
- Check the actual container FFmpeg RTSP option parser during image smoke tests.

## 0.2.3

- Log camera requests, FFmpeg errors, first video frames, stream endings and timeouts to the UNRAID container log with credentials redacted.
- Report camera status to the dashboard and stop streams that produce no complete frames for 15 seconds.
- Use explicit RTSP timeouts and single-threaded MJPEG encoding.
- Rename camera controls to Enable Camera / Camera Enabled.
- Add the application icon beside the dashboard name.

## 0.2.2

- Handle SIGTERM and SIGINT explicitly so Docker/UNRAID can stop the Python container cleanly.
- Wake polling waits on shutdown and stop active FFmpeg camera processes with bounded waits.
- Verify clean signal shutdown and Docker exit code 0 in regression and container tests.

## 0.2.1

- Correct the Sound File example to redalert.mp3 in the UNRAID template, Compose and documentation.
- Serve the mounted MP3 directly as audio/mpeg without audio conversion or caching.

## 0.2

- Use container port 8085 throughout the application, Docker health check, Compose, UNRAID template and documentation.
- Default alert repeats to 60 seconds.
- Show the camera stream URL without masking in the UNRAID template.
- Replace ALERT_SOUND_FILE and the Sounds directory mount with a Sound File host-file mount at the fixed container path /sounds.
- Configure alert audio through a single Sound File mount.
- Report disabled alerts/camera together in the existing dashboard notice row.
- Add an application version, dashboard version indicator, source tag and versioned Docker image.

## Before versioning

- Initial dashboard, Docker publishing, UNRAID template and application icon.
