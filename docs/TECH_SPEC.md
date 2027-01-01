# Project Sprout: Technical Specification

Status: draft for review, 2027-01-02. Behaviour is defined in [PRD.md](PRD.md).

## 1. Platform and stack

| Part | Choice |
|---|---|
| OS | Windows 10 and 11 |
| Language | Rust (stable) |
| Graphics | `wgpu` on Vulkan. Ray queries where the card has them |
| Window, UI | `winit`, `egui` |
| Tray | `tray-icon` |
| Data | `serde` |
| Sound | `rodio` |
| Upscaling | `dlss_wgpu`, optional |
| Installer, updates | `cargo-packager`, `cargo-packager-updater`. See section 8 |

Reference hardware: RTX 4060 (8 GB) at 2560x1440. The code stays vendor neutral. AMD is untested. Crate versions are pinned after milestone 0, because `wgpu`, `dlss_wgpu` and `egui-wgpu` must match.

## 2. Workspace

```
crates/sprout-sim      plants, soil, seasons, time. No GPU, OS or clock access
crates/sprout-scene    builds meshes from simulation state
crates/sprout-render   lighting, particles, upscaling
app/                   window, UI, tray, alerts, saving, sound, updates
assets/species/        one data file per plant
```

Time is passed into `sprout-sim` by the caller.

## 3. Simulation

### Steps

One step is one plant hour. The app sleeps until the next step is due.

| Speed | Real time per step |
|---|---|
| Real time | 3600 s |
| Normal | 150 s |
| Fast | 25 s |
| Very fast | 2.5 s |

### State

- Per plant: species, random seed, thermal time, stage, water, stored energy, stress, and a tree of stems, leaves, flowers and fruit.
- Soil: water content on a grid.
- Weather: generated from the season model and a seed.

### Rules

- Deterministic: the same state, inputs and seed give the same result.
- Light reaching each plant is estimated inside the simulation from canopy shade. The simulation never reads data back from the GPU, so it behaves the same in the tray.
- Stems and leaves bend under their own weight once per step. There is no continuous physics solver for plants.
- Species values live in data files. Each value records its source.
- Special behaviours (sun following, touch folding) are optional traits a species turns on.

### Catch-up

- Steps due = elapsed time / step length, run off the UI thread.
- Finished and dead plants cost nothing.
- A clock moved backwards counts as zero elapsed time. Very large jumps are capped.
- While hidden, the step length is at least the Normal value. With **Keep my speed while away** on, the selected length is used and plants can die while hidden.
- The cap on very large jumps keeps catch-up within its target. At Very fast, 30 days is over a million steps.
- Timelapse simulates from the saved state and keeps a limited number of snapshots for the replay. The replay uses Mixed lighting.

## 4. Rendering

- Redraw only on input, camera movement, a simulation step or moving particles. Cap at 30 FPS.
- When the view is still, refine for a fixed number of frames, then stop presenting.
- The UI is drawn over a cached scene image, so menu animations never render the scene again.
- **Mixed:** rasterised surfaces. Quality sets the shading. Low uses shadow maps and screen-space ambient occlusion, Medium uses ray-traced shadows with screen-space occlusion, High ray traces both.
- Ray query support is detected at start and requested only when present. Without it the app runs Low and builds no acceleration structures.
- Changing quality takes effect without a restart.
- **Path tracing:** compute path tracer with progressive accumulation, sharing the same acceleration structures.
- One bottom-level acceleration structure per plant, rebuilt only when that plant changes.
- From the first renderer, output colour, depth and motion vectors with camera jitter, so an upscaler can be added without rework.
- A growth step resets accumulation and upscaler history.
- Textures are GPU compressed.

### Soil and leaves

Particles are simulated on the GPU only while moving. Resting soil merges into a height field and resting leaves become static.

### Interface

- `egui` draws circular corners, so G2 corners need our own shapes: a superellipse curve with an exponent above 2, or matching Bezier curves.
- One shared shape and widget set in `app/` draws every control. Screens do not draw their own corners.
- Corner meshes are cached by size and radius, not rebuilt each frame.

