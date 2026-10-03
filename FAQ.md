# FAQ

Back to [[Home]] · [[Install]] · [[Troubleshooting]]

## Does this work on PS5?

Yes. The telemetry UDP stream is identical on PS4 and PS5. Just set your PS5's IP in the Live Dashboard the same way.

## What's the difference between Lap Analyst and Race Analyst?

**Lap Analyst** compares two individual laps in detail: 17 chart groups, sector timing, heat maps, A/B compare and replay. **Race Analyst** compares two full race sessions side by side, with synced replay and CSV/HTML export.

## What do the STRATEGY (est.) numbers in the Live Dashboard mean?

- **FUEL/LAP** is the median fuel burn over your last few clean laps. A lap with a refuel, or the laps after a restart, are ignored, so one thirsty lap can't skew it.
- **FUEL LAPS** is how many laps the fuel you have left will cover.
- **FINISH** (races only) shows how many laps of fuel you'd have spare, or how far short you are. **PIT BY** is the lap to come in on to keep half a lap of fuel in hand. Practice and time trial have no race length, so only PIT BY shows there.
- A leading **~** means the figure is based on fewer than 3 laps.
- **PACE LOSS** is how much slower your recent laps are than your best lap of the stint, **TREND** is the per-lap change, and **TYRES** turns that into Fresh / Good / Fading / Worn.

GT7 doesn't send tyre wear at all, so the tyre figures are **estimates**. Fuel burn-off makes the car quicker as a stint goes on, which hides some wear, so they under-read rather than over-read. A refuel starts a new stint automatically; for a tyre-only stop press **[ NEW TYRES ]**.

## How do I share a lap?

Load the lap in Lap Analyst and click **Export Lap Card (PNG)** in the EXPORT panel. You get a 1200x630 image with the car, track, lap time, thirds, headline stats, a speed-coloured track map and the speed and pedal traces, ready to post anywhere.

## Can I change how often samples are recorded?

Yes. The Live Dashboard has an optional **REC RATE** dropdown (10 / 20 / 30 / 60 Hz). It only affects Record Lap / Record Race, and it never invents data between real packets; it just thins samples to the rate you pick. Laps and races recorded at different rates still compare correctly.

## Why is TRACK a dropdown instead of a text box?

GT7's telemetry doesn't report a track ID the way it does a car ID, so there's nothing to auto-detect. A free-typed name would quietly split one track's laps across spellings like "suzuka" and "Suzuka Circuit". The dropdown is a searchable picker seeded from the community gt7info course database (120+ circuits and layouts).

## A new GT7 track or car isn't in the list. What do I do?

Run `add_track.py` (or `add_car.py`) from the Python source download. If you installed with pip, Chocolatey or WinGet, the same tools are `gt7telem-add-track` and `gt7telem-add-car`. The entry is saved next to your settings so it survives upgrades, and appears next time you open the Dashboard.

## Where are my recorded laps saved?

Almost always `~/TRACE/laps`, so an upgrade can't wipe them. That covers pip installs, the Python source download, the macOS app, and Chocolatey/WinGet installs. The one exception: a standalone `.exe` or binary unzipped into a folder you can write to stays portable and creates a `laps` folder next to itself. Lap Analyst and Race Analyst read from there automatically.

## How does the lap leaderboard work?

Load a lap in Lap Analyst and click **Submit to Leaderboard** in the LEADERBOARD panel. Submitting needs a free account (a display name only, no email or password); if you skipped that at first launch it offers to create one right there. It then asks for the PSN name to show on the row (remembered for next time) and submits your car, track, lap time and a compact input trace. You can also browse the leaderboard in any browser at https://gt7trace.netlify.app/leaderboard.

## Is my leaderboard submission public?

Yes. The leaderboard is public by design, so anyone using TRACE can see the Top-10 for a car and track and download a lap as a ghost. Use a PSN name you're fine having attached to that lap time. Physically impossible times are rejected automatically, and times beating the record by more than 20% are held for manual review before they publish. See https://gt7trace.netlify.app/privacy for exactly what is and isn't collected.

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

`TRACE.exe` isn't code-signed yet, which is expected for an indie tool. Click **More info**, then **Run anyway**. TRACE has applied for a free certificate through the SignPath Foundation. If your antivirus quarantines it, that's a false positive common with PyInstaller-built apps.

## Is there a native macOS app?

Yes. `TRACE.app` is built automatically on a GitHub-hosted Apple Silicon runner for every release. On an older Intel Mac, use the pip install or the Python source download.

## Where does the telemetry protocol come from?

The GT7 UDP telemetry stream was reverse-engineered by the community, notably [Bornhall's gt7telemetry](https://github.com/Bornhall/gt7telemetry), which worked out the decryption and packet structure. TRACE's core data layer is built on that work.

## Where do car and track names come from?

GT7 only reports a numeric car ID and no track ID at all. Both the car lookup and the TRACK dropdown are sourced from [ddm999's gt7info](https://github.com/ddm999/gt7info) community database.

## How do I get help or report a bug?

Open an issue: https://github.com/ransh2014/gt7telemtrace/issues
