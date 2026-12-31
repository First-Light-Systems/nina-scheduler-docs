# Troubleshooting Guide

**Document Version**: 1.8 | **Last Updated**: December 2026

> **What's New in v1.3** (February 2026):
> - Updated connection troubleshooting for single-owner communications model
> - Automatic reconnection behavior documentation

Solutions for common problems with Asterism.

## Plugin Issues

### Plugin Not Loading in NINA

**Symptoms:**
- Plugin doesn't appear in NINA's plugin list
- Plugin appears but shows error status

**Solutions:**

1. **Check NINA version**
    - Required: NINA 3.2.0.9001 or later
    - Update NINA if needed

2. **Verify .NET Runtime**
    - Required: .NET 8.0, 9.0, or 10.0 — installed automatically with the ASCOM Platform; no separate download needed

3. **Check file location**
    - Files must be in NINA's version-scoped plugins folder: `%LOCALAPPDATA%\NINA\Plugins\<Major>.<Minor>.<Build>\ScienceScheduler\` (for example, `...\Plugins\3.2.0\ScienceScheduler\`)
    - Not in a subfolder within that directory

4. **Check for missing files**
    - `NINA.Plugin.ScienceScheduler.dll` is required
    - `manifest.json` is required

5. **Restart NINA**
    - Close NINA completely (check Task Manager)
    - Reopen NINA

---

### Can't Connect to Server

**Symptoms:**
- Status shows "Disconnected" or "Connecting..."
- Connection timeout errors

**Solutions:**