## 5. DLSS

- Behind the Cargo feature `dlss`, off by default. Public builds and CI compile without the SDK.
- The SDK path comes from the `DLSS_SDK` environment variable.
- The SDK and DLLs are never committed or attached to GitHub releases. DLSS is available in local builds only.
- Quality mode renders about 1707x960 for a 2560x1440 output.
- Path tracing uses DLSS Ray Reconstruction when present. Without it, the image is noisy while moving and clears when still.
- Read the DLSS SDK license before distributing any build that includes it.

## 6. Resource states

| State | Wake-ups | GPU |
|---|---|---|
| Open, still | Next step only | Idle after refining |
| Open, active | Up to 30 FPS | Rendering |
| Tray, alerts on | Once per step | Released |
| Tray, alerts off | Daily update check if on, else none | Released |
| Quit | None | None |

Folding to the tray drops the surface, device and instance. Opening recreates them. Each alert fires once and rearms when its condition clears.

## 7. Saved data

- `%APPDATA%\ProjectSprout\garden.json` and `settings.json`.
- Versioned format, written to a temporary file, synced to disk and renamed.
- Saved after actions, when folding to the tray, on quit, when Windows ends the session and every few minutes while growing.
- Windows shutdown, restart and sign-out, forced or not: agree to `WM_QUERYENDSESSION` and save inside `WM_ENDSESSION` before returning, because the process can be ended right after. Windows allows about 5 s. Expect to subclass the window for these messages, as `winit` may not report them.
- In the tray the window is hidden, not destroyed, so shutdown and close messages still arrive.
- Includes the time of saving for catch-up.
- An unreadable file is renamed and kept, and the user is told.

## 8. Updates

What the user sees is in [PRD.md](PRD.md), section 11.

### Client

- `cargo-packager` builds a per-user NSIS installer, and `cargo-packager-updater` checks, downloads and installs.
- Milestone 0 confirms that the library can download and install as separate steps and that the signed data covers the version. If not, use our own code with `minisign-verify`.
- The update logic sits behind a trait so tests can fake the network and the installer.
- One check at a time, results reused for 60 s, 20 s time limit. The check before a next-start install has 15 s.
- One download or install at a time. Opening the dialog checks again.
- Builds from source make no update request.

### Safety

