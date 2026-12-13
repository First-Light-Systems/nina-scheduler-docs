# Repetitive Observations

**Document Version**: 1.1 | **Last Updated**: September 2026

Repetitive observations let you schedule a series of recurring observations of the same target — automatically creating new executions at defined intervals without manual resubmission.

## When to Use Repetitive vs Monitoring

Asterism offers two ways to observe a target repeatedly:

| Feature | Repetitive Observations | Monitoring (Cadence) |
|---------|------------------------|---------------------|
| **Created via** | Repetitive observation form | Standard observation with cadence settings |
| **Interval** | Days + hours | Days between observations |
| **When each run happens** | Any time the target is observable that night | Based on cadence eligibility |
| **Series management** | Pause/resume, execution history, statistics | Basic cadence tracking |
| **Best for** | Structured campaigns with precise timing | Simple "observe every N days" programs |

**Use repetitive observations** when you need precise interval control, series statistics, skip/priority-boost rules, or pause/resume capability. **Use monitoring** for simpler cadence-based programs where you just want the target re-observed periodically.

## Creating a Repetitive Observation

### Observation Data

Configure the observation exactly as you would a standard observation:

- Target coordinates and name
- Exposure plan (filters, exposure time, count, binning)
- Constraints (altitude, airmass, moon distance, twilight)
- Priority
- Observatory assignment

See [Creating Observations](CREATING_OBSERVATIONS.md) for details on these fields.

### Repetition Configuration

Turn on **Enable Repetitive Observation** on the Repetition step, then fill in:

