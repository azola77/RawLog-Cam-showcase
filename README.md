# RawLog Cam

**Cinema-style Log video and full-sensor recording for phones the camera makers left behind.**

Versions: **0.6.8** (stable, Galaxy Note 20 Ultra only) and **0.7.0-beta9** (beta, any phone with Android 9 or newer). [Download from Releases](../../releases).

## Why I built this

I wanted to shoot Log on my phone: flat footage that keeps the highlights and shadows, so I can grade it properly in
DaVinci Resolve. Then I found out that Log video on phones is mostly a feature of new flagships. My phones have
capable sensors, but neither their own camera apps nor any app I tried would record Log on them: some needed a
different chip, some a newer phone, and some simply didn't work.

The second push came from cinema cameras. Shooting **open gate** on cameras like the Sony FX3 means recording the
whole sensor instead of a cropped 16:9 window and deciding the frame later, so one take can become both a landscape
film and a vertical reel. I wanted my phone's sensor used the same way: all of it, not just the part a normal video
mode keeps.

So I built the camera app I couldn't find.

## What it does

- **Log on phones that don't support it.** The app drives the phone's image processor with its own tone curve
  (RawLog) instead of waiting for the maker to add a Log mode. Pick RawLog, or S-Log3, LogC3, V-Log, F-Log or
  Apple Log so the clips work with existing LUTs and grading workflows.
- **Full sensor, open-gate style.** Records the sensor's whole 4:3 picture (4000x3000 on the Note 20 Ultra,
  2880x2160 on the Galaxy S8+) so one clip can be cropped to 16:9 and to 9:16 later. Lines on screen show both crops.
- **4K on a phone that keeps it from other apps.** The 2017 Galaxy S8+ only offers 4K video in Samsung's own camera
  app. RawLog Cam records **4032x2268** (slightly larger than standard 4K) straight from the sensor at a steady 30 fps.
- **It adapts to each phone, and proves it.** The app reads what the camera and video encoder say they can do, then
  **Check this phone** test-runs every demanding mode (4K, 60 fps, full sensor, Log) for a few seconds. Only modes that
  ran cleanly are offered. Phones often claim more than they can deliver; this way no mode that drops frames reaches
  you.
- **Grade-ready.** A "Normal colours" preview while shooting Log, and `.cube` LUT files that turn each Log type into
  standard colours in DaVinci Resolve, CapCut or VN.
- **Real camera controls, auto by default.** ISO, shutter (as speed or angle), focus with focus peaking, white balance
  in Kelvin and exposure compensation. Plus a histogram, a too-bright warning, frame guides, a sound meter and a
  counter for skipped frames.

## Screenshots

> **Illustrations.** These show the app's real screen on the Galaxy Note 20 Ultra: its controls, readouts, grid,
> level, crop lines and histogram. The picture in the viewfinder is a frame from my Bavaria trip (Obersee), filmed
> with Samsung's camera before RawLog Cam could record. The Log looks are simulated with the app's own Log curves,
> so they show how flat each profile is, not a real RawLog Cam recording.

<table>
<tr>
<td align="center" width="33%"><img src="docs/screenshots/standard.jpg" alt="Standard: normal colours" width="240"><br><sub>Standard: normal colours</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/slog3.jpg" alt="S-Log3: flat, for grading (simulated)" width="240"><br><sub>S-Log3: flat, for grading (simulated)</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/rawlog-60fps.jpg" alt="RawLog at 4K 60 fps (simulated)" width="240"><br><sub>RawLog at 4K 60 fps (simulated)</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="docs/screenshots/full-sensor-standard.jpg" alt="Full sensor with 16:9 and 9:16 crop lines" width="240"><br><sub>Full sensor with 16:9 and 9:16 crop lines</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/full-sensor-slog3.jpg" alt="Full sensor in S-Log3 (simulated)" width="240"><br><sub>Full sensor in S-Log3 (simulated)</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/settings.jpg" alt="Settings in plain words" width="240"><br><sub>Settings in plain words</sub></td>
</tr>
</table>

## Tested phones

| Phone | Android | What it records |
|---|---|---|
| Galaxy Note 20 Ultra (SM-N986B, Exynos 990) | 13 | 4K at 24, 30 and 60 fps; full sensor 4000x3000 up to 30 fps; all Log types |
| Galaxy S8+ (SM-G955F, Exynos 8895) | 9 | 4032x2268 at 30 fps; full sensor 2880x2160 at 30 fps; 1080p at 30 fps; Log (no 60 fps) |

Other phones: run **Settings → Check this phone**. It takes about a minute and tells you what works.

## How it gets there

Most of the work was finding out what each phone really does, not what it says it does:

- On the S8+, the camera driver mistook one kind of preview stream for a photo stream, and every test above 1080p
  stalled. The phone's system log, read over USB, showed why. The check now uses a preview the driver handles
  correctly.
- Some routes are simply too slow. Passing 4K frames through the graphics chip couldn't hold a steady 30 fps on the
  S8+, so there the camera writes straight into the hardware video encoder instead.
- Some camera drivers crash the whole phone if the sensor mode changes while the camera is running. The app never
  does that, on any phone: it closes and reopens the camera instead.

## Privacy

- **No internet permission.** Android blocks the app from the network entirely.
- **Permissions:** Camera and Microphone only (plus storage on Android 9, which needs it to save clips).
- **No tracking:** no analytics, ads, crash reporters or Google Play Services.
- **Where files go:** clips to `Movies/RawLogCam`; LUTs, camera logs and check reports to `Download/RawLogCam`.
  Nothing leaves the phone unless you copy it. App backup is turned off.

## Disclaimer

RawLog Cam is a personal hobby project, shared as is. You install and use it at your own risk. It pushes phone
cameras harder than their own apps do: phones may get warm, and rarely a phone may freeze or restart during
**Check this phone**. Don't rely on it for footage you can't afford to lose. The author is not responsible for any
damage to devices, or for lost recordings or data. See [LICENSE](LICENSE).

## Installing

1. Download the APK from [Releases](../../releases): **0.6.8** for the Galaxy Note 20 Ultra,
   or the **0.7.0-beta9** pre-release for other Android phones.
2. Copy it to the phone (USB file transfer, SD card or Quick Share) and open it in My Files. USB debugging is not
   needed.
3. Open **Settings → Check this phone** once.

The APK is signed with the author's own key. Signing certificate SHA-256:
`19f31699d4ca3af5b3acaed8591dcf5635a44a2e95c943e18f0b340e09d1fd81`

## Limits

- Video is 8-bit: these phones have no hardware 10-bit recording path for apps.
- 60 fps depends on the phone (the Note 20 Ultra main lens: yes; the S8+: no).
- RAW video is not planned: the tested phones deliver RAW frames too slowly and unevenly.

## Built with

Kotlin, Jetpack Compose, Camera2, MediaCodec and OpenGL ES. Written from scratch: no code from other camera apps is
used.

## Testing on other devices

Testing on other phones is by invitation: if you'd like to help, contact the author first. Invited testers attach the **Check this phone**
report to the **Device test report** issue template.

## License

RawLog Cam is closed source. The source code is private; this repository holds the description and the official APK
downloads. You may install the APK for personal use. See [LICENSE](LICENSE).