- HTTPS only, and only `latest.json` and the installer from this repository's releases.
- An installer runs only if its minisign signature verifies against the built-in key and its version is newer than the running one. A saved installer is verified again before it runs. A saved file that fails is deleted.
- Versions are plain `x.y.z`.
- Installers over 512 MiB are refused. Files are written to a temporary file and renamed.
- Release notes are shown as plain text, limited to 30 entries, 8 groups per entry, 40 items per group and 600 characters per item.
- Logs contain fixed messages only.
- Files: `pending.bin`, `pending.json` and `whatsnew.json` in `%APPDATA%\ProjectSprout\update\`.

Under HomeBase, section 9 also applies.

### Release

The owner pushes a tag `vX.Y.Z` that matches the version in `Cargo.toml`. GitHub Actions then:

1. Fails if the public key is missing or the signing secret is empty.
2. Builds the installer without the `dlss` feature and signs it.
3. Writes `latest.json`: version, notes from the newest 30 changelog entries, date, signature and address.
4. Creates the GitHub release.

Owner setup, once: run `cargo packager signer generate`, commit the public key, and add the private key and its password as repository secrets. Back them up. If the private key is lost, installed copies can no longer update. The installer has no Windows code signature, so Windows may warn on first run.

## 9. HomeBase

What the user gets is in [PRD.md](PRD.md), section 12. The contract is HomeBase's [app protocol](https://github.com/ATP-MiNTo/Homebase/blob/main/docs/app-protocol.md).

`homebase.json` at the repo root. Unknown fields make it invalid.

```json
{
  "protocol": 1,
  "id": "sprout",
  "name": "Project Sprout",
  "branch": "main",
  "start": {
    "unix": ["sh", "scripts/homebase.sh"],
    "windows": ["cmd", "/c", "scripts\\homebase.cmd"]
  },
  "health": "/health",
  "desktop": {
    "windows": "%LOCALAPPDATA%\\Project Sprout\\sprout.exe",
    "update": "homebase"
  }
}
```

Check the real installed path once the first installer exists. Never change `id`.

### Launch

- Both start scripts print "Install Project Sprout from its latest release, then press Start." to stderr and exit 1.
- `--port N`: listen on `127.0.0.1:N` only, answer `/health` with 200 and `/` with a static line, and check the `Host` header. No other routes and no garden data. Without `--port` there is no listener.
- One instance, with or without HomeBase, so two copies never overwrite the save. Take the lock before the window and the listener. A second copy exits with code 75.
- On `WM_CLOSE` under HomeBase (`HOMEBASE=1`), save and exit within 10 s. The main window is not a tool window or an owned window.
- With `HOMEBASE=1`, check for updates and tell the user, but never install or restart. Updating changes this only when `HOMEBASE_DESKTOP_UPDATE=1`.

### Update

Needs HomeBase 0.15.0 or later.

- With `HOMEBASE_DESKTOP_UPDATE=1`: after the download is saved and verified and `/health` has answered, save the garden and send `POST {HOMEBASE_HUB_URL}/self/update` with `{"version":"x.y.z"}`, authorised by `HOMEBASE_HUB_TOKEN`. On 202 the app is closed next. On any other answer keep the update and ask again at a later start. Never log the token. Under HomeBase, a saved update is never installed before the window opens.
- `--install-update`: no window, listener or network. Take the lock first, verify the saved installer, run it. It must not restart the app or ask for admin rights. Exit 0 when installed or handed to the installer, 76 when there is nothing valid to install, 75 when already open, any other code on failure. Log fixed lines only.
## 10. Performance targets

Proposed, to be confirmed by measurement.

| Case | Target |
|---|---|
| Tray, alerts off | At most the daily update timer, no GPU, CPU near 0% |
| Open and still | GPU near 0% after refining |
| Mixed on High, 10 mature plants, moving camera | 30 FPS on the reference card |
| Low on a card without ray tracing | 30 FPS, unverified until tried on such a card |
| Video memory | Under 6 GB |
| Catch-up after 30 days away | Under 1 s |

## 11. Testing

- Unit tests for `sprout-sim`: determinism, stages, water stress, death rules, clock changes.
- Catching up N steps gives the same state as running N single steps.
- Update states, signature checks and the next-start install, with a fake network and installer.
- Save on session end, one instance, and under HomeBase the health check, close, update request and install exit codes.
- CI on Windows: format check, Clippy with warnings as errors, tests.
- CI has no GPU. Rendering and performance are checked on the reference PC, including Low by forcing it.

## 12. Risks

| Risk | Plan |
|---|---|
| `wgpu` ray queries are experimental | Test in milestone 0. Fall back to Vulkan through `ash` |
| `dlss_wgpu` may not combine cleanly with ray queries | Test in milestone 0 |
| The target look may not fit in 8 GB | Measure early and add detail levels |
| Two lighting modes double the work | Build Mixed first |
| Low cannot be tested without a card that lacks ray tracing | Force Low on the reference PC and treat such cards as untested |
| Weak biology data | Record a source for every value |
| `cargo-packager-updater` is small and rarely released | Check in milestone 0. Fall back to `minisign-verify` with our own download and install |

## 13. Delivery order

| Milestone | Content |
|---|---|
| M0 | Technical test: Vulkan window, ray query scene, DLSS compatibility, releasing the GPU in the tray, updater library, Windows shutdown messages |
| M1 | Bean, soil plot, sow, water, speeds, tropical season, saving, shared G2 widgets. Plain renderer without ray tracing, the base of Low |
| M2 | Tray, Resume and Timelapse, alerts, death rules, inspect |
| M3 | Installer, release workflow, updater, HomeBase support. Must be in the first public release |
| M4 | Mixed lighting, graphics quality levels, textures, pour soil, sweep leaves, prune, sound |
| M5 | Rice, sunflower, mimosa, frangipani, Four seasons |
| M6 | Path tracing and DLSS |
