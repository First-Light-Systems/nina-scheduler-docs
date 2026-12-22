# Autofocus Guide

**Document Version**: 2.0 | **Last Updated**: December 2026

> **New in December 2026 (plugin 5.9, server 4.48)**: **System autofocus.** The telescope keeps itself in focus on its own schedule, between observations and during long ones, with safety checks before every move. Observations no longer need their own autofocus settings.

This guide explains the three ways Asterism can handle autofocus, how system autofocus works through a night, how to set it up, what the Autofocus card shows, and the safety features that protect the telescope. The older per-observation settings are described at the end.

## The Three Autofocus Modes

Each observatory chooses one mode. Observatory owners and admins set it on the observatory's page, in the **Autofocus** card (**Settings**).

| Mode | What happens | Best for |
|------|--------------|----------|
| **System** | The telescope focuses by itself: at the start of the night, on a schedule between observations, and every two hours inside long observations. | Most observatories with a motorized focuser, a filter wheel with measured filter offsets, and NINA 3.2. |
| **Per observation** | Each observation brings its own autofocus: an initial autofocus and NINA triggers (time, temperature, HFR, filter change, exposure count). This was the only mode until December 2026. | Observatories that have not yet measured filter offsets. |
| **Managed by my sequence** | Asterism does no autofocus. Only what your own NINA sequence does. | Observatories with a special autofocus routine in NINA. |

!!! warning "In System mode, remove autofocus from your NINA sequence"
    System autofocus replaces the autofocus triggers and steps in your own NINA sequence. If you leave them in, both run.

---

## System Autofocus

### A night with system autofocus

Here is what a typical night looks like. This is the first real night at the Dimension Point 20" (December 19, 2026):

| Time (UTC) | What happened |
|------------|---------------|
| 00:57 | NINA's sequence handed control to Asterism at dusk. **First autofocus of the night**, at a field 75° up in the west, before any observation. Focus moved from 8419 to 8348 steps. |
| 01:03 | The first observation started, a 10-hour time-based observation. |
| 03:03, 05:09, 07:14, 09:20 | **Autofocus during the observation**, every two hours, at the target, between two frames. Each took about 4½ minutes. The focus position followed the falling temperature. |
| 11:15 | The observation ended. The **scheduled autofocus** that had waited ran at once, at a focus field, before the next observation. |

All six runs succeeded. No observation was cut short.

### When it focuses

**At the start of the night.** The first time Asterism gets control after dusk, it focuses before asking for the first observation. A new night starts at local noon, worked out from the observatory's longitude (local solar noon: about 19:00 UTC for a site at 105° W), so every night begins with a fresh autofocus. The PC's time zone does not matter, so a PC that runs on UTC is fine.

**On a schedule between observations.** After the first autofocus, the next ones come after the intervals in the **interval series**. The default series is 60, 120, 240 minutes: with it, autofocuses come about 1 hour, 3 hours and 7 hours after the first. The last number repeats. The schedule is only a "due from" time: the autofocus waits for a moment between two observations.

**During long observations.** Inside an observation that allows it, the telescope focuses **every two hours** after the last good focus, at the target, between two frames. If NINA's temperature or HFR trigger is switched on in the observatory's settings, these can start one sooner. The two-hour interval is fixed for now.

**When something has moved the focuser.** After NINA restarts or the focuser reconnects, the plugin compares the focuser's position with the last good focus. If it has moved, an autofocus becomes due at once (see [Safety features](#safety-features)).

