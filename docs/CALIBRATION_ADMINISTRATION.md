# Calibration Administration

**Document Version**: 1.5 | **Last Updated**: December 2026

> **What's New** (December 2026):
> - **Flat Readout Mode** — a per-camera setting: flats are taken in one readout mode and calibrate light frames taken in any readout mode (see [Per-Camera Settings](#per-camera-settings))
> - **Default Readout Mode does more** — observations that don't choose a readout mode now run in the camera's Default Readout Mode, and the camera is put back in it after flats, darks and observations
>
> **What's New** (November 2026):
> - **Safer frame deletes** — deleting a frame removes it from the library at once; its files are removed in the background, and only once nothing else uses them (see [Deleting Frames](#deleting-frames))
> - **Retention clarified** — automatic clean-up permanently deletes only frames that were set aside (soft-deleted), never superseded or expired masters (see [Frame Expiry and Retention](#frame-expiry-and-retention))
> - **Flat Dark Matching Mode** — choose Exact, Fixed short dark, or Per-exposure dark subtraction for flats, and see why each need exists in the new **Needed For** column (see [Flat Dark-Subtraction](#flat-dark-subtraction))
>
> **What's New** (June 2026):
> - **Demand-driven builds** — masters and dark acquisition are now gated on actual recent light-frame demand
> - **Per-camera Default Readout Mode** setting that pre-fills the observation form
> - Notes on shutterless-camera dark capture (now handled by the plugin)
>
> **New in v3.6.0** (March 2026):
> - Calibration library management for administrators
> - Master frame creation and stacking controls
> - Observatory calibration settings configuration
> - Frame lifecycle management (retention, expiry, cleanup)

This guide covers how administrators manage the calibration system — configuring settings, monitoring frame health, and handling master frame lifecycle.

## Overview

Calibration administration is available to users with observatory admin (`can_admin`) or server admin permissions.

| Capability | Observatory Admin (`can_admin`) | Server Admin |
|-----------|--------------------------------|--------------|
| View calibration library | Yes (own observatories) | Yes (all) |
| Download frames | Yes | Yes |
| Upload master frames | Yes (own observatories) | Yes (all) |
| Create masters (trigger stacking) | Yes (own observatories) | Yes (all) |
| Delete frames | Yes (own observatories) | Yes (all) |
| Configure calibration policy | Yes (own observatories) | Yes (all) |
| View and retry stacking jobs | Yes (own observatories) | Yes (all) |
| Cache management | No | Yes |
| Maintenance and cleanup | No | Yes |
| Health checks | No | Yes |
| Delete failed jobs | No | Yes |

## Admin Calibration Library

The admin Calibration Library page provides full management capabilities beyond what regular users see.

### Masters Tab

Browse all master frames for a selected observatory. Each row shows the frame metadata and provides:

- **Download** — download the master FITS file
- **Delete** — permanently remove the master from the library (see [Deleting Frames](#deleting-frames))
- **Expand** — view the individual source frames that were stacked to create this master

Use the filters at the top to narrow by frame type (dark, flat, bias), camera, or filter.

### Uploading a Master (single file or archive)

The **Upload Master** tab (and the Upload Master button on the admin Calibration Library) lets you add a pre-made master frame. You can select a single FITS file (`.fits`, `.fit`, `.fts`, `.fz`) **or an archive** (`.zip`, `.tar`, `.tar.gz`, `.tgz`, `.gz`) that bundles several — every FITS inside is ingested as a master, with metadata read automatically from the FITS headers.

While an archive is being unpacked, a **Processing Archive…** indicator shows; then a results window lists each file as **Added** or **Skipped** (with a reason) plus a summary of how many of how many succeeded — a bad file doesn't stop the rest. Each upload stamps the uploading user and is recorded in the observatory's History as a `master_frame_uploaded` (single) or `master_archive_uploaded` (archive) event. Uploading requires observatory-admin (`can_admin`) rights on that observatory, or server admin.

### Individual Frames Tab

Browse individual (non-master) frames. This tab automatically excludes frames that are already part of an active master — you only see "unclaimed" frames that haven't been stacked yet.

Useful for:

- Checking accumulation progress toward the next master
- Identifying and cleaning up frames from failed capture sessions
- Verifying frame quality before triggering manual stacking

### Maintenance Tools

The admin view includes maintenance capabilities:

- **Manual master creation** — trigger stacking for a specific configuration without waiting for the auto-stacking threshold
- **Cache management** — clear the calibrated FITS cache to force recalibration
- **Expiry checks** — run the expiry check manually to update master status
- **Retention cleanup** — run the retention clean-up now rather than waiting for the next automatic run (see [Frame Expiry and Retention](#frame-expiry-and-retention))

## Calibration Settings

Calibration settings are configured per observatory. Navigate to **Observatories**, select the observatory, and find the calibration configuration section.

### Frame Thresholds

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| **Min frames for master** | 10 | 3–100 | Individual frames needed before auto-stacking triggers |
| **Camera type** | CMOS | CMOS / CCD | Affects dark frame matching (CMOS requires exposure time match) |

!!! tip "Choosing a Frame Threshold"
    - **3–5 frames**: Fast master creation, lower quality. Suitable for testing or simulators.
    - **10–15 frames**: Good balance for most observatories.
    - **20–50 frames**: Higher quality masters at the cost of longer accumulation time.

### Quality Gates (ADU)

Quality gates reject incoming calibration frames whose **median ADU** falls outside the thresholds you set, before they are ever counted toward a master. Leave a field **blank to disable** that gate — all four are off by default.

| Setting | Applies to | Typical value | Rejects frames that are |
|---------|-----------|---------------|-------------------------|
| **Flat Min ADU** | Flats | ~15,000 | underexposed (too dim) |
| **Flat Max ADU** | Flats | ~45,000 | overexposed / near saturation |
| **Dark Max ADU** | Darks | ~500 | too bright (light leak, excess signal) |
| **Bias Max ADU** | Bias | ~300 | too bright |

Typical flat median ADU is 20,000–40,000; darks and bias should sit near the camera's read noise.

!!! warning "Rejected frames don't build masters — and the symptom is silent"
    A frame rejected by a quality gate is recorded but never contributes to a master. If a gate is set **inside** the spread of your real frames' median ADU, frames can appear to upload and "register" while the master never builds. If flats or darks are accumulating but a master never appears, check these thresholds first and widen or clear them. Keep the gates wide (or off) until you know the actual ADU range your calibration frames produce.

### Stacking Method

| Setting | Default | Description |
|---------|---------|-------------|
| **Stacking method** | Sigma clip | Algorithm for combining frames: mean, median, or sigma_clip |
| **Sigma clip value** | 3.0 | Rejection threshold in standard deviations (only for sigma_clip) |
| **Sigma clip iterations** | 5 | Number of rejection passes (only for sigma_clip) |

Sigma-clipped mean is recommended for most situations. It rejects outlier pixels (cosmic rays, satellites) while preserving signal.

### Temperature Matching

| Setting | Default | Description |
|---------|---------|-------------|
| **Temperature tolerance** | 2.0°C | Maximum temperature difference for frame grouping and dark matching |

When creating a master, only frames within the temperature tolerance of each other are grouped. This ensures thermal noise characteristics are consistent across the stack.

Dark frame matching for calibration also uses this tolerance — a master dark at 10°C will match light frames between 8°C and 12°C (with default ±2°C tolerance).

!!! warning "Temperature and CMOS Cameras"
    Most CMOS cameras used in astronomy have active cooling that holds a precise setpoint. The temperature tolerance setting mainly matters for CCD cameras or situations where cooling is imperfect.

### Frame Expiry and Retention

| Setting | Default | Description |
|---------|---------|-------------|
| **Dark max age (days)** | 30 | Days before a master dark triggers an expiry warning |
| **Flat max age (days)** | 7 | Days before a master flat triggers an expiry warning |
| **Bias max age (days)** | 90 | Days before a master bias triggers an expiry warning |
| **Master retention (days)** | 180 | Days to keep soft-deleted frames (masters or individual frames) before they are permanently deleted |
| **Individual retention (days)** | 30 | Currently has no effect: individual frames are never deleted automatically |

!!! note "Expiry vs Deletion"
    Expiry warnings don't delete masters — they flag them for replacement. An expired flat master is still used for calibration until a newer one replaces it. The warning tells the system (and the user) that fresh flats should be captured.

**What retention deletes.** Every 6 hours the server permanently deletes frames that were **soft-deleted** (set aside, for example a master whose content failed validation) longer ago than **Master retention (days)**. Their files are then removed in the background, the same way as for any [deleted frame](#deleting-frames).

Retention never touches anything else:

- **Superseded and expired masters are kept.** They stay in the library and are still used for images captured while they were current, or as a fallback when no active master matches. You can also download and compare them.
- **Active masters and individual frames are kept**, however old.
- **No source frames are returned to the stacking pool** when retention deletes a master. The individual frames it was built from stay set aside; nothing is lost. If you need them for a new master, ask your server administrator to release them.

### Flat Dark-Subtraction

Before flats are stacked, each one is dark-subtracted. The **Flat Dark Matching Mode** setting (in the **Flat Dark-Subtraction** card) chooses which master dark is used. It applies to **CMOS cameras only** — CCD flats are bias-subtracted and always use the default behavior.

| Mode | How flats are dark-subtracted | Use it when |
|------|-------------------------------|-------------|
| **Exact** (default) | The dark must match each flat's exposure | Panel flats at a steady exposure |
| **Fixed short dark** | One short dark (set by **Fixed Dark Exposure (seconds)**, matched as a whole second, minimum 1 s) is used for all flats, matched on temperature, binning, gain and readout mode. Gap-filling captures darks at this exposure. | Sky/twilight flats, where dark current at flat exposures is negligible |
| **Per-exposure** | Each flat is subtracted by the master dark **nearest its own exposure**, within ± **Dark Exposure Tolerance (seconds)** | Sky/twilight flats whose exposures vary through twilight |

In **Per-exposure** mode, a flat with no master dark inside the tolerance is left out of the stack and appears on the Needs tab as a dark need at that exposure — so the missing dark gets captured rather than the flats silently never building a master.

On the Needs tab, the **Uncovered Calibration Needs** table has a **Needed For** column that says why each configuration is listed:

| Needed For | Meaning |
|------------|---------|
| **Light frames** | Recent light frames used this configuration |
| **Flat dark-subtraction** | A dark needed to dark-subtract flats (not because a light used that exposure) |
| **Sky-flat dark** | The fixed short dark for sky flats |
| **Expiring master** | A master that light frames still depend on is expiring |

### Rotation Matching (Flats)

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| **Require rotation-matched flats** | Ignore | Ignore / Preferred / Required | Whether flat masters must match the rotation angle of light frames |
| **Rotation tolerance** | 1.0° | — | Acceptable rotation angle difference |

For observatories with rotators, flat fields can vary with rotation angle. Set this to **Required** if your optical train shows noticeable vignetting changes with rotation.

### Per-Camera Settings

Some calibration settings are configured per camera rather than per observatory. In the calibration settings, each detected camera has its own card:

| Setting | Description |
|---------|-------------|
| **Default Readout Mode** | The camera's normal readout mode. It pre-fills the readout mode on the observation submit form, **observations whose exposures don't specify a readout mode run in it**, and the plugin puts the camera back in it after flats, darks and each observation. Choose `— no default —` to keep the old behaviour (the camera stays in whatever mode it was last left in). |
| **Flat Readout Mode** | The readout mode flats are taken in. When set, the server only asks for flats in this mode, and a flat taken in it can calibrate light frames taken in **any** readout mode. Choose `— same as each frame (default) —` to keep flats strictly matched to each frame's own readout mode. |

!!! tip "Why Set a Default Readout Mode"
    Without a default, an observation that doesn't choose a readout mode runs in whatever mode the camera was left in — for example the mode the last flat or dark set used — so the same target can end up in different modes on different nights, each needing its own darks and flats. Setting a per-camera default makes every observation that doesn't ask for a mode run in that mode, and the camera is returned to it after flats, darks and observations. Observations that explicitly choose a readout mode keep it. On the submit form, only newly added exposure rows pick up the default.

!!! tip "Why Set a Flat Readout Mode"
    A flat records the optics — vignetting, dust shadows, filter features — which are the same in every readout mode; only the exposure level differs. With a Flat Readout Mode set, you train and take flats in **one** mode and they calibrate frames taken in any mode, instead of needing a separate set of flats for every mode a camera was used in. If a master in the frame's own mode exists and is equally close in time, it is still preferred. **Darks and bias always match each frame's own readout mode and exposure** — they are never shared across modes.

    Usually you set the Flat Readout Mode to the same mode as the Default Readout Mode. Leave it unset for cameras whose readout modes use different sensor areas or produce different image sizes.

### Gap Filling

Gap filling lets the observatory **capture dark and bias frames automatically during idle gaps** in the observing schedule — for example while waiting for a target to rise, or between observations — so calibration frames accumulate without dedicated calibration nights. It is **off by default**; enable it with the **Enable Gap Filling** switch.

When enabled, the scheduler only fills a gap that is long enough to be useful after accounting for the overheads below, and never lets gap-fill work delay a scheduled science observation.

| Setting | Default | Description |
|---------|---------|-------------|
| **Setup Overhead (s)** | 30 | Time reserved to prepare for calibration capture (e.g. move to the dark filter) |
| **Teardown Overhead (s)** | 60 | Time reserved to restore a science-ready state before the next observation |
| **Safety Buffer (s)** | 60 | Extra margin left before the next observation is due |
| **Min Useful Gap (s)** | 120 | Gaps shorter than this are skipped entirely |
| **Per-Frame Overhead (s)** | 5 | Download/readout time counted per calibration frame |
| **Max Frames Per Session** | 50 | Upper limit on frames captured in a single gap |
| **Interrupt Priority** | Any observation interrupts | Which pending observations may cut a gap-fill session short — **Any observation**, **Medium+ priority only**, or **High priority only** |

!!! tip "How a gap is sized"
    The scheduler subtracts setup, teardown, and the safety buffer from the gap, then fits as many frames as the remaining time allows (per-frame overhead plus exposure time), capped at **Max Frames Per Session**. If what's left is below **Min Useful Gap**, the gap is skipped. **Interrupt Priority** controls whether a late-arriving observation can reclaim the mount mid-session — with *High priority only*, a low- or medium-priority observation waits for the gap-fill session to finish.

## Managing Masters

### Manual Master Creation

If you need a master before the auto-stacking threshold is reached, you can trigger manual creation:

1. Navigate to the admin Calibration Library
2. Identify the frame group you want to stack (use the Individual Frames tab or Needs tab)
3. Use the **Create Master** action with the appropriate parameters
4. Optionally set `force: true` to create a master below the minimum frame threshold

The manual creation process uses the same stacking pipeline as automatic creation — frames are downloaded, preprocessed (dark subtraction for flats), stacked, and uploaded.

### Supersession

When a new master is created for a configuration that already has one, the old master is **superseded**:

- The old master's status changes to `superseded`
- It is kept in the library; still used for images captured while it was current, or as a fallback when no active master matches. Superseded masters are not deleted automatically
- The new master becomes `active` and is used for new calibration from now on
- The calibrated FITS cache is cleared so images recalibrate with the new master

Masters at different temperatures are NOT superseded by each other — they coexist as temperature-specific calibration sets.

### Deleting Frames

You can delete a single frame, a selection of frames, or all individual frames of one type. Deleting is permanent and cannot be undone.

- **The frame leaves the library at once.** It is no longer listed and is no longer used for calibration.
- **Its files are removed in the background**, shortly afterwards, and only once nothing else uses them. A file that an observation still uses (calibration frames captured by the plugin share their file with the observation they came from) is not removed.
- **Deleting a master returns its source frames to the stacking pool**, so a replacement can be built from them, unless another master still uses them.
- **Partial results are reported.** If some frames could not be deleted, the notice says which and why; those frames and their files are kept. If the notice says the result is unknown (for example the connection dropped), refresh the page to see what happened.

!!! danger "Deleting Masters"
    Deleting an active master means light images matching that configuration will no longer be calibrated. Only delete masters when you have a replacement or when the frames are genuinely invalid.

## Auto-Stacking Behavior

The server automatically creates masters through two mechanisms:

### Demand-Driven Builds

Both auto-stacking and gap-fill dark acquisition are **gated on actual light-frame demand**. The server only builds a master (and only acquires the darks feeding it) for a camera/binning/gain/offset/temperature/exposure combination when a recent light frame exists that needs fresh calibration for that combination — that is, a light whose capture time falls outside the validity window of every existing (non-expired, non-superseded) master for the combo.

The practical effect:

- Combinations that no recent light frames use are **not** pursued — they show a `no_demand_for_combo` reason in the Needs assessment and are excluded from the plugin's calibration work queue.
- Expiry warnings only surface for combinations that current light frames still depend on; warnings for retired combinations disappear on their own.
- **Manual / admin-initiated** master creation bypasses the demand gate — you can always force a build (see [Managing Masters](#managing-masters)).

This keeps slow-uplink and gap-time budgets focused on calibration the observatory actually needs as its imaging mix changes.

### Registration Trigger

Each time an individual frame is registered (uploaded from the plugin), the server checks if the total count for that configuration has reached the threshold. If so, stacking is queued immediately.

### Periodic Sweep

Every 5 minutes, the server scans all frame groups across all observatories. Any group that has reached the threshold but doesn't have an active master gets stacked. This catches frames that were missed by the registration trigger (for example, after a server restart or if the trigger failed).

The sweep also detects when enough **new** frames have accumulated since the last master was created, triggering an updated master with the full frame set.

### Prerequisites for Flat Masters

Flat frame stacking requires a matching master dark for dark subtraction. If individual flats have accumulated but no matching dark master exists, stacking is deferred until one becomes available. The log message "Flat auto-stacking deferred: no matching master dark available" indicates this situation, and the Needs tab shows a chip such as **Blocked — needs … master dark**.

What counts as "matching" depends on the [Flat Dark Matching Mode](#flat-dark-subtraction): the flat's exact exposure (**Exact**), the single short dark (**Fixed short dark**), or the nearest dark within the tolerance, per flat (**Per-exposure**).

**Resolution**: Ensure dark frames are captured at the same gain, offset, binning, readout mode, and temperature as your flats. The needed darks appear on the Needs tab with **Needed For: Flat dark-subtraction** (or **Sky-flat dark**), and gap-filling or the [Asterism Darks](CALIBRATION_GUIDE.md#capturing-darks-in-a-sequence) instruction captures them. For sky flats spread across many exposures, **Per-exposure** or **Fixed short dark** mode avoids needing a dark for every individual flat exposure.

## Monitoring Calibration Health

### Needs Assessment

The calibration needs endpoint provides a comprehensive view of what's missing or expiring:

- **Uncovered configurations** — camera/filter/gain combinations used in recent light frames with no matching master
- **Accumulation progress** — frame groups progressing toward the stacking threshold
- **Expiry warnings** — masters approaching their maximum age

Observatory operators should review this periodically to ensure calibration coverage stays current.

### Common Issues

| Symptom | Cause | Resolution |
|---------|-------|------------|
| Individual frames showing but no master created | Frame count below threshold | Wait for more frames or trigger manual creation |
| Flat stacking deferred | No matching master dark | Capture darks at matching gain/offset/temperature, or review the [Flat Dark Matching Mode](#flat-dark-subtraction) |
| Needs tab shows **Blocked — temperature inconsistent (N/M usable)** | The M captured frames span too wide a temperature range; only N are close enough to each other (within the temperature tolerance) to stack, and that's below the master threshold | Recapture once the cooler has settled at a stable temperature, or widen the **Temperature tolerance** if your camera's regulation is genuinely loose |
| Master shows 0 source frames in accordion | Source frames were deleted | Individual frames persist independently; deleting them doesn't affect the master |
| Light images not calibrated | No matching master for the camera/gain/filter/temperature | Check the Needs tab for uncovered configurations |
| Duplicate filter entries in capture plan | Same filter at different gain/offset values | Expected behavior — different hardware configs need separate flat sets |
| Configuration shows `no_demand_for_combo` | No recent light frames use that combination | Expected — calibration is built only for combinations current lights need (see [Demand-Driven Builds](#demand-driven-builds)) |
| Darks never captured on a shutterless camera | Plugin refusing to capture (no valid dark filter) | Set the plugin's **Dark Filter** option (see [Troubleshooting](TROUBLESHOOTING.md#darks-being-skipped-or-refused-shutterless-cameras)) |

## See Also

- [Calibration Guide](CALIBRATION_GUIDE.md) — user-facing overview of how calibration works
- [Observatory Administration](OBSERVATORY_ADMINISTRATION.md) — general observatory management
- [Observation Files](OBSERVATION_FILES.md) — view calibrated images and quality metrics
- [External Storage](EXTERNAL_STORAGE.md) — configure cloud sync for calibration files
