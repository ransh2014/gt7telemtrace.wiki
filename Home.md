# TRACE — GT7 Telemetry Suite

**Telemetry Racing Analytics & Comparative Engine** — a free, open-source live dashboard, lap analyst and race analyst for Gran Turismo 7 on PS4/PS5.

- Website: https://gt7trace.netlify.app
- Setup guide: https://gt7trace.netlify.app/setup
- Issues: https://github.com/ransh2014/gt7telemtrace/issues
- License: MIT

## Install

| Platform | Command / download |
|---|---|
| Windows (Microsoft Store) | Search **TRACE: Racing Telemetry & Lap Analysis** in the Microsoft Store, or open it from the [website](https://gt7trace.netlify.app/setup) |
| Windows (winget) | `winget install ransh2014.TRACE` |
| Windows (Scoop) | `scoop bucket add gt7telem https://github.com/ransh2014/scoop-gt7telem` then `scoop install gt7telem/gt7telem` |
| Windows (Chocolatey) | `choco install gt7telem` |
| macOS, Apple Silicon (Homebrew) | `brew tap ransh2014/gt7telem` then `brew install --cask gt7telem` |
| Android (sideload) | `gt7telem-android.apk` (**TRACE Lite**) or `gt7telem-android-ai.apk` (**TRACE AI**, with the optional local AI wording) from the latest [release](https://github.com/ransh2014/gt7telemtrace/releases/latest); the phone receives the PS5's telemetry itself |
| Any OS (Python 3.10+) | `pip install gt7tracetelem` |
| Direct download | `gt7telem-windows.zip`, `gt7telem-macos.zip`, `gt7telem-linux.zip` or `gt7telem-source.zip` from the website or the latest [release](https://github.com/ransh2014/gt7telemtrace/releases/latest) |

Package-manager releases go through a review step, so a new version can take a little while to show up there. The direct downloads are always the latest build.

## Quick start

1. Launch TRACE. A menu opens with three tools: **Live Dashboard**, **Lap Analyst** and **Race Analyst**.
2. Make sure your PC and your PS4/PS5 are on the **same network**.
3. In the Live Dashboard, enter your console's IP address (or use **Auto-Detect**), then start a session in GT7.
4. Record laps, then open them in Lap Analyst (20 chart groups, A/B lap compare, replay) or Race Analyst (17 chart groups, with Corners and Consistency tabs).
5. Watch the **STRATEGY (est.)** panel in the Live Dashboard: fuel per lap, laps of fuel left, a finish check, a suggested pit-by lap, and an estimate of how your tyres are fading. GT7 doesn't send tyre wear, so the tyre figures are estimates. A refuel starts a new stint automatically; press **[ NEW TYRES ]** after a tyre-only stop. See the [[FAQ]] for what each number means.
6. In Lap Analyst, click **Export Lap Card (PNG)** to turn a lap into a shareable 1200x630 image (car, track, lap time, top speed, fuel used, speed trace and speed-coloured track map). Race Analyst has a matching **Export Race Card (PNG)**.
7. Open the **Corners**, **Theoretical** and (Race Analyst) **Consistency** tabs to see where your time goes. After each lap the Dashboard log also names the three corners that cost you the most time, and **VS TOP** shows your live gap to the fastest public leaderboard lap for that car and track.
8. Spoken fuel and tyre alerts, the update check and the top-lap ghost each have a checkbox in the Live Dashboard (**VOICE ALERTS**, **CHECK FOR UPDATES**, **TOP-LAP GHOST**). The **Records** link in the Launcher footer lists your best lap for every car and track. See the [[FAQ]] for details.
9. **LAN web dashboard (new in 1.0.0, off by default):** Tick **`WEB UI :8080`** in the Live Dashboard and open the address it shows from any phone, tablet or PC on the same Wi-Fi for a live, read-only dash: speedo, tacho with shift lights, gear, throttle/brake/steering trace, G-force circle, tyre temps and slip, fuel and strategy estimates, lap timing, delta, `VS TOP` and a live track map. Five pages (HUD, Inputs & G, Tyres & Fuel, Timing, Full), km/h or mph, dark or light theme, fullscreen and keep-screen-awake. It works with no internet and sends nothing to the internet.

**New in 1.6.0:**
- **Android gets the analysis tools:** driving coach (with spoken cues), setup advisor, race engineer, Driver DNA, practice plan, lap validation, dyno comparison, 3D replay export, friends groups and the `/overlay` page, with the same wording as the PC. Two APKs: **TRACE Lite** and **TRACE AI**.
- **Export to MoTeC (.ld)** (PC and terminal): writes a lap as a MoTeC log. Not yet opened in MoTeC i2 by the developer; please report problems.
- **Export video overlay** (PC and terminal, needs [ffmpeg](https://ffmpeg.org/download.html)): burns a lap's HUD into your own gameplay video.
- **Local AI wording** (optional, off by default): a small model on your own device rewords the coach's tips after a lap. Nothing is sent anywhere. Not offered in the Microsoft Store build. *Built with Llama.*
- **Share lap link** (optional, PC and Android): uploads one lap, after a confirmation, so anyone with the link can view it at `gt7trace.netlify.app/lap`. Deleted after 90 days or when you delete it.
See the [[FAQ]] and the [privacy page](https://gt7trace.netlify.app/privacy).

**Terminal edition (new in 1.5.0):** run `gt7telem tui` (or `TRACE.exe tui`, or the **Terminal UI** link in the Launcher footer) to use TRACE inside a terminal on Windows, macOS and Linux. Five screens (keys `1`-`5`, `?` for help): Live, Lap Analyst, Race Analyst, Records and Settings, with lap and race recording, auto lap, delta, coach cues and pit calls. It shares its code with the windows, so charts, analysis and exports match. On Windows use [Windows Terminal](https://aka.ms/terminal) for full colour and mouse support. Over SSH with no display, plain `gt7telem` opens it automatically.

TRACE sends a heartbeat to the console on **UDP port 33739** and receives telemetry on **UDP port 33740**. If nothing shows up, allow UDP 33740 through your firewall.

## Where your data lives

- Laps: `~/TRACE/laps`
- Settings: `~/.gt7telem`
- Run the Windows `.exe` or Linux binary from a folder you can write to and it stays portable instead, keeping laps and `settings.json` next to it.

## Troubleshooting

- **Windows SmartScreen warning:** click *More info* then *Run anyway*. `TRACE.exe` isn't code-signed yet (the SignPath Foundation application wasn't approved yet).
- **macOS "unidentified developer":** right-click `TRACE.app`, choose *Open*, then *Open* again. Still refused? Run `xattr -cr /Applications/TRACE.app` once. The macOS build is Apple Silicon only.
- **Linux:** run `chmod +x TRACE && ./TRACE`. It needs glibc 2.35 or newer (Ubuntu 22.04+, Fedora 36+, Debian 12+) and a desktop session.
- **`No module named 'tkinter'` (pip or source install):** on Ubuntu/Debian run `sudo apt install python3-tk`. On macOS, use Python from python.org.
- **No data coming in:** check the console IP, that both devices are on the same network and subnet, and that UDP 33740 isn't blocked by a firewall or VPN.

## Verify the Linux download (optional)

The Linux zip is signed with a dedicated GPG key. The public key is in the repo at `gpg-signing-key/trace-public-key.asc`.

```
gpg --import trace-public-key.asc
gpg --verify gt7telem-linux.zip.asc gt7telem-linux.zip
```

## Credits

Original UDP protocol work by [Bornhall](https://github.com/Bornhall/gt7telemetry). Car and track database by [ddm999](https://github.com/ddm999/gt7info). TRACE is a community tool and is not affiliated with Polyphony Digital or Sony Interactive Entertainment.
