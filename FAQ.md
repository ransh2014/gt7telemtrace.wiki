# FAQ

Back to [[Home]] · [[Install]] · [[Troubleshooting]]

## Does this work on PS5?

Yes. The telemetry UDP stream is identical on PS4 and PS5. Just set your PS5's IP in the Live Dashboard the same way.

## What's the difference between Lap Analyst and Race Analyst?

**Lap Analyst** compares two individual laps in detail: 19 chart groups, sector timing, heat maps, A/B compare, replay, Corners and a Theoretical-best lap. **Race Analyst** compares two full race sessions side by side, with synced replay, CSV/HTML export, and Corners and Consistency tabs across the whole race.

## What do the STRATEGY (est.) numbers in the Live Dashboard mean?

- **FUEL/LAP** is the median fuel burn over your last few clean laps. A lap with a refuel, or the laps after a restart, are ignored, so one thirsty lap can't skew it.
- **FUEL LAPS** is how many laps the fuel you have left will cover.
- **FINISH** (races only) shows how many laps of fuel you'd have spare, or how far short you are. **PIT BY** is the lap to come in on to keep half a lap of fuel in hand. Practice and time trial have no race length, so only PIT BY shows there.
- A leading **~** means the figure is based on fewer than 3 laps.
- **PACE LOSS** is how much slower your recent laps are than your best lap of the stint, **TREND** is the per-lap change, and **TYRES** turns that into Fresh / Good / Fading / Worn.

GT7 doesn't send tyre wear at all, so the tyre figures are **estimates**. Fuel burn-off makes the car quicker as a stint goes on, which hides some wear, so they under-read rather than over-read. A refuel starts a new stint automatically; for a tyre-only stop press **[ NEW TYRES ]**.

## How do I share a lap or a race?

Load the lap in Lap Analyst and click **Export Lap Card (PNG)** in the EXPORT panel. You get a 1200x630 image with the car, track, lap time, headline stats, the speed trace cut into sectors with their times, a speed-coloured track map and the fuel used, ready to post anywhere. In Race Analyst, **Export Race Card (PNG)** makes the matching card for a race: every lap time with the best highlighted, a track map, stop laps and fuel per lap.

## How do I share a lap as a link?

Load the lap in Lap Analyst (PC or Android) and click **Share lap link**. TRACE first says "This uploads this lap's telemetry so anyone with the link can view it. It is deleted after 90 days or when you delete it." and sends nothing until you confirm. It then copies a link like `https://gt7trace.netlify.app/lap?id=...` that opens a read-only page with the car, track, lap time, speed, throttle and brake traces and a track map. Use **Delete shared lap** to remove it early (from the device that shared it). It needs the same free account as the leaderboard (display name only) and is limited to 20 shares a day. Links are unlisted and the page isn't indexed by search engines. Details: [privacy page](https://gt7trace.netlify.app/privacy#shared-laps).

## What is the local AI wording?

