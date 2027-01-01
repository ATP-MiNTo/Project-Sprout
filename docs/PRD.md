# Project Sprout: Product Requirements

Status: draft for review, 2027-01-02. No code exists yet.

## 1. Summary

A Windows desktop app where you grow plants from seed in a small soil plot. Plants follow a simplified model of real biology and keep growing while the app is folded to the tray.

Visual reference: [Plant Growth Simulation by Jack Kim](https://youtu.be/nBo0srgfLCw).

## 2. Goals

- Plants react to light, water, temperature and care.
- The look is close to the reference video.
- The app is relaxing to use.
- The app stays light: no drawing when nothing changes, no GPU use in the tray.
- The project is open source on GitHub under the MIT license.

## 3. Not in the first version

- Balcony and other garden types (planned later as a large change)
- Wind
- AMD FSR. AMD cards are untested and run without upscaling
- Linux and macOS
- Languages other than English
- More than one saved garden
- Scientific accuracy good enough for prediction

## 4. Garden and plants

One outdoor soil plot with up to 10 plants.

| Order | Plant | What you can watch | Seed to mature at Normal speed (estimate) |
|---|---|---|---|
| 1 | Common bean | Germination, first leaves, flowers, pods | About 2.5 days |
| 2 | Upland rice | Many stems, strong need for water, no flooding | About 5 days |
| 3 | Sunflower | The young plant follows the sun | About 4 days |
| 4 | Mimosa pudica | Leaves fold on touch and at night | About 4 days |
| 5 | Frangipani | A small tree that branches as it flowers | Weeks, possibly over a month |

Times are rough and will be checked against sources.

## 5. Actions

Control is manual with simple gestures. Each action is a tool picked from a small toolbar.

| Action | Gesture | You decide | The app decides |
|---|---|---|---|
| Sow | Pick a seed, click the soil | Plant and spot | Planting depth |
| Water | Hold on a spot | Where and how much (longer is more) | How the soil absorbs it |
| Pour soil | Hold on a spot | Where and how much | How it settles |
| Sweep leaves | Drag | Where | How the leaves move |
| Prune | Click a point on a plant, check the preview, confirm | The exact cut | How the plant responds |
| Touch | Click a mimosa leaf | Which leaf | How it folds |

- Too much water harms a plant.
- The camera can orbit and zoom.
- Every action has its own sound. Sound design is decided when that work starts.

## 6. Environment controls

- Sunlight level.
- Season set: Tropical (hot, rainy, cool), which is the default, or Four seasons.
- Season can follow the calendar of the simulation or be set by hand.
- Rain from the season waters the soil.

## 7. Time

| Speed | One plant day takes |
|---|---|
| Real time | 24 hours |
| Normal (default) | 1 hour |
| Fast | 10 minutes |
| Very fast | 1 minute |

- At Very fast the daylight stays steady.
- In the tray, plants keep growing.
- While in the tray or closed, growth counts at no more than Normal speed, so a night on Very fast does not age every plant to the end.
- A menu option, **Keep my speed while away** (off by default), lifts that limit. Plants can then die while you are away, and one night on Very fast is long enough. The menu warns you before you turn it on.
- After quitting and opening again, you choose:
  - **Resume:** continue from the saved state.
  - **Timelapse:** grow through the missed time, shown as a replay of about 30 seconds that you can skip.

## 8. Care and death

- By default a plant can die from poor care only while the window is open. While in the tray or closed it can wilt but not die, and you get time to save it when you return.
- A menu option, off by default, lets plants die while you are away. **Keep my speed while away** also allows it.
- Bean, rice and sunflower finish their life naturally and stay as dry plants until cleared. This is separate from the death option.

## 9. Inspect

Selecting a plant shows, in plain words: growth stage, water, light, energy, and the main reason for its current condition.

## 10. Tray and notifications

- The close button saves and quits. The **Fold to tray** button hides the window and keeps growing.
- The app saves when Windows shuts down, restarts or signs out, also when the shutdown is forced.
- A power cut gives no warning, so the app also saves after every action and every few minutes.

All of these are opt-in from the menu and off by default:

- Water alert
- Flower alert
- Harvest alert
- Start with Windows
- Close button folds to the tray instead of quitting

## 11. Updates

The app tells you when a newer release exists, shows what changed, downloads it and installs it, now or at the next start. GitHub Releases are the only source. The design and style follow [Project Illusion's updater](https://github.com/ATP-MiNTo/Project-Illusion/blob/main/docs/features/updates.md).

### Footer pill

Sits in the footer of the menu, before the version (`v0.1.0`).

| State | Icon | Label |
|---|---|---|
| Idle | Refresh | Check for updates |
| Checking | Spinning refresh | Checking… |
| Up to date (3 s, after a manual check) | Green check | Up to date |
| Check failed (3 s, after a manual check) | Red alert | Couldn't check |
| Update ready, with a lighter border | Down arrow | Update ready |
| Downloading, filling left to right | None | Downloading N% |
| Saved for later | Clock | Updates on next start |
| Countdown or installing | None | Installing… |

Clicking an idle pill checks. Clicking during a check does nothing. In the other states it opens the dialog.

### Update dialog

Title `Update to v{latest}`, then the release notes between the installed and the latest version, newest first. Only the notes scroll. With no notes: "No release notes are available for this update."

| View | Content |
|---|---|
| Update available, or downloaded | **Later**, **Update on next start**, **Update now** (primary) |
| Downloading | **Hide**, and a progress bar: `Downloading N%` and `3.1 / 7.4 MB · 1.2 MB/s` |
| Downloading for next start | **Close**, and the bar labelled `For next start N%` |
| Countdown, 5 s | One button, `Installing and restarting in N…`. On hover or focus it turns red and reads `Cancel update (N)` |
| Saved for later | "Downloaded. It installs the next time the app starts." **Close**, **Restart and update now** |
| Installing | Disabled **Installing…** and "Installing. The app restarts when it is done." |
| After a failure | "The update did not finish. Try again." |

- Escape and a click on the backdrop close every view except the countdown and installing.
- Focus starts on the primary button. When the dialog opens by itself, it starts on **Later**, so a stray Enter installs nothing.
- The dialog opens by itself once per version per run. From the tray, it opens when the window next shows.
- Opening by itself is soft: a slow fade, a light backdrop, no sound, and it waits until you finish the current action.

### What's new dialog

Shown once after an update: a green check, `Updated to v{current}`, the merged notes and **Close**.

### Checking and installing

- **Check for updates daily**, on by default, runs at 03:00 local time. A missed check runs at start or after sleep. A failed automatic check retries after 30 minutes.
- The pill checks by hand even with the setting off. The tray menu has **Check for updates**.
- **Update now** always downloads the newest release.
- A cancelled countdown keeps the download until the app quits.
- **Update on next start** installs before the window opens, if that version is still the latest. Offline, the download is kept and the app starts normally.

### Your garden during an update

- The garden is saved before installing.
- A copy of the save is kept before a newer version changes its format.
- A restart that misses no plant hour does not ask Resume or Timelapse.

### Builds from source

Local builds, including DLSS builds, never update themselves, because a release build would remove DLSS. The daily switch is hidden and a click on the pill shows "To update, pull the latest code and build again."

### Trust and privacy

- Only signed releases newer than the installed one are installed.
- The only outside requests are the update check and the download. No user data is sent.

### Style

Dark only.

| Item | Value |
|---|---|
| Panel, dialog background | `rgba(20,20,20,0.9)`, `#141414` |
| Text, muted, line | `#f2f2f2`, `#b8b8b8`, white at 12% |
| Accent, success, alert | `#a8a8a8`, `#4ade80`, `#ff6b6b` |
| Font | Segoe UI, loaded from Windows and not bundled. Body 14, pill 12 |
| Pill | Fully round, 1 px line, transparent, hover white at 10%. Ready border `#d6d6d6` |
| Dialog | Up to 480 x 640, radius 16, padding 20, backdrop black at 60%, fade in 0.18 s |
| Buttons | Radius 10, 1 px line. Primary white with `#141414` text |
| Progress bar, countdown | 300 wide, radius 10 |

With Windows animations turned off, the spin, fade and bar transitions stop.

## 12. HomeBase support

HomeBase lists the app, starts the installed build and stops it. Running from source through HomeBase is not supported: Start then asks you to install the release.

Sprout supports **launch and update**, as Project Countdown does:

- Start and stop Sprout from HomeBase.
- Updates also install while Sprout runs under HomeBase.

Plant alerts to other HomeBase apps are not included.

Under HomeBase:

- The close button always quits, whatever the setting says. **Fold to tray** still works.
- Stop, or quitting HomeBase, closes Sprout. It saves first.
- HomeBase's **Open** button shows a one-line page: Sprout runs in its own window.
- If Sprout is already open on its own, for example from Start with Windows, HomeBase says so and starts no second copy.

HomeBase restarts Sprout to install: after **Update now**, or at the next start after **Update on next start**.

## 13. Look and lighting

- Target resolution 2560x1440, look close to the reference video.
- Textures: mostly CC0 (free to republish), for plants as well as soil and leaves. We make our own only where no CC0 texture suits the app.
- Two lighting modes: **Mixed** (default) and **Path tracing**.
- The look close to the video is for High quality and Path tracing.
- DLSS on NVIDIA RTX cards is optional and arrives with Path tracing. DLSS files are never published on GitHub.

### Interface

- All of the app's own UI uses G2 corners: the curve flows into the straight edge with no visible join. This covers panels, dialogs, buttons, the toolbar, sliders, switches, the update pill and progress bars. Where the style table in section 11 gives a radius, it sets the size of the corner.
- The window frame and the tray menu are drawn by Windows and keep its shape.

### Relaxed feel

- No scores, streaks, goals or countdowns in the garden.
- Controls fade and slide gently. Nothing flashes or shakes.
- Muted colours. Red is only for a real problem.
- Action sounds are soft.
- Alerts stay off unless you turn them on.

### Graphics quality

Chosen in the menu. It changes only the picture, never how plants grow.

| Quality | Shadows and shading | Needs hardware ray tracing |
|---|---|---|
| Low | Simple shadows and shading | No |
| Medium | Ray-traced shadows, simple shading | Yes |
| High | Ray-traced shadows and shading | Yes |

- A card with hardware ray tracing starts on High.
- A card without it runs on Low. Medium, High and Path tracing are greyed out.