| Field | Description | Constraints |
|-------|-------------|-------------|
| **Start Date & Time (UTC, Optional)** | When the series begins | Leave empty to start now. Type it, pick it from the calendar, or paste ISO 8601, a US date, a Julian Date (`JD …`) or an MJD — see [Entering Dates and Times](PRACTICAL_GUIDE.md#entering-dates-and-times-utc). A start more than about 15 minutes in the past is refused — the field warns "this is in the past; check the UTC date" |
| **End Date & Time (UTC, Optional)** | When the series ends | Leave empty for an ongoing series. Accepts the same pasted formats as the start. A series whose end has already passed is refused |
| **Repetition Interval** — **Days** / **Hours** | Time between executions | Quick presets: Every 4 hours, Twice daily, Daily, Every 3 days, Weekly, Bi-weekly, Monthly |
| **Maximum Executions (Optional)** | Maximum number of runs | Leave empty for unlimited (within the date range). The **Estimated Executions** box shows how many runs the settings allow |
| **Skip If Delayed (Optional)** | Skip a run that is delayed by more than this many hours | Under **Advanced Settings** |
| **Priority Boost Per Day** | Raise the run's priority for each day it is delayed | Under **Advanced Settings** |

There is no execution-window setting. Each run may start **at any time the target is observable that night** ("full night"); how long it runs comes from the exposure plan, or from the minimum/desired observing time for a time-based observation. Use **Skip If Delayed** and **Priority Boost Per Day** to control what happens when a run slips.

!!! note "Older series with a fixed window"
    Series created before 17 November 2026 may still carry a fixed execution window. Their detail page shows **Execution Window: *N*h wide (±*N/2*h around the ideal time) — a run must fit inside this**, and Asterism warns when that window is shorter than one run (such a run can never be scheduled). New series show **Full night — runs whenever the target is observable (no fixed window)**.

**Example configurations:**

| Campaign | Interval | Duration | Max |
|----------|----------|----------|-----|
| Supernova follow-up | 3 days | 2 months | — |
| Asteroid lightcurve | 0 days, 4 hours | 1 week | 42 |
| Variable star monitoring | 1 day | 6 months | 180 |
| Rapid transient follow-up | 0 days, 0.5 hours | 3 days | 144 |

## Rise-to-Set Mode

For targets where you want to observe the entire visibility window each night, repetitive observations support **rise-to-set mode**:

- The system calculates when the target rises and sets each night, accounting for your observatory's location
- Rise and set times shift by approximately 4 minutes per day due to Earth's orbital motion
- The execution window is dynamically recalculated for each iteration
- A minimum observing time of 90% of the calculated window is applied
- Fill-time mode is automatically enabled — the plugin takes continuous exposures throughout the window

Rise-to-set repetitive observations are ideal for comprehensive lightcurve campaigns where you need maximum coverage each night.

## Fixed-Time (Calendar-Cadence) Repetition

Fixed-time observations can repeat on a calendar cadence. Set the observation to **Fixed Time** with a start time (see [Creating Observations](CREATING_OBSERVATIONS.md#fixed-time-observations)), then enable repetition. Each cycle, the scheduler advances the window by your interval and re-sizes it automatically, so you don't restate the window every time.

A few rules apply to repeating fixed-time series:

- **Leave the end time unset.** A repeating fixed-time window is auto-sized (start tolerance + duration estimate + a little grace). Supplying an explicit end is rejected — remove it to enable repetition.
- **The interval must not overlap runs.** It must be at least the window width plus the start tolerance (and never less than 6 minutes), so consecutive occurrences never collide.
- **The pinned time is cadence-managed.** Once the series is live, the start and end are managed by the cadence; attempts to edit them are ignored, with a note to disable repetition first if you need to move the time.

This is well suited to campaigns that must begin at a set clock time on a regular schedule — for example a nightly observation pinned to a fixed UTC start.

## Execution Windows

Each run of a repetitive observation has an ideal time and the night it belongs to:

| Field | Description |
|-------|-------------|
| **Ideal Time** | The target time for the run (shown as **Next Execution** on the detail page) |
| **Window Start / Window End** | The span the run may start in — normally the whole observable part of that night (shown on the detail page as the next run's window) |
| **Iteration Number** | Which execution in the series this is |

The scheduler will attempt to run the observation in that span. If it passes without a run (weather, no available observatory), the run is recorded as **skipped** and the next one is calculated.

## Series Statistics

The system automatically tracks series progress:

| Metric | Description |
|--------|-------------|
| **Total Planned** | Number of executions planned for the series |
| **Total Completed** | Executions that finished successfully |
| **Total Failed** | Executions that encountered errors |
| **Total Skipped** | Windows that passed without execution |
| **Success Rate** | Completed / (Completed + Failed + Skipped) |

## Pause and Resume

You can temporarily halt a repetitive series:

1. Open the observation detail page
2. Click **Pause Series**
3. The observation enters a paused state — no new executions are scheduled

To resume:

1. Open the paused observation
2. Click **Resume Series**
3. The next execution window is recalculated from the current date

!!! note
    Pausing does not cancel any execution currently in progress. It only prevents future executions from being scheduled.

## Viewing Upcoming Executions

The observation detail page shows the next scheduled execution:

- **Next execution** — when the next iteration is scheduled

## Execution History

The execution history tab shows every iteration in the series:

| Column | Description |
|--------|-------------|
| **Iteration** | Execution number in the series |
| **Scheduled For** | When the execution was planned |
| **Status** | Completed, failed, or skipped |
| **Observatory** | Which observatory executed (if applicable) |
| **Reason** | Why an execution was skipped (if applicable) |

This history provides a complete record for data analysis — you can see exactly which nights produced data and which were missed due to weather or other factors.

## How Series Advance

Repetitive series are advanced on demand as part of the scheduler's normal dispatch cycle rather than by a separate timed background loop. When the scheduler evaluates observations for dispatch, it:

1. Checks for execution windows that have expired
2. Records skipped executions when a window passed without execution
3. Calculates the next execution window using astronomy-aware scheduling (target visibility, rise/set times)
4. Marks the series as complete when max executions are reached or the end date passes

This is fully automatic — you don't need to take any action to advance the series.

---

## Related Documentation

- **[Creating Observations](CREATING_OBSERVATIONS.md)** — Standard observation creation workflow
- **[Scheduler Features](SCHEDULER_FEATURES.md)** — How the scheduler assigns and prioritizes observations
- **[Observation Lifecycle](OBSERVATION_LIFECYCLE.md)** — Understanding observation statuses and transitions