An optional, off-by-default extra. A small language model (Llama 3.2 1B Instruct) on your own device rewords the coach's tips after a lap. The rules decide what to say; a check throws the AI's sentence away unless every number, corner label and direction word is unchanged. It never runs while you drive, there is no chat, and nothing is sent anywhere. PC: tick **LOCAL AI WORDING** (it warns you and shows the download size first). Android: install the separate **TRACE AI** app. It is not offered in the Microsoft Store build. *Built with Llama*; Llama 3.2 is licensed under the [Llama 3.2 Community License](https://www.llama.com/llama3_2/license/).

## What are Export to MoTeC and Export video overlay?

Both are in Lap Analyst on the PC (and the terminal edition), not on Android. **Export to MoTeC (.ld)** writes the open lap as a MoTeC log (it has not been opened in MoTeC i2 by the developer yet, so please report any file i2 refuses). **Export video overlay** burns the lap's HUD (speed, gear, rpm, pedals, steering, timer, delta, map) into your own gameplay video: pick the second where the lap starts, check the preview, export. It needs ffmpeg installed separately; audio is copied untouched and your original video is never changed.

## Can I change how often samples are recorded?

Yes. The Live Dashboard has an optional **REC RATE** dropdown (10 / 20 / 30 / 60 Hz). It only affects Record Lap / Record Race, and it never invents data between real packets; it just thins samples to the rate you pick. Laps and races recorded at different rates still compare correctly.

## Why is TRACK a dropdown instead of a text box?

GT7's telemetry doesn't report a track ID the way it does a car ID, so TRACE guesses the track from where the lap starts ("Looks like X - use it?", never filled silently; in a race it shows about one lap in, once you cross the start line). A free-typed name would quietly split one track's laps across spellings like "suzuka" and "Suzuka Circuit". The dropdown is a searchable picker seeded from the community gt7info course database (120+ circuits and layouts).

## A new GT7 track or car isn't in the list. What do I do?

Run `add_track.py` (or `add_car.py`) from the Python source download. If you installed with pip, Chocolatey or WinGet, the same tools are `gt7telem-add-track` and `gt7telem-add-car`. The entry is saved next to your settings so it survives upgrades, and appears next time you open the Dashboard.

## Where are my recorded laps saved?

Almost always `~/TRACE/laps`, so an upgrade can't wipe them. That covers pip installs, the Python source download, the macOS app, and Chocolatey/WinGet installs. The one exception: a standalone `.exe` or binary unzipped into a folder you can write to stays portable and creates a `laps` folder next to itself. Lap Analyst and Race Analyst read from there automatically.

## How does the lap leaderboard work?

Load a lap in Lap Analyst and click **Submit to Leaderboard** in the LEADERBOARD panel. Submitting needs a free account (a display name only, no email or password); if you skipped that at first launch it offers to create one right there. It then asks for the PSN name to show on the row (remembered for next time) and submits your car, track, lap time and a compact input trace. You can also browse the leaderboard in any browser at https://gt7trace.netlify.app/leaderboard.

## Is my leaderboard submission public?

Yes. The leaderboard is public by design, so anyone using TRACE can see the Top-10 for a car and track and download a lap as a ghost. Use a PSN name you're fine having attached to that lap time. Physically impossible times are rejected automatically, and suspiciously fast first times for a car and track are held for manual review before they publish. See https://gt7trace.netlify.app/privacy for exactly what is and isn't collected.

## What's the Consensus tab in Lap Analyst?

Click **Load Community Line** in the LEADERBOARD panel to pull a community-average speed/throttle/brake line, computed from the current top-10 laps for your loaded car and track, and overlay it on your own lap. It needs at least one other public submission for that car and track to show anything.

## How do I verify the Linux download hasn't been tampered with?

Every Linux release zip is signed with a dedicated GPG key. Get the public key from the repo (`gpg-signing-key/trace-public-key.asc`), then run:

```
gpg --import trace-public-key.asc
gpg --verify gt7telem-linux.zip.asc gt7telem-linux.zip
```

A "Good signature" result confirms the file matches what was built in CI. (GPG will also warn that the key isn't certified by a trusted signature; that's normal for a key you've just imported.)

## Why does Windows say the app is unrecognized?

`TRACE.exe` isn't code-signed yet, which is expected for an indie tool. Click **More info**, then **Run anyway**. TRACE applied for a free certificate through the SignPath Foundation but wasn't approved yet (they want more public adoption first), so it will reapply later. If your antivirus quarantines it, that's a false positive common with PyInstaller-built apps.

## Is there an Android app?

Yes. `gt7telem-android.apk` (**TRACE Lite**) on the [latest release](https://github.com/ransh2014/gt7telemtrace/releases/latest) is a standalone phone version of the Live Dashboard, Lap Analyst and Race Analyst, and since 1.6.0 it has the coaching and analysis tools too. `gt7telem-android-ai.apk` (**TRACE AI**) is the same plus the optional local AI wording. The phone receives your PS5's telemetry over Wi-Fi itself, so no PC is needed. It is sideloaded, not on the Play Store; see [[Install]].

## Is there a native macOS app?

Yes. `TRACE.app` is built automatically on a GitHub-hosted Apple Silicon runner for every release. On an older Intel Mac, use the pip install or the Python source download.

## Where does the telemetry protocol come from?

The GT7 UDP telemetry stream was reverse-engineered by the community, notably [Bornhall's gt7telemetry](https://github.com/Bornhall/gt7telemetry), which worked out the decryption and packet structure. TRACE's core data layer is built on that work.

## Where do car and track names come from?

GT7 only reports a numeric car ID and no track ID at all. Both the car lookup and the TRACK dropdown are sourced from [ddm999's gt7info](https://github.com/ddm999/gt7info) community database.

## What do the Corners, Theoretical and Consistency tabs do?

- **Corners** (Lap Analyst) finds each corner on the loaded lap and, with Compare on and your PB loaded as lap B, scores it against the same corner on the PB: brake point, minimum speed, throttle-on point and time gained or lost. After each lap, the Dashboard log and this tab name the three corners costing you the most time.
- **Corners** (Race Analyst) scores every lap of a race corner by corner, with a lap x corner heat-map plus the average per corner. The **Corner baseline** button switches between the best lap of the race and your saved PB lap for that car and track.
- **Theoretical** (Lap Analyst) stitches the fastest micro-sector from each of your laps on a car and track into the lap you could drive, and shows which zones hold your best real lap back.
- **Consistency** (Race Analyst) shows lap-time spread, trend, a 0-100 consistency score and your most and least consistent corners. Pit laps and spins (more than 7% off your best) are left out.

## What is VS TOP in the Live Dashboard?

The live gap to the fastest public leaderboard lap for your current car and track. The Dashboard fetches that lap once per car and track per run (a single read-only request) and compares you against it as you drive. It's skipped silently when you're offline or nobody has set a lap. Untick **TOP-LAP GHOST** to turn the request off.

## Does TRACE read alerts out loud?

Yes. Fuel-low and tyre hot/cold alerts on the Dashboard are spoken through your system's voice. It's built into Windows and macOS; on Linux install `speech-dispatcher` or `espeak-ng`. If no voice is available it falls back to the alert sound. Untick **VOICE ALERTS** to mute it, or **NOTIFICATIONS** to turn off the new-PB and race-end pop-ups and sounds.

## Does TRACE check for updates?

Yes. On startup the Launcher asks GitHub whether a newer release exists and shows a small banner if so. That request goes to GitHub only and carries no version, ID or usage data. Untick **CHECK FOR UPDATES** in the Live Dashboard header to switch it off. See https://gt7trace.netlify.app/privacy for the full details.

## Where can I see my best laps?

The **Records** link in the Launcher footer opens your best lap for every car and track, built from your saved laps.

## How do I get help or report a bug?

Open an issue: https://github.com/ransh2014/gt7telemtrace/issues

## How do I record laps without pressing a button?

Tick **AUTO LAP** in the Live Dashboard's Preferences row. In time trial, practice and free run it arms Record Lap by itself once you are driving and saves every lap; races already start on their own. It is off by default.

## Why did TRACE ask me to pick a track when saving?

No track was set, so it would have saved as "unknown". The box lists the likeliest tracks first (matched from where the lap started and its length); pick one or save as unknown. TRACE also warns about this when you start recording.

## Can duplicate or junk laps get saved? How do I clean them up?

Laps that are too short, never moved, or identical to the lap just saved are refused. For copies that already exist, Lap Analyst's **Find Duplicate Laps** button moves the extras into a `_duplicates` folder; nothing is deleted.

## How do I see my telemetry on my phone or tablet?

In the Live Dashboard tick **`WEB UI :8080`** and **`ALLOW REMOTE`**, then open the address shown next to them (for example `http://192.168.1.5:8080`) in the phone's browser. The phone must be on the same Wi-Fi as the PC. Click the address in the Dashboard to copy it. Swipe left/right or tap the tabs to change page; on a computer use the `1`-`5` or arrow keys.

## Is the web dashboard safe?

It is read-only (the page can't send anything to TRACE or your console), off by default and local to your network. With only `WEB UI` ticked it listens on this PC only. With `ALLOW REMOTE` it listens on your whole local network and has **no password**, so anyone on the same Wi-Fi/LAN could open it and watch your live telemetry. Only use `ALLOW REMOTE` on a network you trust, and untick it when you're done.

## Does it need the internet?

No. The page, its code and its fonts are built into TRACE and the live values travel only over your own network.

## Can I change the port or the update rate?

Yes, edit `WEBUI_PORT` (default 8080) and `WEBUI_HZ` (default 30, allowed 5-60) in `settings.json` while TRACE is closed. The `WEB UI :8080` label shows the port in use.

## Can I keep the phone screen on?

Press **AWAKE** at the top of the page (uses your browser's Screen Wake Lock; not every browser supports it, in which case raise the phone's screen timeout instead).