**When you ask.** The **Autofocus now** button on the Autofocus card asks for one at the next free moment (see [The Autofocus card](#the-autofocus-card)).

### Which observations it interrupts

By default the telescope may focus inside observations whose timing is flexible, and never inside the ones whose timing matters:

| Observation | Autofocus inside it |
|-------------|---------------------|
| Fixed start time | No |
| Exoplanet transit | No |
| Monitoring observation | No |
| Time window ("between these hours"), rise-to-set, repeating series, and other time-based observations | Yes, every two hours |

Each observation can change this. When you create or edit an observation for a telescope in System mode, its **Autofocus** step offers:

- **Autofocus during this observation:** *Default* (as in the table; the form says which applies), *Allow*, or *Don't allow*. Choose *Don't allow* for an observation that must not be interrupted, such as a long photometric series.
- **Initial autofocus at the target:** one autofocus at the target before the first frame, in NINA's autofocus filter. Usually not needed, since the telescope is in focus already; its time counts toward the observation.

The per-observation triggers (every N minutes, temperature, HFR and so on) are not shown for a telescope in System mode: they do not apply there. See [Creating Observations](CREATING_OBSERVATIONS.md#step-5-autofocus-settings).

!!! note "Autofocus time and observing time"
    An autofocus between observations belongs to nobody: it is not charged to anyone's observing time, and the next observation still gets its full time. An autofocus inside an observation is part of that observation's time.

### Protecting time-critical observations

Before an autofocus between observations, the plugin asks the server whether a fixed-time observation, a transit or another time-critical observation must start before the autofocus could finish. If one must, the autofocus waits until after it.

- An autofocus that has waited too long goes ahead anyway: once it is overdue by twice the current interval or two hours, whichever is less. The fixed-time observation then starts a few minutes late.
- **Transits and very short fixed windows (under 30 minutes) are never delayed by an autofocus.** An autofocus already running is stopped when such an observation must start.

### Where it focuses

An autofocus between observations does not focus on an observation's target. It goes to a **focus field**: a spot due east or due west at the **focus altitude** (75° by default), where the sky is clear of the horizon and the mount moves little.

- A German equatorial mount stays on the side of the sky it is already pointing at, so it does not flip. At the start of the night it uses the west.
- **The Moon:** when the Moon is up, more than 25% lit and closer than 45° to the field, the plugin uses the other side, or the side farther from the Moon.
- **Enough stars:** the plugin first takes one short test exposure. With fewer than 5 stars it moves a little along the same altitude, on the same side of the meridian, and tries again (up to 3 times). It then focuses at the field with the most stars.
- There is no plate solve or centering at the focus field: any field with enough stars will do. The next observation's own slew and centering follow.

An autofocus inside an observation is made where the telescope is pointing, at the target.

### Filters

System autofocus needs NINA's **filter offsets**, so that one focus serves every filter:

- NINA focuses in its **autofocus filter** (ticked in NINA under Options → Equipment → Filter wheel) and corrects the other filters with the offsets.
- The plugin never changes NINA's settings. Where NINA has an autofocus filter ticked, the Autofocus settings show it read-only.
- After an autofocus inside an observation, the plugin puts back the observation's filter, and the focuser moves by that filter's offset.

---

## Setting Up System Autofocus

### Before you start

The Autofocus settings show a checklist. System mode can be chosen only when all of these are met:

| Requirement | How to meet it |
|-------------|----------------|
| Plugin 5.9 or later | Update the Asterism plugin in NINA and restart NINA. |
| Filter offsets in use | Measure the offsets in NINA, then turn on **Use filter wheel offsets** (Options → Autofocus). Restart NINA. |
| An autofocus filter | Tick one filter as the autofocus filter in NINA (Options → Equipment → Filter wheel). Restart NINA. Without one, a filter named L, Lum, Luminance or Clear is used. |
| The observatory's local noon | Comes from the site's longitude in NINA (Options → General → Astrometry), or else the observatory's time zone. The night starts at local noon. |
| Not in test mode | **Respect Dark Time** must be on (in test mode the telescope also focuses by day). |

Also check your **NINA sequence**:

- Remove autofocus triggers and autofocus steps from it.
- It should hand control to the Asterism container only when it is dark and safe: typically a loop on the Sun's altitude, with your safety triggers. System autofocus only ever runs while the Asterism container has control.

### Choosing System mode

1. Open the observatory's page and find the **Autofocus** card.
2. Click **Settings**.
3. Choose **System**. The telescope receives the settings within seconds; NINA does not need a restart.

Only the observatory's owner, its admins and server admins can change the settings.

### The settings

| Setting | Default | Range | What it does |
|---------|---------|-------|--------------|
| **Minutes between autofocuses** | 60, 120, 240 | up to 10 numbers, each 15–1440 | The interval series. The last number repeats. |
| **Altitude of the focus field** | 75° | 45–85° | How high the focus field is. Alt-az mounts are kept at 75° or lower. |
| **Keep away from the Moon by** | 45° | 10–90° | The Moon rule's distance. |
| **… when it is lit more than** | 25% | 0–100% | The Moon rule applies only above this illumination. |
| **Focuser counts as moved beyond** | worked out | steps | How far the focuser may be from where the last autofocus left it before it counts as moved. Empty: twice NINA's autofocus step size, at least 50 steps. |
| **Refuse a result further away than** | worked out | steps | The sanity check (see below). Empty: ten times NINA's autofocus step size, at least 500 steps. |
| **Autofocus filter** | NINA's | — | Read-only where NINA has an autofocus filter ticked. |
| **Scheduled autofocus** (per instrument) | on for the main instrument | on / off | For telescopes with more than one instrument. |

The temperature and HFR triggers from the per-observation settings still act inside observations in System mode, if they are on. The other triggers are not used.

---

## The Autofocus Card

The observatory's page has an **Autofocus** card. It shows:

**What comes next**, for example:

- "Next due from 02:03 UTC, between observations."
- "Next autofocus during this observation: from 05:08 UTC." (during an observation that allows it)
- "Next: the first autofocus of the night, once it is dark (from 00:57 UTC)." (in daytime)
- "Due. Waiting for …" with the reason, for example the end of the current observation, a fixed-time observation that goes first, or the shutter to open.
- "Focusing now."

**The last autofocus**, what kind it was and what it found, for example:

> Last autofocus: 01:03 UTC, first of the night. Good focus, filter C.
> Focus position 8356 (from 8348, +8), star size HFR 4.16 px, FWHM about 3.8″, curve R² 0.996, 6.4 °C, took 4 min 38 s, field west, 75° up.

- **HFR** is the half-flux radius NINA measures, in pixels of the autofocus frames.
- **FWHM** is estimated as 2 × HFR × the image scale of the autofocus frames (from NINA's focal length, pixel size and autofocus binning). This is exact for a round, Gaussian star; real stars come close. It is shown for autofocuses made with plugin 5.9.0.8 or later.
- **Curve R²** says how well NINA's focus curve fits: 1.0 is perfect; above 0.95 is a good curve.
- The change in position is shown only when the focuser was left at the best focus. After an autofocus inside an observation the focuser is moved to the observation's filter, so the difference would include the filter offset.

**The history** (below the card): every autofocus with its time, why it ran, filter, result, focus position and change, star size, temperature and how long it took. Runs that stood scheduled autofocus down for the night are marked.

### Autofocus now and Cancel

People who may operate the telescope (observatory owners, admins and operators) see **Autofocus now** and, while one waits or runs, **Cancel**.

- **Autofocus now** asks for an autofocus at the next free moment between observations. It follows every safety rule below and never interrupts an observation.
- A request that cannot be carried out within **30 minutes** lapses. The telescope will not move because of it later.
- **Cancel** withdraws a waiting request, or stops a running autofocus. NINA puts the focuser back, and the plugin puts the filter back.

### Who sees what

Anyone who can view the observatory sees the card. Owners and admins see everything, including which observation an autofocus was made in and what is holding one up. Others see the autofocuses made between observations and a general reason ("waiting"), without other people's observations.

---

## When Autofocus Fails

| What happens | What the telescope does |
|--------------|------------------------|
| A failure (no usable curve, a result refused by the sanity check, too long, an equipment error) | Tries again at the next free moment, but not sooner than 15 minutes later. |
| Too few stars (usually cloud) | Tries again after 15, then 30, then 60 minutes. Does **not** count as a failure toward a stand-down, unless the focuser is known to have moved. |
| **Three failures in a row** | **Stands down for the night**: no more scheduled autofocus that night. Observing continues on the last good focus. The observatory's owner and admins get one email. |
| An autofocus inside an observation fails | Waits 15, 30, then 60 minutes before trying again inside the observation. The observation goes on. |

A successful **Autofocus now** lifts a stand-down. A new night always starts fresh.

!!! tip "The stand-down email"
    Owners and admins can turn it off under **Profile → Notifications → Observatory events**.

---

## Safety Features

System autofocus moves the telescope on its own, so it is built to be careful. In order of priority: no damage to the telescope, then the weather, then observing time.

### It only runs when the telescope is yours to move

An autofocus between observations starts only when **all** of these hold:

- NINA's sequence has given the Asterism container control. Your sequence decides when it is dark and safe.
- The Sun is at least 10° below the horizon, as a second check in case a sequence runs into daylight (not in test mode).
- **Operations** are switched on and nobody has the telescope in **real-time control**.
- No darks or flats are being taken.
- The camera, focuser and mount are connected, and the mount is not parked.

### It looks before every move

Before every slew it starts, for an autofocus as for an observation, the plugin takes a five-second look:

- **The dome:** if NINA has a dome selected, it must be connected and its shutter open. A dome that is selected but not connected counts as closed.
- **The mount:** connected, not parked, not slewing, and its position steady. Some drivers do not report a park in progress, so the plugin also checks that the mount is not moving.
- **The safety monitor:** if NINA has one selected, it must be connected and report safe.

If anything is wrong, the telescope is not moved. While the shutter is closed, the mount is parked or it is unsafe, the plugin asks only for calibration work that moves nothing (darks and bias) and refuses anything else. The panel in NINA shows why.

**The plugin never stops the mount by itself.** Stopping a slew would also stop a park. Parking and closing remain your sequence's job and the dome's interlock.

### It keeps checking during a run

- During an autofocus, the conditions are checked **every two seconds** and before every slew. If it turns unsafe, the shutter closes or the mount is parked, the autofocus stops at once.
- After a weather stop, the plugin does not change the filter, so the focuser is not moved in the middle of a closing.
- If weather stopped an autofocus inside an observation, the target is centered again before the next frame.
- After every slew the plugin checks that the mount really arrived (within 2°). Some drivers report a slew as done although a horizon limit refused it.
- **Time limit:** no autofocus may take longer than 20 minutes, or three times its usual length. A focuser that hangs cannot hold the telescope all night.

### It does not believe a strange result

- **Sanity check:** if an autofocus finds a focus much farther from the last good one than expected (500 steps or ten times NINA's step size, by default), the result is refused and the focuser is put back where it was. It counts as a failure. If the next autofocus finds the same place again, the result is accepted: something really has changed, for example a camera was refitted.
- The comparison allows for filter offsets, so a good focus in another filter is not refused.

### It notices when the focuser was moved

- After NINA restarts or the focuser reconnects, the plugin compares the focuser's position with where the last good autofocus left it.
- If it has moved, an autofocus becomes due at once, before the next observation (or, for an observation that must not be interrupted, the focuser is first put back at the last good focus).
- While the position is in doubt, "too few stars" counts as a failure: a focuser far out of focus shows hardly any stars, which looks like cloud. Without this, the telescope could observe out of focus all night and nobody would know.
- Focusers with **temperature compensation** on are left alone: compensation moves the focuser on purpose.

### It does not change your setup

- The plugin never changes NINA's settings: not the autofocus filter, not the filter offsets.
- Filters: after an autofocus inside an observation, the observation's filter is put back and checked. If the filter cannot be put back, the observation is stopped: its frames would otherwise be taken through the wrong filter and labeled with the right one.
- Guiding is stopped for the autofocus and started again before the next frame.
- Inside an observation, no autofocus starts when a meridian flip is near or when too little time is left for the autofocus and one more frame.

### Other protections

- **Time-critical observations** (fixed times, transits) are protected as described above.
- **Older servers:** if the plugin connects to a server that does not support system autofocus, system autofocus switches off for that connection, and the plugin behaves as before.
- **Test commands:** the plugin's local test channel refuses any command that changes something unless **Allow test commands** is ticked in the plugin's options (off by default).
- **A lost connection:** a due autofocus waits up to two minutes for the server to come back, so a server restart cannot let one start just before a transit.

---

## Troubleshooting System Autofocus

| What you see | What it means |
|--------------|---------------|
| "Due. Waiting for the end of the current observation." | The next scheduled autofocus comes when the observation ends. If the observation allows autofocus inside it, the card shows that time instead. |
| "Due. Waiting for … a fixed time, which goes first" | A time-critical observation is about to start. The autofocus follows it. |
| "Scheduled autofocus has stopped for tonight after repeated failures." | Three failures in a row. Check the history for the reasons. **Autofocus now** starts it again when the cause is fixed. |
| System mode cannot be chosen | One of the requirements in the checklist is not met. The checklist says which. |
| The telescope uses other settings than the saved ones | It gets the new settings when it reconnects. |
| The NINA panel says only calibration is asked for, or no work at all | The shutter is closed, the mount parked, the safety monitor unsafe, or a selected dome or safety monitor is not connected: only darks and bias are taken then. Under real-time control or with operations switched off, nothing is asked for. |
| Autofocus runs twice | Your NINA sequence still has its own autofocus triggers or steps. Remove them. |

---

## Per-Observation Autofocus

This section describes the **Per observation** mode. In this mode the server merges observatory defaults with any per-observation overrides and sends one effective configuration with each observation. The plugin creates NINA's own autofocus triggers for it.

### Observatory Defaults

Observatory administrators set autofocus defaults that apply to all observations at that observatory. These can be overridden per-observation when needed.

#### Configuring Observatory Autofocus

1. Navigate to **Observatories** and select your observatory
2. Click **Edit** to open the observatory settings dialog
3. Find the **Autofocus Settings** section

#### Master Toggle

The **Plugin-managed autofocus** toggle controls whether the scheduler manages autofocus (Mode A) or leaves it to the operator (Mode B).

When disabled, all trigger configuration is hidden and the plugin will not inject any autofocus triggers into the observation sequence.

!!! tip "When to Use External Mode"
    Choose external mode (disable plugin-managed AF) when:

    - Your observatory has specialized autofocus requirements not covered by the standard triggers
    - You want to manage autofocus through NINA's Advanced Sequencer with custom trigger conditions
    - You're running equipment that requires a specific autofocus workflow

#### Initial Autofocus

When enabled, the plugin runs a one-shot autofocus at the very start of each observation, before the first exposure. This ensures the system is in focus after slewing to a new target.

**Default**: Enabled

!!! note
    Initial autofocus runs once per observation start, not once per loop iteration. If the autofocus fails, it will not retry — the observation continues and relies on the periodic triggers to correct focus during imaging.

#### Trigger Types

Five autofocus trigger types are available. Each can be independently enabled or disabled, and each has its own configuration parameters.

##### Time-Based Autofocus

Runs autofocus at regular time intervals during the observation.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| **Enabled** | Yes | — | Enable time-based trigger |
| **Interval** | 30 minutes | 5–180 minutes | Time between autofocus runs |

**Example**: With a 30-minute interval, autofocus runs every 30 minutes during imaging. This is the most common trigger and works well for most observatories.

!!! tip "Choosing an Interval"
    - **Short intervals (5–15 min)**: Good for fast-cooling nights or setups with thermal sensitivity
    - **Medium intervals (20–45 min)**: Good default for most observatories
    - **Long intervals (60–180 min)**: Appropriate for thermally stable observatories or short observations

##### Temperature-Based Autofocus

Triggers autofocus when the focuser temperature sensor detects a change beyond a threshold. This is reactive — it only fires when temperature actually shifts, rather than on a fixed schedule.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| **Enabled** | No | — | Enable temperature-based trigger |
| **Threshold** | 2.0°C | 0.5–10°C | Temperature change to trigger AF |

**Example**: With a 2°C threshold, autofocus runs whenever the temperature has changed by 2°C since the last autofocus. On a night that cools from 15°C to 5°C, this would trigger approximately 5 autofocus runs.

!!! note "Requires Temperature Sensor"
    This trigger requires a focuser with a temperature sensor (most motorized focusers include one). If no temperature data is available, the trigger will not fire.

##### HFR-Based Autofocus

Monitors the Half-Flux Radius (HFR) of stars in captured images and triggers autofocus when star sizes increase beyond a threshold percentage, indicating focus degradation.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| **Enabled** | No | — | Enable HFR-based trigger |
| **HFR Increase** | 5% | 1–100% | Percentage increase in HFR to trigger AF |

The **Sample Size** (number of recent frames analyzed for the trend) is an observatory-default setting only — it defaults to 10 (range 3–50) and is not exposed as a per-observation override.

**Example**: With 5% increase and a 10-frame sample size, NINA compares the current HFR trend against the baseline from the last autofocus. If star sizes have grown by 5% or more across the last 10 frames, autofocus triggers.

!!! tip "HFR Trigger Tips"
    - Lower percentages (2–5%) catch focus drift early but may trigger more often
    - A larger sample size (set in the observatory defaults) smooths out frame-to-frame noise but reacts more slowly
    - This trigger is excellent for long imaging sessions where temperature-based tracking isn't sufficient

##### Filter Change Autofocus

Triggers autofocus whenever the filter wheel changes to a different filter. This compensates for focus offset differences between filters that may not be fully corrected by filter offsets alone.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | No | Enable filter change trigger |

**Example**: If your observation uses L, R, G, B filters in sequence, autofocus would run each time the filter changes (up to 3 times per complete filter cycle in this case).

!!! warning "Consider Your Filter Count"
    For observations with many filter changes, this trigger can add significant overhead. If your filter offsets are well-calibrated, you may not need this trigger. Consider using it only for systems where filter offsets are unreliable or uncalibrated.

##### After N Exposures Autofocus

Triggers autofocus after a fixed number of exposures, regardless of time or conditions.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| **Enabled** | No | — | Enable after-exposures trigger |
| **Exposure Count** | 10 | 1–1000 | Number of exposures between AF runs |

**Example**: With an exposure count of 10 and 300-second exposures, autofocus runs every 10 frames (approximately every 50 minutes including download and settle time).

#### Recommended Configurations

Here are some starting configurations for common observatory setups:

##### Basic Setup (Most Observatories)

| Setting | Value |
|---------|-------|
| Plugin-managed AF | Enabled |
| Initial autofocus | Enabled |
| Time-based | Every 30 minutes |
| All other triggers | Disabled |

This is the default configuration and works well for most setups. Time-based autofocus provides predictable, regular focus correction.

##### Temperature-Sensitive Setup

| Setting | Value |
|---------|-------|
| Plugin-managed AF | Enabled |
| Initial autofocus | Enabled |
| Time-based | Every 60 minutes (safety net) |
| Temperature-based | 1.5°C threshold |

Use temperature-based as the primary trigger with time-based as a fallback. The temperature trigger fires reactively when conditions change, while the time-based trigger catches any drift that temperature alone might miss.

##### High-Precision Imaging

| Setting | Value |
|---------|-------|
| Plugin-managed AF | Enabled |
| Initial autofocus | Enabled |
| Time-based | Every 45 minutes |
| Temperature-based | 1.0°C threshold |
| HFR-based | 3% increase, 15-frame sample |

Multiple triggers work together. HFR monitoring catches focus degradation from any cause (temperature, mechanical, flexure), while time and temperature triggers provide additional safety nets.

##### Multi-Filter Imaging

| Setting | Value |
|---------|-------|
| Plugin-managed AF | Enabled |
| Initial autofocus | Enabled |
| Time-based | Every 45 minutes |
| Filter change | Enabled |

If your filter offsets aren't well-calibrated, adding the filter change trigger ensures sharp focus after each filter swap. Once offsets are dialed in, you can disable this trigger.

---

### Per-Observation Overrides

When creating or editing an observation, you can override the observatory's autofocus defaults for that specific observation.

#### Using Observatory Defaults

By default, the **Use observatory defaults** toggle is ON. The observation form shows a summary of the observatory's current autofocus configuration:

> Observatory default: initial AF at start, AF every 30 min

This is the recommended setting for most observations. The observatory administrator has configured appropriate defaults for the equipment, and individual observations inherit them automatically.

#### Customizing Autofocus for an Observation

To override the defaults:

1. In the observation form, find the **Autofocus Settings** step
2. Turn OFF the **Use observatory defaults** toggle
3. Configure the settings for this observation:
    - Enable/disable plugin-managed autofocus
    - Enable/disable initial autofocus
    - Configure each trigger type independently

Only the settings you change will override the observatory defaults. For example, you could keep all observatory defaults but change the time-based interval from 30 to 15 minutes for a particularly temperature-sensitive night.

#### When to Override

Common reasons to customize autofocus per-observation:

| Scenario | Override |
|----------|----------|
| Short observation (< 15 min) | Disable all periodic triggers, keep initial AF |
| Very long exposure per frame | Use after-exposures trigger instead of time-based |
| Narrowband imaging with focus shift | Enable filter change trigger, reduce time interval |
| Known stable conditions | Increase time interval or disable periodic AF entirely |
| Testing/calibration | Disable all AF |

#### Example: Short Observation Override

For a 10-minute observation of a bright target, periodic autofocus is unnecessary:

1. Turn off **Use observatory defaults**
2. Keep **Plugin-managed autofocus** enabled
3. Keep **Initial autofocus** enabled (ensures sharp focus at start)
4. Disable **Time-based** trigger (observation is too short)
5. Disable all other triggers

#### Example: Long Narrowband Session Override

For an 8-hour narrowband session cycling through Ha, SII, and OIII filters:

1. Turn off **Use observatory defaults**
2. Keep **Plugin-managed autofocus** enabled
3. Keep **Initial autofocus** enabled
4. Set **Time-based** interval to 45 minutes
5. Enable **Temperature-based** with 1.5°C threshold
6. Enable **Filter change** trigger (narrowband filters may have significant focus offsets)

---

### Autofocus in the Observation Log

The observation detail page shows autofocus events in the observation log. These events are recorded automatically during observation execution:

| Event Type | Message | Description |
|------------|---------|-------------|
| `autofocus_started` | "Starting autofocus with {filter} filter ({reason})" | Autofocus run began (shows filter name and trigger reason) |
| `autofocus_completed` | "Autofocus complete: position {n}, HFR {value} ({duration}s)" | Autofocus finished successfully (shows focuser position, HFR, and duration) |
| `autofocus_failed` | "Autofocus failed with {filter} filter: {error}" | Autofocus run failed (shows error message) |

Both initial autofocus (at observation start) and periodic autofocus (from triggers during imaging) are logged. This provides a complete record of focus activity for diagnosing image quality issues.

#### Reading the Autofocus Log

**Initial autofocus entries** show the trigger reason as "initial autofocus at observation start":

```
autofocus_started    Starting autofocus with Luminance filter (initial autofocus at observation start)
autofocus_completed  Autofocus complete: position 12450, HFR 2.31 (45.2s)
```

**Periodic trigger entries** show "periodic trigger" as the reason:

```
autofocus_started    Starting autofocus with Ha filter (periodic trigger)
autofocus_completed  Autofocus complete: position 12380, HFR 2.45 (38.7s)
```

**Failed autofocus** entries include the error:

```
autofocus_started    Starting autofocus with Luminance filter (initial autofocus at observation start)
autofocus_failed     Autofocus failed with Luminance filter: insufficient stars detected
```

---

### Resubmitting Observations

When you resubmit a completed or failed observation, the autofocus settings are preserved from the original observation. If the original observation used custom autofocus overrides, the resubmitted observation will have the same overrides.

Observations created before the autofocus configuration feature was added will use observatory defaults when resubmitted, which is the safe default behavior.

---

### Troubleshooting

#### Autofocus Runs When It Shouldn't

**Symptom**: Observatory has plugin-managed autofocus disabled, but autofocus still runs.

**Cause**: The observatory may have been created before the autofocus configuration feature was added (pre-v3.5.0). The legacy database format may not include the `enabled` field.

**Fix**: Open the observatory edit dialog, verify the autofocus settings are correct, and save. This updates the database to the current format.

#### Autofocus Never Triggers

**Symptom**: Periodic autofocus is configured but never fires during observations.

**Possible causes**:

1. **Plugin-managed AF is disabled** — Check the master toggle in observatory settings
2. **Observation overrides** — The observation may have custom AF settings that disable triggers
3. **Trigger thresholds too high** — Temperature threshold too large, or HFR percentage too high for conditions
4. **Short observation** — If the observation completes before the first trigger interval, periodic AF won't fire

#### Initial Autofocus Fails

**Symptom**: Autofocus runs at observation start but fails.

**What happens**: The observation continues without initial focus correction. The plugin marks initial AF as "performed" (even though it failed) to prevent retrying on every loop iteration. Periodic triggers will still fire during imaging and can correct focus.

**Check**: Review the autofocus log entry for the specific error message. Common causes:

- Insufficient stars in the field (cloud cover, very sparse field)
- Focuser out of range (mechanical issue)
- Camera not connected or cooled

#### No Autofocus Events in Observation Log

**Symptom**: Observation completed but no AF events appear in the log.

**Possible causes**:

1. **All AF was disabled** — Check if the observation or observatory had AF disabled
2. **Observation was very short** — No periodic triggers fired, and initial AF was disabled

---

### Technical Reference

#### Configuration Hierarchy

```
Observatory Defaults (set by admin)
         ↓
   Observation Overrides (set by user, optional)
         ↓
   Server Merges → Single Effective Config
         ↓
   Sent to Plugin via WebSocket
         ↓
   Plugin Creates NINA Triggers
```

The server always sends a complete, fully-resolved configuration to the plugin. The plugin never needs to perform its own merging or handle missing fields.

#### Trigger Parameter Reference

| Trigger | Parameter | Type | Default | Min | Max |
|---------|-----------|------|---------|-----|-----|
| Time-based | `interval_minutes` | Number | 30 | 5 | 180 |
| Temperature-based | `threshold_celsius` | Number | 2.0 | 0.5 | 10 |
| HFR-based | `increase_percentage` | Number | 5 | 1 | 100 |
| HFR-based | `sample_size` | Number | 10 | 3 | 50 |
| After exposures | `exposure_count` | Number | 10 | 1 | 1000 |

#### NINA Trigger Classes

The plugin creates these NINA native trigger classes:

| Trigger Type | NINA Class | Property |
|-------------|------------|----------|
| Time-based | `AutofocusAfterTimeTrigger` | `Amount` = interval in minutes |
| Temperature-based | `AutofocusAfterTemperatureChangeTrigger` | `Amount` = threshold in °C |
| HFR-based | `AutofocusAfterHFRIncreaseTrigger` | `Amount` = percentage, `SampleSize` = frames |
| Filter change | `AutofocusAfterFilterChange` | (no parameters) |
| After exposures | `AutofocusAfterExposures` | `AfterExposures` = count |

These are NINA's own built-in trigger classes with full safety checks and proven reliability. The plugin does not implement its own autofocus logic.

---

*See also: [Guiding Guide](GUIDING_GUIDE.md) | [Observatory Administration](OBSERVATORY_ADMINISTRATION.md) | [Creating Observations](CREATING_OBSERVATIONS.md) | [Notifications](NOTIFICATIONS.md) | [Troubleshooting](TROUBLESHOOTING.md)*
