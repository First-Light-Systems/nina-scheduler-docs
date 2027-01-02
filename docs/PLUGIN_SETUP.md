# NINA Plugin Setup Guide

**Document Version**: 2.2 | **Last Updated**: December 2026
**Plugin Version**: v5.9.0.12

> **What's New in v1.7** (June 2026):
> - **Rebranded to Asterism** — the plugin's displayed name in NINA is now **Asterism** (formerly "Science Scheduler"). Your existing install, settings, and the `ScienceScheduler` plugin folder are unaffected — only the display name changed.
> - Plugin version bumped to **v4.0.0.0** (server to **v4.0.0**) for the rebrand release
>
> **What's New in v1.6** (June 2026):
> - Plugin version updated to v3.14.0.0
> - **Twilight Sky Flat Pointing helper** — the plugin options page now shows the recommended anti-solar Azimuth/Altitude for the upcoming dusk and dawn, for use with a NINA "Slew to Alt/Az" instruction when capturing Sky flats (see [Twilight Sky Flat Pointing](#twilight-sky-flat-pointing))
> - Clarified the .NET Runtime prerequisite — **.NET 8.0, 9.0, or 10.0** are supported and installed automatically with the ASCOM Platform
>
> **What's New in v1.5** (June 2026):
> - Plugin version updated to v3.12.1.0
> - **Dark Filter option for shutterless cameras** — the plugin now decides locally how to capture darks and bias frames based on whether your camera has a mechanical shutter (see [Dark Filter (Shutterless Cameras)](#dark-filter-shutterless-cameras))
>
> **What's New in v1.4** (February 2026):
> - Plugin version updated to v3.2.14.0
> - **Automatic update checking** — plugin checks for updates at startup and every 4 hours
> - **In-app plugin updates** — download and install new versions directly from the plugin settings
> - **Check for Updates button** in plugin settings for manual update checks
> - Admins can enforce minimum plugin versions via the server

## ⚠️ IMPORTANT: Safety and Responsibility

**YOU ARE SOLELY RESPONSIBLE FOR THE SAFETY OF YOUR EQUIPMENT.**

Asterism executes observations but does not implement observatory safety logic. You must ensure your sequences include appropriate safety checks, weather monitoring, horizon limits, and equipment protection.

**First Light Observatory Systems LLC accepts no responsibility for any damage to observatory equipment.**

Before using with real equipment:

- Implement safety checks in your sequences (horizon limits, weather, equipment protection)
- Test thoroughly with ASCOM simulators first (see [Testing with Simulators](#testing-with-ascom-simulators))
- Configure NINA's safety features (weather triggers, dawn safety, equipment limits)
- Supervise initial automated sessions to verify correct behavior

Asterism does **not**: check if it's safe to open your observatory, monitor weather, know your horizon limits, manage dome/roof operations, or implement emergency shutdowns. These are your responsibility.

---

Complete guide for installing and configuring the Asterism plugin for NINA.

## Prerequisites

Before installing the plugin, ensure you have:

| Requirement | Details |
|-------------|---------|
| **NINA Version** | 3.2.0.9001 or later - [Download NINA](https://nighttime-imaging.eu/download/) |
| **Operating System** | Windows 10 or Windows 11 |
| **.NET Runtime** | .NET 8.0, 9.0, or 10.0 — installed automatically with the ASCOM Platform; no separate download needed |
| **Network Access** | Connection to your scheduler server |

## Installation

### Step 1: Obtain the Plugin

Get the plugin files from your institution's administrator or the official distribution channel.

**Required Files:**
- `NINA.Plugin.ScienceScheduler.dll` - Main plugin assembly
- `Dapper.dll` - Database access library
- `manifest.json` - Plugin manifest

### Step 2: Install Plugin Files

1. Close NINA if it's running

2. Navigate to the NINA plugins directory. The path includes your NINA version number:
   ```
   %LOCALAPPDATA%\NINA\Plugins\<Major>.<Minor>.<Build>\
   ```
   For example, for NINA 3.0.0:
   ```
   C:\Users\<YourUsername>\AppData\Local\NINA\Plugins\3.0.0\
   ```

3. Create a folder named `ScienceScheduler` inside the version folder (if it doesn't exist)

4. Copy all plugin files into this folder:
   ```
   C:\Users\<YourUsername>\AppData\Local\NINA\Plugins\3.0.0\ScienceScheduler\
   ├── NINA.Plugin.ScienceScheduler.dll
   ├── Dapper.dll
   └── manifest.json
   ```

   **Note:** Replace `3.0.0` with your actual NINA version number.

5. Restart NINA

### Step 3: Verify Installation

1. Open NINA
2. Go to **Options** (gear icon) > **Plugins**
3. Find **Asterism** in the plugin list
4. Confirm it shows as loaded (green checkmark)

If the plugin doesn't appear, see [Troubleshooting](TROUBLESHOOTING.md#plugin-not-loading-in-nina).

---

## Plugin Updates

Once installed and configured, the plugin can update itself directly from within NINA.

### Automatic Update Checks

The plugin automatically checks for new versions:

- **At startup** — a few seconds after NINA loads
- **Every 4 hours** — periodic background checks while NINA is running
- **On server connection** — when the plugin connects via WebSocket

If an update is available, a green banner appears in the plugin settings showing the new version and release notes.

### Checking Manually

1. Go to **Options** > **Plugins** > **Asterism**
2. In the **Plugin Updates** section, click **Check for Updates**
3. The plugin contacts the server and reports whether a new version is available

### Installing an Update

1. When an update is available, the version selector shows all available versions
2. Select the version you want to install (the latest is pre-selected)
3. Click **Install Selected Version**
4. Wait for the download and installation to complete
5. Click **Restart NINA** when prompted, or restart NINA manually

!!! note "Downgrading"
    You can also select an older version from the dropdown to downgrade if needed.

!!! warning "Restart Required"
    After installing an update, NINA must be restarted for the new version to take effect. The old plugin files are cleaned up automatically on restart.

### Update Security

Updates are downloaded over an **HTTPS, certificate-pinned** channel, and every downloaded package is verified against a server-supplied **SHA-256 checksum** before installation, so a tampered or corrupted update is rejected. Because pinning requires TLS, a development server with no certificate cannot serve updates by default.

For that case only, the **Plugin Updates** section offers an opt-in **"Allow updates over plaintext (development servers only)"** checkbox (default off). It takes effect only when your **Server** setting starts with `ws://` and never downgrades a secure server — so enabling it on a production observatory cannot produce a plaintext download — and the checksum is still verified. Leave it off unless you are testing against a local development server.

### Required Updates

Your administrator may set a minimum required plugin version. If your installed plugin is below that minimum level, **plugin operation is prevented** until you update:

- A red **UPDATE REQUIRED** banner appears in the plugin configuration, alerting you that an update is required and identifying the minimum version needed
- The plugin **will not execute any observations** while below the minimum level
- Install the required update and restart NINA to resume operations

---

## Configuration

### Accessing Plugin Settings

1. In NINA, go to **Options** > **Plugins**
2. Click on **Asterism** in the list
3. The settings panel appears on the right

### Server Configuration

#### Server

Enter the server's **host name**. Nothing else is needed: the secure connection and the port are filled in for you.

| Enter | Result |
|-------|--------|
| *(blank)* | The default server, `scheduler.first-light-systems.com` |
| `scheduler.example.com` | A secure connection to that server |
| `scheduler.example.com:8443` | The same, on port 8443 |
| `wss://scheduler.example.com` | The full address is used as entered |
| `ws://192.168.1.20:8080` | An **unencrypted** connection, for development and test servers |

- Only `wss://` and `ws://` are accepted in front of the name. An address the plugin can't use is not saved: the reason is shown and the previous setting is kept.
- With `ws://`, the plugin warns that communication is not encrypted. Anyone on the network could then read the API key and your data.
- A changed server is used straight away, with no NINA restart. If an observation is running, the plugin reconnects when it ends.

#### Server buttons

| Button | Shown | What it does |
|--------|-------|--------------|
| **Test Connection** | Always | Checks each step of reaching the server. The API key is not used, nothing is changed, and a running session is not disturbed. |
| **Register Observatory** | When no API key is saved | Shows the values to register for you to confirm, then registers this observatory. See [Observatory Registration](OBSERVATORY_REGISTRATION.md). |
| **Validate Key** | When an API key is saved | Checks that the server accepts the saved key and that this PC is the one on record. If the key is refused and a new one is waiting on the server, the new key is collected and saved. |
| **API Key** | Always | Opens the **Server Connection** window, to enter a key from a server administrator, or to show or remove the saved one. |

The API key is **not shown on this page**, so it can't be changed by accident.

#### Server Connection window

All four buttons open this window. It shows the server, the connection status, which kind of key is saved with its last characters, and the result of each test step:

| Step | Checks |
|------|--------|
| **Server address** | The **Server** setting is valid |
| **Server reached** | The name is found and the server answers |
| **Secure connection** | The server's certificate is accepted (skipped for `ws://`) |
| **Server healthy** | The server reports that it is working |
| **Live connection** | The WebSocket connection opens; a proxy or firewall can block it |
| **API key** | The server accepts the key; if not, whether it is unknown, expired or replaced |
| **Hardware fingerprint** | This PC is the one on record for the observatory |

**Test Connection** skips the last two steps because it doesn't use the key. **Copy Details** copies the result to send to support; the API key is never included.

!!! note "Plugin 5.9.0.10 and earlier"
    Older versions have **Server URL** and **API Key** text boxes instead. Enter the full address, for example `wss://scheduler.first-light-systems.com`, and restart NINA after changing it.

### Observatory Information

These fields identify your observatory to the scheduling system.

| Field | Required | Description |
|-------|----------|-------------|
| **ID/Code** | Yes | Short identifier (3-20 characters) |
| **Name** | Yes | Full name of your observatory |
| **Description** | No | Optional description |
| **City** | No | City location |
| **Country** | No | Country location |
| **First name** | Yes | First name of the primary contact person (up to 50 characters) |
| **Last name** | Yes | Last name of the primary contact person (up to 50 characters) |
| **Email** | Yes | Required for registration and notifications |
| **Association(s)** | No | Educational institution or organization |

#### Contact name

The observatory can't be registered until both **First name** and **Last name** are filled in. The person's Asterism account is created with these two names.

NINA keeps one full name, **Observer**, in its own options, and the plugin keeps it in step with the two fields. If a full name was already there, the plugin fills the two fields by splitting it at the first space. Check the result: "Mary Ann Smith" becomes "Mary" and "Ann Smith".

!!! note "Plugin 5.9.0.11 and earlier"
    Older versions have a single contact name, and the server no longer accepts that for a new registration. Update the plugin first. An observatory that is already registered keeps working.

#### Observatory ID/Code Rules

The Observatory ID/Code must follow these rules:
- **Length**: 3-20 characters
- **Allowed characters**:
    - Letters (A-Z, a-z)
    - Numbers (0-9)
    - Dashes (-)
    - Underscores (_)
- **Not allowed**: Spaces, special characters

**Valid examples:** `PALOMAR-1`, `backyard_obs`, `MKO-2M`
**Invalid examples:** `My Observatory` (spaces), `obs@home` (special chars)

#### Automatic Location Detection

Your observatory's coordinates are **automatically obtained** from NINA's astrometry settings. You don't need to enter them in the plugin.

To verify/update coordinates:
1. Go to NINA **Options** > **Astrometry**
2. Check **Latitude**, **Longitude**, and **Elevation**

### Operations Control

| Setting | Description |
|---------|-------------|
| **Enable Operations** | Controls plugin requests to server for observation work. Default is ON. |
| **Respect Dark Time Constraints** | Allows scheduler to ignore daytime constraints. Will cause scheduler to schedule observations 24x7. Default is ON |
| **Enable Log Upload** | Controls automatic upload of NINA logs to the server. Default is ON |
| **Upload Frequency** | How often NINA logs are uploaded to the server when Enable Log Upload is ON. Default is 24 hours |

**Enable Operations:**
- When **ON**: Observatory accepts and executes observations
- When **OFF**: Observatory stays connected but pauses execution (useful during maintenance or weather)

**Enable Log Upload:**
- When **ON**: Observatory will automatically upload NINA logs to the server at the interval specified in Upload Frequency (default 24 hours). The size of the uploaded log will be either the entire file or the delta of the file since the last upload event.
- When **OFF**: Logs are only uploaded on demand by the Asterism server

### Dark Filter (Shutterless Cameras)

Dark and bias frames must be exposed with **no light reaching the sensor**. Cameras with a mechanical shutter close it automatically. Many CMOS cameras are **shutterless** — they have no way to block light on their own, so a dark exposed with an open light path would actually record the sky or whatever filter the last science frame left in the beam, contaminating the frame.

The plugin handles this automatically based on your camera's reported capabilities, with one setting you may need to provide:

| Field | When to set it |
|-------|----------------|
| **Dark Filter** | The name of an **opaque / blank filter slot** in your filter wheel (for example, `Dark`, `Blank`, or a parked dust-cap position). Required for shutterless cameras. Leave **empty** for cameras with a mechanical shutter. |

The Dark Filter name must match a filter defined in your active NINA profile's filter wheel exactly (case-insensitive).

#### How the plugin decides

Before every dark or bias exposure, the plugin checks the camera's mechanical-shutter status and your Dark Filter setting:

| Camera | Dark Filter set? | Behavior |
|--------|------------------|----------|
| Has mechanical shutter | (either) | Exposes normally; the shutter blocks light. If a Dark Filter is also configured, the plugin moves to it anyway (harmless). |
| Shutterless | Yes, and the filter exists in the wheel | Moves the filter wheel to the opaque filter, then exposes |
| Shutterless | No, or the configured name isn't in the wheel, or no filter wheel is connected | **Refuses to capture** rather than record a contaminated dark |

!!! warning "Fail-Safe Refusal"
    For a shutterless camera, the plugin will **refuse to capture darks/bias** if it cannot guarantee the light path is blocked — it will never silently capture a contaminated dark. When this happens, NINA raises a **red error notification** explaining the reason (for example, *"set the plugin's Dark Filter option"*), and the refusal is recorded in the NINA log. The notification is throttled so the automatic dark-capture retry loop doesn't spam pop-ups.

!!! note "Gap-fill darks only"
    The Dark Filter is applied to darks and bias the server dispatches during schedule gaps (gap-filling). The **Asterism Darks** sequence instruction does not move the filter wheel — in a dark block on a shutterless camera, add NINA's **Switch Filter** (to your opaque filter) or close a cover in the block's setup steps. See [Calibration Items](#calibration-items).

If the server keeps requesting darks that the plugin refuses, it automatically **backs off** dark requests for that observatory after several consecutive refusals, and resumes once a successful capture occurs or the calibration configuration changes. The fix is to set a valid Dark Filter (or confirm your camera reports a shutter) and restart capture.

### Twilight Sky Flat Pointing

When you capture **Sky (twilight) flats** with the **Asterism Flats** instruction, the telescope must point at a uniform patch of sky high overhead and **opposite the Sun**. The plugin does **not** slew the mount — you add the slew to your sequence yourself — but it computes the recommended pointing for you.

On the plugin's options page, the **Twilight Sky Flat Pointing** panel shows the recommended **Azimuth / Altitude** for the upcoming dusk and dawn, computed from your observatory location:

```
Twilight Sky Flat Pointing
  Dusk flats:  Az  90° · Alt 75°    (toward the east — the Sun sets in the west)
  Dawn flats:  Az 270° · Alt 75°    (toward the west — the Sun rises in the east)
  Altitude (°): [75]   [Refresh]
```

Adjust the **Altitude** (default 75°) if your horizon is obstructed, click **Refresh** to recompute, and enter the values into a NINA **Slew to Alt/Az** instruction ahead of the Asterism Flats instruction. See the [Calibration Guide → Sky Mode](CALIBRATION_GUIDE.md#sky-mode) for the full sequence shape.

### Center After Drift

Over a long imaging run a mount can slowly drift off target — from imperfect polar alignment, periodic error, or differential flexure. **Center After Drift** tells the plugin to add NINA's *Center After Drift* trigger to every target the scheduler observes, so the mount periodically **re-plate-solves and recenters** when it has drifted too far.

| Field | Default | Range | Description |
|-------|---------|-------|-------------|
| **Enable Center After Drift** | Off | — | Turns the feature on for this observatory |
| **Drift Threshold (arc-minutes)** | 10 | 1–120 | Recenter once the target has drifted more than this many arc-minutes from its intended position |
| **Check Every (exposures)** | 1 | 1–50 | How often to plate-solve and measure drift. `1` checks after every frame; larger values reduce plate-solve overhead on stable mounts |

!!! warning "Set it here, not in your sequence"
    Configure Center After Drift on this options page — it applies observatory-wide — rather than dragging a *Center After Drift* instruction into your NINA sequence yourself. A manually placed instruction sits **outside** the Asterism container and can't see the scheduler's current target, so it fails with **"no target set."** Enabling it here lets the plugin attach the trigger to each scheduled target with the correct coordinates.

!!! tip "Choosing values"
    Start with the 10 arc-minute / every-exposure defaults. If your mount is well aligned and plate solves are slowing capture, raise **Check Every** to 3–5 so drift is checked less often. Lower the **Drift Threshold** only when you need tight registration (for example, narrow-field photometry) — recentering too aggressively wastes time on mounts that already track well.

### Status Display

The plugin shows real-time status:

| Status | Meaning |
|--------|---------|
| **Connecting…** | Establishing the connection to the server |
| **Authenticating…** | Connection established; validating the API key |
| **Connected** | Connected and authenticated — ready to request and execute observations |
| **Reconnecting…** | Connection dropped; the plugin is automatically reconnecting with backoff |
| **Disconnected** | Plugin disabled or not connected to the server |
| **Error: {reason}** | The connection failed; the message describes the reason |

### Operational State

Separate from the *connection* status above, the plugin reports an **operational state** that describes what the observatory is actually doing. This state is shown as a coloured **chip on the web dashboard** and in the expanded **Asterism Status** view in the NINA sequencer (see [Expanded Status View](#expanded-status-view)).

| State | Dashboard chip | Meaning |
|-------|----------------|---------|
| **Ready** | Green | Connected and idle — waiting for observations. No work is currently queued for this observatory. |
| **Observing** | Green | Actively executing an assigned observation (slewing, focusing, or capturing). |
| **Weather Hold** | Amber | Operations paused due to a weather/safety condition. |
| **Shutdown** | Grey | The observatory has shut down operations. |
| **Error** | Red | A fault is preventing normal operation; the message describes the reason. |
| **Unknown** | Grey | No operational state has been reported yet (for example, immediately after connecting, before the first dispatch). |

When the plugin connects but finds no work to run, it reports **Ready** ("Waiting for observations") rather than leaving the dashboard at **Unknown**. The **Weather Hold**, **Shutdown**, and **Error** states always take precedence — an idle observatory in one of those states is not reported as Ready.

### Expanded Status View

Within the Asterism container in the NINA sequencer, an expandable **Asterism Status** panel shows live detail about the current session:

| Field | Shows |
|-------|-------|
| **Connection Status** | The current [connection status](#status-display) (Connected, Connecting…, Reconnecting…, etc.). |
| **Plugin Status** | A plain-language summary of what the plugin is doing — for example *"Running observation"* while observing, or *"Running sequence - waiting for work"* when idle. |
| **Current Observation** | The target and observation type currently running. Updates when an observation is assigned and reads **"No observation running"** once it completes. |
| **Last Contact** | When the plugin last received a message from the server. During active observing this is continuous, so a recent value is expected. |

---

### Camera Readout Modes (Server Setting)

If your camera has more than one readout mode (for example a high-gain mode and an extended full-well mode), set its readout modes on the server once the plugin has connected: **Admin → Calibration Library → (your observatory) → Settings**, in the camera's card.

- **Default Readout Mode** — the mode the camera normally runs in. Observations whose exposures don't specify a readout mode run in it, and the plugin returns the camera to it after flats, darks/bias and each observation. **Set this for every multi-mode camera**: without it, the camera keeps whatever mode it was last left in (for example the mode the last flat or dark set used), so frames can end up in different modes on different nights.
- **Flat Readout Mode** — the mode flats are taken in; flats in this mode calibrate frames taken in any readout mode. Usually the same as the Default Readout Mode. Train NINA's Flat Wizard in this mode.

See [Per-Camera Settings](CALIBRATION_ADMINISTRATION.md#per-camera-settings) for details.

## Using the Asterism Container

### Adding to Your Sequence

1. Open NINA's **Advanced Sequencer**
2. In the left palette, find **Asterism** under containers
3. Drag it into your sequence

The container can be placed:
- As the main container (runs continuously)
- Inside other containers (for specific timing)

### Container Behavior

When the sequence runs, the Asterism container:

1. **Connects** to the server (if not already connected)
2. **Requests** an observation from the queue
3. **Executes** the assigned observation (slew, focus, capture)
4. **Uploads** FITS files to the server
5. **Reports** completion status
6. **Requests** the next observation
7. **Repeats** until queue is empty or operations are paused

### Calibration Items

Alongside the container, the **Asterism** category in the sequencer palette has two condition/instruction pairs for capturing calibration frames at times you choose. In both cases the **server decides what to capture** — the plugin just asks and captures. Your sequence must also contain the Asterism Container, which provides the server connection.

| Item | Type | Purpose |
|------|------|---------|
| **Flats Needed** | Condition | Runs its container **once** if the server needs flats; skips the whole block otherwise |
| **Asterism Flats** | Instruction | Captures the flats the server needs, from a flat panel (**Panel**) or the twilight sky (**Sky**). Formerly named *Asterism Calibration* — saved sequences still load. |
| **Darks Needed** | Condition | Keeps its container looping while dark/bias sets are outstanding at the camera's current temperature |
| **Asterism Darks** | Instruction | Captures the dark and bias frames the server needs |

Typical layouts:

```
Sequential Container   [Flats Needed]                       ← panel flats
├── Slew to panel / open cover
├── Asterism Flats   (Panel)
└── Teardown

Sequential Container   [Darks Needed + a time condition]    ← dusk or dawn darks
├── Cool Camera / close cover
├── Asterism Darks
└── Teardown
```

Always give a **dark block** a time condition as well as Darks Needed, and give a **Sky-mode flat block** a Sun Altitude (and, if you have one, Loop While Safe) condition — these are what end the block when your twilight window closes. Asterism Darks captures a set only when the camera's live temperature matches it, and **skips any set whose readout mode the camera doesn't offer** rather than capturing at the wrong mode. Making the camera dark (cover, roof, opaque filter) is your sequence's job. See the [Calibration Guide](CALIBRATION_GUIDE.md#capturing-darks-in-a-sequence) for full details.

### Other Asterism Sequencer Items

The **Asterism** category also has these general-purpose items:

| Item | Type | Purpose and settings |
|------|------|----------------------|
| **Log to Asterism** | Instruction | Sends a message (up to 500 characters) to the observatory's **Observatory History** and live **Event Log**, with a severity of **Info**, **Warning** or **Error**. Formerly named *Log to Observatory*. |
| **Signal Observatory State** | Instruction | Reports an [operational state](#operational-state) to the server: **Dusk Startup**, **Dusk Cooldown**, **Ready**, **Weather Hold**, **Shutdown** or **Error**. The state appears live in the Operations view header. |
| **Asterism Shutdown** | Condition | Loops **Until** or **While** the server has commanded the observatory to shut down: use it to stop the observing work when an admin shuts the observatory down, and to wait for the resume. See [Observatory Shutdown and Resume](OBSERVATORY_ADMINISTRATION.md#observatory-shutdown-and-resume). |
| **Asterism Device Connected** | Condition | Loops **Until** (default) or **While** a chosen NINA device reports connected: Camera, Mount, Filter Wheel, Focuser, Guider, Dome, Safety Monitor, Rotator, Switch, Flat Device or Weather. It watches in the background and cuts the running instruction short (for example a Wait) as soon as the answer changes. |

Both instructions have a **Send** setting, useful inside a loop:

| Send | Behavior |
|------|----------|
| **Every time** | Sends on every run (the default; sequences saved before this setting existed load with it) |
| **Once** | Sends on the first run only, until NINA restarts or the sequence is reloaded |
| **At most every** *N* **min** | Skips repeats within *N* minutes (1 to 1440, default 10) |

In a **Log to Asterism** message, `{SwitchBot}` and `{Seestar}` are replaced by the Bluetooth addresses set in the plugin options (see [Seestar Smart Telescopes](#seestar-smart-telescopes)), and any other `{Name}` by the value of the Sequencer Powerups variable of that name, for example `{SeestarIP}`.

### Telemetry and Equipment Reporting

The plugin automatically reports telemetry data to the server, including:

- **Equipment configuration**: Camera, mount, filter wheel, and focuser details
- **System information**: Computer name, OS version, NINA version
- **Safety device status**: Reports from connected weather/safety monitors

The telemetry collector starts and stops cleanly with the plugin connection, reducing resource usage when the plugin is idle.

### Connection Model

The plugin uses a **single-owner communications model** — only one WebSocket connection is maintained per observatory, regardless of how many NINA container instances exist. This means:

- **No duplicate connections**: NINA creates multiple container instances internally, but only one owns the WebSocket connection
- **One connection for the options page and the sequence**: a server or API key change made on the options page takes effect in a loaded sequence, without restarting NINA (plugin 5.9.0.11)
- **Automatic reconnection**: If the connection drops, the plugin reconnects automatically with exponential backoff
- **Clean sequence reload**: When you load a new sequence, the plugin detects the stale owner and seamlessly transfers ownership without creating duplicate connections
- **Shared resources**: All container instances share the same connection, ensuring messages route correctly

### Time Remaining Display

During observation execution, the plugin displays a **time remaining countdown** in the NINA sequencer. This shows how much time is left in the current observation window and prevents new exposures from starting if they can't complete before the window ends (with a 15-second overhead buffer for image download and processing).

### Integration with Safety Systems

Asterism works alongside NINA's safety features:

- **Weather Safety**: NINA's safety triggers take precedence
- **Startup/Shutdown**: Use NINA's standard sequences around the container
- **Park Positions**: NINA handles equipment parking

**Recommended sequence structure:**
```
Startup (your standard startup sequence)
  ├── Connect Equipment
  ├── Cool Camera
  └── Unpark Mount

Asterism Container
  └── [Observations executed here]

Shutdown (your standard shutdown sequence)
  ├── Park Mount
  ├── Warm Camera
  └── Disconnect Equipment
```

---

## Seestar Smart Telescopes

Asterism runs ZWO Seestar smart telescopes through NINA. NINA connects to the Seestar's built-in ASCOM Alpaca server (port 32323), and the Asterism plugin adds sequencer items for powering the Seestar and recovering from its connection problems.

### Seestar equipment

- **Cameras have no cooler.** Leave **Cool Camera** out of a Seestar sequence.
- **Minimum exposure.** A Seestar camera that reports a minimum exposure as short as 1 ms is accepted when the plugin connects. Observation exposures still start at 0.1 s.
- **Seestar S30 Pro: two cameras.** The S30 Pro has a **Telephoto** and a **Wide Angle** camera on one mount. The plugin pairs each camera with its focuser automatically, from the Alpaca device names; no setup is needed. Other Seestar models run as single-camera observatories.

On an S30 Pro:

| | Telephoto | Wide Angle |
|---|---|---|
| Filters | The filter wheel (**Dark**, **IR**, **LP**); **Dark** is for calibration only | A fixed **IR-cut** filter and no filter wheel. While the Wide Angle camera is active the filter wheel is disconnected, and its frames are recorded with `FILTER = IR-cut` |
| Centering and autofocus | Run on this camera | Uses the Telephoto's pointing and its own last focus position |
| Default | Observations start and end on the Telephoto | |

The Operations view and the observatory page show a **Camera** card and a **Focuser** card for each camera; the one NINA has connected carries the live data. In a real-time session (see [Direct Control Windows](OBSERVATORY_ADMINISTRATION.md#direct-control-windows)), the controller's **Camera** section shows the active camera and switches to the other with **Switch** (the Filter section then shows the fixed filter).

### Seestar Support items

These are in the **Asterism (Seestar Support)** category of the sequencer palette. The Bluetooth items use the Bluetooth LE radio of the NINA PC.

| Item | Type | Purpose and settings |
|------|------|----------------------|
| **Bluetooth Discovery** | Instruction | Scans for Bluetooth LE devices for **Scan for** *N* seconds (1 to 60, default 10) and lists each one's address, signal, kind (SwitchBot or Seestar), battery and name. Use it to find your Bot's and Seestar's addresses. Fails if Bluetooth is unavailable. |
| **Bluetooth Device Seen** | Condition | Loops **Until** (default) or **While** a matching device is in range. **seen** takes name prefixes and/or addresses, comma-separated (empty = any device); **Kind** is Any, SwitchBot or Seestar; **Min** is the minimum signal in dBm (default -100). It decides from the latest stored scan alone, whether from Bluetooth Discovery or an earlier check. It scans again only when that scan is older than **Reuse scans ≤** *N* **s** (default 60); 0 scans on every pass. A failed scan ends the loop. |
| **SwitchBot Press** | Instruction | Sends a command to a SwitchBot Bot, for example one mounted on the Seestar's power button. **Bot** is the Bot's address (default `{SwitchBot}`); the action is **Press**, or **On** / **Off** for a Bot in switch mode. **Password** is needed only if one is set in the SwitchBot app, and is saved in the sequence file. **Timeout** is 5 to 60 s (default 15). **Dry run** logs the command without sending it. Fails if the Bot can't be reached or doesn't answer OK. |
| **Alpaca Server Reachable** | Condition | Loops **Until** (default) or **While** an ASCOM Alpaca server answers, for example until the Seestar has finished booting. **reachable** is `host` or `host:port`; empty means the Seestar of NINA's telescope. **Timeout** is 1 to 30 s (default 3). Checked once per loop pass; a server that can't be resolved ends the loop. |
| **Alpaca Device Responding** | Condition | Loops **While** (default) or **Until** one Alpaca device answers a live property read. It catches a Seestar whose server still answers while the device driver has stopped responding, which otherwise makes NINA appear hung. Choose the device type and **#** (0 for the first), the **property** to read (default `connected`; a property such as `siderealtime` tests the link to the scope more thoroughly), the **server** (as above), the **timeout** (1 to 30 s, default 3), and how many **fails in a row** count as dropped (1 to 10, default 2). It probes in the background and interrupts the running instruction as soon as the device drops. |

**Device names and variables.** Set the Bot's and the Seestar's Bluetooth addresses once in **Options → Plugins → Asterism → Bluetooth** (**SwitchBot address**, **Seestar address**); sequence items can then name them as `{SwitchBot}` and `{Seestar}`, so one sequence works at every observatory. In the Bluetooth and Alpaca items, any other `{Name}` is the value of the Sequencer Powerups variable or constant of that name, for example `{SeestarIP}`. A missing setting or variable ends a Bluetooth Device Seen loop.

**SwitchBot safety limit.** Commands to one Bot are sent at least 5 seconds apart, and at most 3 commands per Bot per minute; more are refused without being sent, so a sequence that loops by mistake can't keep toggling a power button.

**Power loops.** A Seestar that is switched off disappears from Bluetooth. A loop that presses the power button until the Seestar appears (or disappears) must see a fresh scan on each pass, so set **Reuse scans ≤ 0 s** on its Bluetooth Device Seen condition. With the default 60 s it can reuse an old result and press again.

A typical Seestar layout:

```
Sequential Container   [Bluetooth Device Seen: Until {Seestar}, Reuse scans ≤ 0 s]   ← power on
├── SwitchBot Press   ({SwitchBot}, Press)
└── Wait for Time Span

Sequential Container   [Alpaca Server Reachable: Until]          ← wait for boot
└── Wait for Time Span

Connect All Equipment

Sequential Container   [Asterism Device Connected: Until Camera]  ← wait for the camera
└── Wait for Time Span

Sequential Container   [Alpaca Device Responding: While Telescope]
└── Asterism Container
```

As with any observatory, your sequence remains responsible for safety (see [Safety and Responsibility](#important-safety-and-responsibility)).

---

## FITS Provenance Headers

Frames captured through Asterism carry provenance headers in their FITS so a file can always be traced back to its origin:

- **`SOFTWARE`** — `Asterism <version>` (the acquisition software), plus a per-image **`IMAGEID`**
- An attribution id — **`OBSID`** on science frames, or **`CALID`** on calibration frames
- On science frames, additional keys such as **`SSASGNID`** (assignment), **`SSPROJ`**/`SSPROJID` (project), and observatory/observer identifiers

Each frame self-identifies from its own image type, so calibration frames are always attributed as calibration (never mis-filed under a science observation), and multi-target observations stamp the correct per-frame target on `OBJECT`. These headers are written into the FITS you download — no configuration is needed.

## Rice Compression for FITS Files

Asterism supports Rice-compressed FITS files (`.fits.fz`), which can reduce file sizes by 50-70% while preserving all scientific data losslessly. This significantly reduces upload times and storage requirements.

### Enabling Rice Compression in NINA

1. Open NINA **Options** > **Imaging** > **Image File Settings**
2. Find the **Compression** setting
3. Select **Rice** from the dropdown
4. Optionally adjust the **Quantization Level** (higher = more compression, slightly less precision for floating-point data)

When enabled, NINA will save all FITS files with the `.fits.fz` extension.

!!! note "The \"Uncompressed uploads\" badge"
    An observatory that uploads plain `.fits` files gets an **Uncompressed uploads** badge on the Asterism site. After you turn Rice compression on, the badge stays for up to 48 hours after the last uncompressed file and then clears on its own. See [Observatory Administration — Uncompressed Upload Warning](OBSERVATORY_ADMINISTRATION.md#uncompressed-upload-warning).

### Benefits of Rice Compression

| Aspect | Benefit |
|--------|---------|
| **File size** | 50-70% smaller than uncompressed FITS |
| **Upload speed** | Faster uploads to the server |
| **Storage** | Reduced storage costs |
| **Data integrity** | Lossless compression - no data loss |
| **Compatibility** | Widely supported in astronomy software |

### Decompressing .fz Files

If you need to work with the original uncompressed FITS files, several tools can decompress `.fits.fz` files:

#### AstroImageJ

1. Download AstroImageJ from: https://www.astro.louisville.edu/software/astroimagej/
2. Open the `.fits.fz` file directly - AstroImageJ handles decompression automatically
3. To save uncompressed: **File** > **Save As** > **FITS**

#### CFITSIO funpack (Command Line)

The `funpack` utility from NASA's CFITSIO library is the standard tool:

1. Download CFITSIO from: https://heasarc.gsfc.nasa.gov/fitsio/
2. Decompress a single file:
   ```
   funpack image.fits.fz
   ```
3. Decompress multiple files:
   ```
   funpack *.fz
   ```

#### Python with Astropy

```python
from astropy.io import fits

# Read compressed file (automatic decompression)
data = fits.getdata('image.fits.fz')

# Save as uncompressed FITS
fits.writeto('image.fits', data)
```

#### Other Compatible Software

These applications can open Rice-compressed FITS files directly:
- **[AstroImageJ](https://www.astro.louisville.edu/software/astroimagej/)** - Full support
- **[PixInsight](https://pixinsight.com/)** - Full support
- **[Siril](https://siril.org/)** - Full support
- **[DS9](https://sites.google.com/cfa.harvard.edu/saoimageds9)** (SAOImage) - Full support

---

## Testing with ASCOM Simulators

Before running sequences on your real observatory equipment, we strongly recommend testing with ASCOM simulators. This allows you to verify your sequence works correctly without risk to equipment or wasted observing time.

### Why Test with Simulators?

- **No equipment risk**: Test complex sequences without moving real hardware
- **Daytime testing**: Develop and debug sequences during the day
- **Faster iteration**: Simulators run quickly without real slew/exposure times
- **Verify logic**: Confirm your sequence flows correctly before a real session

### Installing ASCOM Simulators

1. **Download ASCOM Platform**
    - Get the ASCOM Platform from: https://ascom-standards.org/
    - Get the simulators from: https://ascom-standards.org/Downloads/DevTools.htm

2. **Available Simulators**
    - **Telescope Simulator**: Simulates mount movement and tracking
    - **Camera Simulator**: Generates test images with configurable properties
    - **Focuser Simulator**: Simulates focus position changes
    - **Filter Wheel Simulator**: Simulates filter changes
    - **Dome Simulator**: Simulates dome rotation and shutter

### Configuring NINA for Simulator Testing

1. Open NINA **Options** > **Equipment**
2. For each device type, select the ASCOM Simulator:
    - Telescope: "ASCOM Telescope Simulator"
    - Camera: "ASCOM Camera Simulator"
    - Focuser: "ASCOM Focuser Simulator"
    - Filter Wheel: "ASCOM FilterWheel Simulator"

3. Connect to simulators and verify they respond

### Testing Your Sequence

1. **Create a test observation** in the web interface with a visible target
2. **Build your sequence** with the Asterism container
3. **Run the sequence** with simulators connected
4. **Verify**:
    - Plugin connects to server
    - Observation is assigned
    - Simulated slew occurs
    - Exposures are taken (simulated)
    - Files are uploaded to server
    - Observation completes successfully

### Tips for Effective Testing

- Use short exposure times (1-5 seconds) for faster testing
- Create test observations with targets currently above the horizon
- Test your startup and shutdown sequences too
- Verify error handling by intentionally causing failures

Once your sequence works reliably with simulators, you can switch to real equipment with confidence.

---

## Database Management

### Local State Database

The plugin maintains a local SQLite database for:
- Pending file uploads
- Observation state recovery
- Crash recovery information

**Location:** `%LOCALAPPDATA%\NINA\ScienceScheduler\science_scheduler_state.db`

### Clear Local Database

If you experience issues with stuck observations or upload queue problems:

1. Go to plugin settings
2. Scroll to **Database Management**
3. Click **Clear Local Database**
4. Confirm the action

**Warning:** This removes all pending uploads and cached state. Use only when troubleshooting.

---

## Troubleshooting Quick Reference

| Issue | Check |
|-------|-------|
| Plugin not loading | NINA version, .NET runtime, file location |
| Can't connect | **Test Connection** on the options page shows which step fails |
| Registration fails | Required fields filled, valid email, location set in NINA |
| No observations | Queue status, operations enabled, visibility |

See [Troubleshooting](TROUBLESHOOTING.md) for detailed solutions.

---

## Next Steps

- **New observatory?** See [Observatory Registration](OBSERVATORY_REGISTRATION.md)
- **Ready to observe?** Run your sequence with the Asterism container
- **Problems?** See [Troubleshooting](TROUBLESHOOTING.md)