1. **Click Test Connection** in **Options > Plugins > Asterism**
    - It checks each step of reaching the server and says what is wrong at the first one that fails (see [Server Connection window](PLUGIN_SETUP.md#server-connection-window))
    - **Copy Details** copies the result to send to support
    - Plugin 5.9.0.10 and earlier have no such button: check that **Server URL** is a full address, such as `wss://hostname`

2. **Check network connectivity**
    - Is this PC online? Can a browser on it open the server's web page?
    - Is the port open? (443 unless your **Server** setting names another)

3. **Firewall settings**
    - Windows Firewall may block WebSocket connections
    - Add exception for NINA or the specific port

4. **VPN/Proxy issues**
    - Some VPNs block WebSocket traffic
    - Try disconnecting VPN temporarily
    - If **Secure connection** fails and names your security software, exclude the server or NINA from its secure traffic inspection

5. **Server status**
    - Confirm with administrator that server is running
    - Check if other observatories are connecting

**Note:** The plugin uses automatic reconnection with exponential backoff. If the connection drops, it will retry automatically (starting at 1 second, up to 60 seconds between attempts). You should see "Reconnecting..." status during this process. If it never reconnects, check the above items.

---

### Configuration Required Error

**Symptoms:**
- Plugin shows "Configuration Required" status
- Cannot enable plugin

**Solutions:**

Check all required fields in plugin settings:

| Field | Requirement |
|-------|-------------|
| Server | A host name, or blank for the default server |
| Observatory ID/Code | 3-20 chars, alphanumeric/dash/underscore |
| Observatory Name | Cannot be blank |
| Contact first name and last name | Both required to register, up to 50 characters each |
| Contact email | Must be valid email format |

---

### Authentication Failed

**Symptoms:**
- "Authentication failed" error
- "Invalid API key" message

**Solutions:**

1. **Click Validate Key** in **Options > Plugins > Asterism**
    - It collects a new key if one is waiting on the server; otherwise it says whether the key is unknown, expired or replaced
    - To enter a key an administrator sent you, click **API Key**, then **Enter API Key**

2. **For new registrations**
    - Fill in all required observatory information, then click **Register Observatory**
    - An administrator has to approve the observatory

3. **Fingerprint mismatch**
    - **Validate Key** shows whether this PC is the one on record
    - Contact a **server administrator** to reset your fingerprint

---

## Registration Issues

### Registration Not Completing

**Symptoms:**
- Plugin connects but stays "pending"
- No permanent API key received

**Solutions:**

1. **Contact administrator**
    - Registrations require manual approval
    - Provide your Observatory ID and contact email

2. **Check required fields**
    - All required fields must be valid
    - Email must be proper format

3. **Check server logs** (administrators)
    - Look for registration errors
    - Verify fingerprint is being received

---

### Fingerprint Mismatch

**Symptoms:**
- "Fingerprint mismatch" error
- Previously working connection now fails

**Causes:**
- Hardware was replaced
- Virtual machine was recreated
- Windows reinstallation

**Solutions:**

1. **Contact a server administrator** to:
    - Reset your hardware fingerprint (only server admins can do this)
    - The plugin will auto-enroll the new fingerprint on next connection

2. **Or re-register**
    - Use new observatory code
    - Complete registration process again

---

## Observation Issues

### No Observations Being Assigned

**Symptoms:**
- Plugin connected and ready
- No observations received

**Check:**

1. **Operations enabled?**
    - "Enable Operations" must be ON in plugin settings

2. **Queue has work?**
    - Check with administrator if queue has pending observations
    - Observations may all be for different time windows

3. **Visibility constraints**
    - Targets must be visible from your location
    - Check altitude and other constraints

4. **Equipment capabilities**
    - Your observatory must have required equipment
    - Some observations need specific filters

---

### Observation Stuck in Status

**Symptoms:**
- Observation shows "assigned" or "in_progress" but not running
- Status never changes

**Solutions:**

1. **Check NINA sequence**
    - Is the Asterism container running?
    - Are there errors in the NINA log?

2. **Clear local database (last resort)**
    - Plugin Settings > Database Management > Clear Local Database
    - Removes stuck state data
    - **Warning:** this also deletes the plugin's record of every frame that has not finished uploading. Those frames stay on the observatory's disk but will never be uploaded. Check the observation page first: if it shows frames still uploading or held at the observatory, wait for them before clearing.

3. **Restart sequence**
    - Stop and restart the NINA sequence
    - Plugin will reconnect and sync state

4. **Understand the monitors**
    - The server detects stuck observations: an active observation with no updates for **2 hours** is marked failed — unless its plugin is still connected, in which case it is given up to **18 hours** (weather holds, long autofocus) before being failed
    - See [Observation Lifecycle](OBSERVATION_LIFECYCLE.md) for details on all statuses, transitions, and monitors

---

### FITS Files Not Uploading

**Symptoms:**
- Observations complete but files don't appear on server
- Upload errors in logs

**Solutions:**

1. **Check upload queue**
    - Files are queued locally before upload
    - Network issues may delay uploads

2. **Verify network connection**
    - Server must be reachable
    - Check for firewall blocking uploads

3. **Do not clear the local database to fix uploads**
    - "Clear Local Database" deletes the plugin's record of every frame waiting to upload, including frames held after a failed upload. The files stay on disk but are never sent.
    - Frames that failed to upload are retried automatically: by the plugin every 15 minutes while it is connected and idle, whenever it reconnects, and when the server notices frames are missing. Restarting NINA also retries them.
    - The observation page shows how many frames are still waiting or held (see ["Frames still uploading"](#frames-still-uploading-on-an-observation)).

4. **Check disk space**
    - Both local and server storage
    - Full storage can prevent uploads

---

### Frames still uploading on an observation

**Symptoms:**
- An observation is **Completed** but shows few or no files, previews or quality metrics
- A notice on the observation page reads *Frames still uploading*, *Some frames are waiting to be re-sent*, *Frames still to arrive* or *Some frames have not arrived*

**What it means:** The observation's frames are captured at the observatory first and uploaded afterwards. On a busy night an observation can finish long before its frames arrive. The notice says where they are:

| Notice | Meaning | What to do |
|---|---|---|
| **Frames still uploading** | Frames are queued or uploading at the observatory. The notice gives the number waiting, and says if uploads are being slowed because the processing pipeline is busy. | Nothing. They arrive in turn. |
| **Some frames are waiting to be re-sent** | An upload failed several times and the frame is held at the observatory. It is retried automatically. | Nothing, unless it persists for hours: then check the observatory's network and disk. |
| **Frames still to arrive** | Fewer frames have arrived than were captured, and the observatory cannot say where the rest are: it is offline, or its plugin version does not report its upload queue or frames held after failed uploads. | Wait; update the plugin to see the detail. |
| **Some frames have not arrived** | The observatory reports nothing waiting or held, but frames are still missing. The server asks the observatory to re-send them for 24 hours after the run. | If it does not clear, the files may still be on the observatory computer. Contact the observatory operator. |
| **Frames still processing** | All frames arrived; previews and metrics are still being produced. | Nothing. |

While an observation is still capturing, a frame or two is always on its way; the notice appears only once several frames are outstanding.

The counts are for the observation's most recent run. The notice disappears when everything has arrived and been processed.

---

### "Uploads paced"

**Symptoms:**
- An amber **Uploads paced** chip appears on the observatory list, the observatory's detail page, or the operator views
- The observation's files page says *"Some frames may still be uploading…"*
- An observation shows frames captured but fewer files on the server than expected

**What it means:** This is **not an error**. When an observatory sends frames faster than its fair share of the processing pipeline, the server asks it to slow down so every observatory gets processed fairly. The frames are safe on the observatory and keep uploading automatically; the chip and notice disappear once it catches up. No action is needed — don't clear the plugin's upload queue.

---

### Observation Failed Immediately or Mid-Run

**Symptoms:**
- An observation fails as soon as it is dispatched, with a message about a filter
- An observation stops partway with a camera or slew error
- The telescope stops taking new work after several failures
- An observation fails with *The observation ended without capturing any images*

**What's happening:**

- **Filter not in the NINA profile** — if the observation asks for a filter the observatory's filter wheel doesn't have, it fails right away with a message naming the filter (rather than being retried all night and ending as Expired). **Fix**: edit the observation to use one of that observatory's filters, then resubmit it. A *disconnected* device, by contrast, is retried automatically.
- **Camera failure** — a camera that stops responding fails only the observation in progress (recorded as failed, not completed). After **3 consecutive** camera-failure observations, the telescope **stands down** instead of failing the rest of the queue. **Fix** (operator): reconnect the camera, then stop and restart the Asterism sequence in NINA.
- **No images captured** — a run that ends without a single image is marked **Failed** with the reason *The observation ended without capturing any images (0/N)*, not completed (or failed with a timeout if its window ran out). The usual causes are NINA's image folder and the camera. **Fix** (operator): in NINA, check that the folder in **Options > Imaging > Image File Settings** exists and that the camera is connected, then resubmit the observation.
- **NINA's image folder is missing** — this is now caught before the run starts: the observation fails at once with *NINA's image folder does not exist*, naming the path. **Fix** (operator): create the folder or choose an existing one in **Options > Imaging > Image File Settings**.
- **NINA refuses an exposure** — if NINA won't take an exposure while the camera is connected, the run stops at the **first** refusal and the failure gives NINA's own reason, instead of skipping every exposure in the plan. **Fix** (operator): correct what NINA reports, then resubmit.
- **Recenter slew failed** — if the mount doesn't reach the target when re-centering after a weather or safety pause, the observation fails and imaging stops so no frames are taken off-target. **Fix** (operator): check the mount, then resubmit the observation.

See [Observation Lifecycle — Common Questions](OBSERVATION_LIFECYCLE.md#common-questions) for more detail.

---

## Why Isn't My Observation Running?

If your observation is stuck in "Pending" or "Assigned" and never starts, it's usually because one or more scheduling constraints aren't being met.

### Constraints Checked by the Scheduler

The scheduler evaluates these constraints before dispatching an observation:

| Constraint | What It Checks |
|------------|---------------|
| **Altitude** | Target must be above the minimum altitude setting |
| **Airmass** | Target's airmass must be below the maximum airmass setting |
| **Moon Separation** | Target must be at least the configured degrees away from the moon |
| **Twilight** | Sky must be dark enough (astronomical, nautical, or civil twilight) |
| **Weather Safety** | Observatory safety device must report "safe" conditions |

If any constraint is violated, the observation cannot start.

### Viewing Constraint Violations

The observation detail page shows which constraints are currently preventing execution. Look for the **Constraint Violations** section, which lists each violated constraint with its current value vs. the required value.

### Common Violations and Fixes

**Target altitude too low:**

- The target hasn't risen high enough yet, or has already set too low
- **Fix**: Wait for the target to reach higher altitude, or lower the minimum altitude constraint (with the understanding that lower altitude means more atmospheric distortion)

**Moon too close:**

- The target is within the configured moon separation distance
- **Fix**: Reduce the moon separation constraint if the observation can tolerate more moonlight, or wait for the moon to move. The moon moves ~13° per day

**Airmass too high:**

- The target is too close to the horizon, resulting in excessive atmospheric path length
- **Fix**: Increase the maximum airmass constraint (e.g., from 1.5 to 2.0), or wait for the target to transit higher

**Weather unsafe:**

- The observatory safety device is reporting unsafe conditions
- **Fix**: Wait for conditions to improve. Weather holds are automatic — the scheduler will dispatch the observation once safety clears

**Twilight too bright:**

- The sky is not dark enough for the configured twilight requirement
- **Fix**: Wait for deeper darkness, or change the twilight constraint if your observation can tolerate brighter sky

### Partial Completion

Sometimes an observation starts but stops partway through because conditions change (e.g., target sets below minimum altitude, weather turns unsafe). The scheduler tracks this as a **partial completion** when at least 10% of exposures were captured.

Partially completed observations show what percentage was achieved and why execution stopped. You can resubmit the observation to capture the remaining exposures.

### Autofocus Problems

For autofocus-specific troubleshooting (unexpected AF behavior, triggers not firing, initial AF failures, missing log entries), see the dedicated **[Autofocus Guide — Troubleshooting](AUTOFOCUS_GUIDE.md#troubleshooting)** section.

---

## Calibration Issues

### Darks Being Skipped or Refused (Shutterless Cameras)

If your observatory captures no dark or bias frames and NINA shows a **red error notification** about calibration capture, your camera is likely **shutterless** and the plugin can't guarantee the light path is blocked.

A camera with no mechanical shutter must expose darks through an opaque ("dark") filter. The plugin refuses to capture rather than record a light-contaminated dark when any of these is true:

- No **Dark Filter** is configured in the plugin settings
- The configured Dark Filter name doesn't match any filter in your active NINA profile's wheel
- No filter wheel is connected

**Fix:**

1. In NINA, go to **Options** > **Plugins** > **Asterism**
2. Set the **Dark Filter** option to the exact name of an opaque/blank slot in your filter wheel (case-insensitive). Leave it empty only if your camera has a mechanical shutter.
3. Confirm that filter exists in **Options** > **Equipment** > **Filter Wheel**
4. Restart calibration capture

After repeated refusals the server automatically **backs off** dark requests for the observatory for a cooldown period; a successful capture or a calibration settings change clears the back-off immediately. See [Dark Filter (Shutterless Cameras)](PLUGIN_SETUP.md#dark-filter-shutterless-cameras) for details.

### Master Frames Not Appearing

For master-creation issues (not enough frames, missing master dark for flats, temperature mismatches) and an explanation of why some configurations show no calibration activity, see the [Calibration Guide](CALIBRATION_GUIDE.md#master-frame-creation) and [Calibration Administration](CALIBRATION_ADMINISTRATION.md#common-issues).

---

## Web Interface Issues

### Can't Log In

**Symptoms:**
- Login fails with valid credentials
- "Invalid credentials" error

**Solutions:**

1. **Check credentials**
    - Email/password correct?
    - Caps Lock on?

2. **Account status**
    - Account may be disabled
    - Contact administrator

3. **Browser issues**
    - Clear cookies and cache
    - Try different browser

---

### Observations Not Updating

**Symptoms:**
- Status changes not reflected in UI
- Need to refresh to see updates

**Solutions:**

1. **Check WebSocket connection**
    - Browser console may show connection errors
    - Try refreshing the page

2. **Browser compatibility**
    - Use modern browser (Chrome, Firefox, Edge)
    - Disable ad blockers that may interfere

---

### Page Errors or Blank Screens

**Symptoms:**
- Pages don't load properly
- JavaScript errors

**Solutions:**

1. **Hard refresh**
    - Ctrl+Shift+R (Windows)
    - Cmd+Shift+R (Mac)

2. **Clear browser cache**
    - Settings > Clear browsing data

3. **Check network tab**
    - Open browser dev tools (F12)
    - Look for failed requests

---

## Weather and Safety Issues

### Observatory Marked Unsafe

**Symptoms:**
- Observatory not receiving observations
- Safety status shows "unsafe" in admin interface

**Solutions:**

1. **Check safety device**
    - Verify your weather/safety device is connected and reporting
    - Check NINA's safety monitor shows correct status

2. **Review safety events**
    - Check observatory history for safety event timestamps
    - Compare with actual weather conditions

3. **Manual override** (administrators only)
    - If the safety device is reporting incorrectly, contact your administrator
    - Administrators can review safety events in the observatory history

### Equipment Configuration Changed Events

**Symptoms:**
- Observatory history shows "equipment_configuration_changed" events
- May indicate unexpected equipment changes

**Causes:**
- Changed camera, mount, or filter wheel in NINA
- Reconnected with different equipment profile
- Updated NINA equipment settings

**Solution**: These events are informational. Review the history to confirm the change was intentional. If unexpected, check your NINA equipment profile.

---

## Notification Issues

### Not Receiving Email Notifications

**Symptoms:**
- Observation changed state but no email received

**Solutions:**

1. **Check email is verified** — unverified emails cannot receive notifications
2. **Check spam/junk folder** — notification emails may be filtered
3. **Verify email notifications are enabled** in your Profile → Notification Preferences
4. **Check per-observation settings** — ensure email is checked and the relevant state is selected for the observation
5. **Use Test Notifications** in your profile to verify email delivery works

### Not Receiving Pushover Notifications

**Symptoms:**
- Observation changed state but no Pushover notification received

**Solutions:**

1. **Verify Pushover User Key** is correct in Profile → Notification Preferences
2. **Check device names** — if specified, ensure they match your Pushover device names exactly
3. **Verify Pushover app is installed** and configured on your device
4. **Use Test Notifications** in your profile to verify Pushover delivery
5. **Contact administrator** — the server may not have Pushover configured (`PUSHOVER_APP_TOKEN`)

### Notification Section Not Showing on Observation Form

**Symptoms:**
- No notification options visible when creating an observation

**Solution:**

- You must enable at least one notification channel (Email or Pushover) in your **Profile → Notification Preferences** first
- The notification section only appears when you have at least one channel enabled

---

## Advanced Troubleshooting

### Database Integrity (Administrators)

For data issues (orphaned references, stuck statuses, missing files), server administrators can run integrity scans to detect and repair problems from the server-administration tools in the web interface.

### AI Log Analysis (Administrators)

For complex issues, administrators can use AI-powered log analysis. The system automatically collects NINA plugin logs and can submit them to Claude for comprehensive diagnostic reports. See the **[Log Analysis Guide](LOG_ANALYSIS_GUIDE.md)** for full details.

### Using Docker Log Search (Administrators)

For server-side issues, administrators can use the built-in log viewer:

1. Navigate to **System** → **Log Viewer** in the admin interface
2. Select the relevant container (e.g., `nina-scheduler-api`)
3. Use **regex search** to find specific error patterns
4. Common search patterns:
    - `error|Error|ERROR` - Find all errors
    - `observatory_id.*YOUR_CODE` - Find events for a specific observatory
    - `WebSocket.*close` - Find connection closures

---

## Getting Help

### Contact Support

Use the **Contact Support** page in the web interface to submit a support request.

**How to submit a request:**

1. Navigate to **Contact Support** from the main menu
2. Select a **category**:
    - Bug Report — something isn't working as expected
    - Feature Request — suggest a new feature or improvement
    - Account Issue — login problems, permissions, profile issues
    - Observation Issue — problems with a specific observation
    - General Question — usage questions, how-to inquiries
    - Other — anything that doesn't fit the above categories
3. Enter a **subject** (5–200 characters) summarizing your issue
4. Provide a **detailed description** (20–5,000 characters) with as much context as possible
5. Your email is auto-populated from your account
6. Click **Submit**

You'll receive a confirmation with a **ticket number** in the format `SUP-YYYY-NNNNN` (e.g., `SUP-2026-00042`). Expected response time is 24–48 hours.

**Viewing past requests:**

Navigate to **Contact Support** and click **My Requests** to see your submission history, including current status and any responses.

### Before Contacting Support

Gather this information:

**For plugin issues:**
- NINA version
- Plugin version (from plugin list)
- Windows version
- Error messages (exact text)
- NINA log file (relevant sections)

**For web interface issues:**
- Browser and version
- Error messages
- Screenshots of the problem

**For observation issues:**
- Observation ID
- Observatory code
- Time when issue occurred
- Status that was displayed

### Log Locations

**NINA logs:**
```
%LOCALAPPDATA%\NINA\Logs\
```

**Plugin state database:**
```
%LOCALAPPDATA%\NINA\ScienceScheduler\
```

### Contact Information

- **Technical issues**: Contact your system administrator
- **Account issues**: Contact your institution's scheduler admin
- **Bug reports**: [Submit a bug report](https://github.com/First-Light-Systems/nina-scheduler-docs/issues/new?template=bug_report.md)
- **Feature requests**: [Request a feature](https://github.com/First-Light-Systems/nina-scheduler-docs/issues/new?template=feature_request.md)
- **NINA and advanced sequencing**: Join the [NINA Discord](https://discord.gg/nighttime-imaging-n-astronomy-244681146296762369) for community help with NINA features and building advanced sequences

---

## Quick Reference

| Problem | First Thing to Try |
|---------|-------------------|
| Plugin won't load | Check NINA version (3.2.0.9001+), .NET runtime (8.0/9.0/10.0) |
| Can't connect | Click **Test Connection** in the plugin options |
| Auth failed | Click **Validate Key** in the plugin options |
| No observations | Check "Enable Operations" is ON |
| Stuck observation | Clear local database |
| Upload failing | Check network; uploads are retried automatically (do not clear the local database) |
| Can't log in | Clear browser cache |
| Observation won't start | Check constraint violations on detail page |
| Safety/weather issue | Check safety device, review history |
| Equipment changed | Review observatory history events |
| No notification emails | Check profile preferences, verify email |
| No Pushover alerts | Check user key, test from profile |
