# Observatory Administration

**Document Version**: 2.13 | **Last Updated**: January 2027

> **What's New in v2.13** (January 2027):
> - **Uncompressed Upload Warning** — what the "Uncompressed uploads" badge means, how long it stays after the setting is fixed, and how to turn it off for a site that wants uncompressed files
>
> **What's New in v2.12** (December 2026):
> - **Observatory Shutdown / Resume** — stand an observatory down remotely, for tonight or indefinitely, with a required reason
> - **Admin Control Center** — Own / Can Access selector on the Observatories and Projects lists, organization Type column and filter, organization access tree, and Analytics computed on the server for what you administer
> - **Observatory History** is now kept permanently; people's names, emails and IP addresses are shown only to the observatory's managers
>
> **What's New in v2.11** (November 2026):
> - **Direct Control Windows** — observers book short windows to drive a Remote Control-enabled observatory themselves
> - **Schedule Analytics** — now shows every observatory you can access, read-only where you can't administer it
> - Warning/Critical announcements must be acknowledged when booking observations
>
> **What's New in v2.8** (June 2026):
> - **Reservations** — block out observatory time with auto-suspend/resume of in-progress observations
> - **Observatory Map** — live geographic fleet view (server admins)
> - **Pipeline Performance Stats** — per-stage timing of the observation-to-archive pipeline
>
> **What's New in v2.7** (March 2026):
> - Announcements (MOTD) — observatory owners and admins can post announcements with acknowledgment tracking
>
> **What's New in v2.6** (March 2026):
> - Organization observatory membership — add organizations as observatory members with inherited permissions
>
> **What's New in v2.4** (February 2026):
> - Autofocus configuration section with link to dedicated guide
>
> **What's New in v2.3** (February 2026):
> - Custom Observatory Page section covering page customization by owners and admins
>
> **What's New in v2.2** (February 2026):
> - Plugin update management section for observatory administrators
>
> **What's New in v2.1** (February 2026):
> - Weather history collection with configurable intervals and retention
> - Weather history settings UI with observatory omit list

This guide covers how to manage observatory members, permissions, and operational controls.

## Overview

Observatories can have multiple members with different levels of access. Permissions control what each member can do:

| Permission | Description |
|------------|-------------|
| `can_view` | View observatory status, queue, and observation history |
| `can_observe` | Create and manage their own observations |
| `can_operate` | Manage the queue and all observations |
| `can_admin` | Configure observatory settings and manage members |

## Permission Details

### can_view

The most basic permission level. Members with only `can_view` can:

- See observatory status (online/offline, current activity)
- View the observation queue
- See observation history and results
- View captured images (if allowed by observation owner)

**Typical use**: Stakeholders, students, or interested parties who want to monitor progress.

### can_observe

Members with `can_observe` can do everything in `can_view`, plus:

- Create new observation requests
- Edit their own pending observations
- Cancel their own observations
- View and download their own captured data

**Typical use**: Researchers, students, or club members who submit observation requests.

### can_operate

Members with `can_operate` can do everything in `can_observe`, plus:

- Edit or cancel **any** observation in the queue (not just their own)
- Change observation priorities
- Mark observations as complete or failed
- Put observatory in maintenance mode

**Typical use**: Observatory operators, night assistants, or trusted senior members.

### can_admin

Members with `can_admin` have full control:

- All permissions above
- Add and remove observatory members
- Change member permissions
- Update observatory settings (location, equipment, capabilities)
- Configure scheduling preferences
- Transfer observatory ownership (if owner)

**Typical use**: Observatory director, primary owner, or system administrators.

## Managing Members

### Adding a Member

To add a member to your observatory (requires `can_admin`):

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Click **Add Member**
4. Search for the user by email address
5. Set their permissions using the checkboxes:
    - [ ] Can View
    - [ ] Can Observe
    - [ ] Can Operate
    - [ ] Can Admin
6. Click **Add Member**

!!! tip "Permission Combinations"
    Permissions are independent checkboxes, not hierarchical roles. You can grant any combination. For example, a member could have `can_view` and `can_admin` but not `can_observe` or `can_operate`.

### Updating Member Permissions

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Find the member in the list
4. Click **Edit** (pencil icon)
5. Adjust the permission checkboxes
6. Click **Save**

### Removing a Member

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Find the member in the list
4. Click **Remove** (trash icon)
5. Confirm the removal

!!! warning "Removing Members with Active Observations"
    When you remove a member, their pending observations remain in the queue but they can no longer manage them. Consider reassigning or canceling their observations first.

## Organization Members

Organizations can be added as first-class members of any observatory, not just organization-owned observatories. When an organization is added, all of its members gain access to the observatory with permissions inherited from their organization role.

### Adding an Organization

To add an organization as an observatory member (requires `can_admin`):

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Click **Add Organization** (next to the Add Member button)
4. Select the organization from the dropdown
5. Set the organization's permissions using the checkboxes:
    - [ ] Can View
    - [ ] Can Observe
    - [ ] Can Operate
    - [ ] Can Admin
6. Click **Add**

!!! note "Owner Organization Excluded"
    If the observatory is owned by an organization, that organization is automatically a member with full permissions and does not appear in the "Add Organization" list.

### Permission Inheritance

When an organization is added as an observatory member, individual users inherit permissions based on their role within the organization — **but always capped by the permissions the organization itself was granted on the observatory**. A member never receives more access than the organization's own observatory-membership grant holds.

| Organization Role | Observatory Permissions | Description |
|-------------------|------------------------|-------------|
| **Owner** | Up to `can_admin` + `can_operate` | Highest level, clamped to the organization's grant |
| **Admin** (has `can_manage_members` or `can_manage_observatories`) | Up to `can_admin` + `can_operate` | Management/operational level, clamped to the organization's grant |
| **Regular Member** | Up to `can_view` + `can_observe` | View and submit observations, clamped to the organization's grant |

The permissions shown describe the *intended* level for each role; the effective permissions are limited to what the organization was granted on the observatory. For example, if the organization holds only `can_view` on the observatory, even an organization owner inherits only `can_view`.

### Members Table Display

The members table shows both individual users and organizations:

- **Individual users** display with a person icon
- **Organizations** display with a business icon and can be expanded to show their members
- Organization members are loaded on expand (click the organization row to see its users)
- Each expanded user row shows their inherited permissions
- The organization owner displays **"Owner"** and **"Org Owner"** badges
- Organization admins display **"Admin"** and **"Operate"** badges

### Updating Organization Permissions

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Find the organization in the list
4. Click **Edit** (pencil icon) on the organization row
5. Adjust the permission checkboxes
6. Click **Save**

Editing an organization's permissions updates the inherited permissions for all of its members.

### Removing an Organization

1. Go to **Observatories** → Select your observatory
2. Click the **Members** tab
3. Find the organization in the list
4. Click **Remove** (trash icon)
5. Confirm the removal

When an organization is removed, all of its members immediately lose observatory access gained through that organization.

!!! warning "Cannot Remove Owner Organization"
    If the observatory is owned by an organization, that organization cannot be removed from the members list. Transfer ownership first if you need to remove the owning organization.

## Membership Trees

To see everyone who can reach an observatory, organization, or project — including access that arrives through nested/member organizations — open its **membership tree** from the admin Control Center (the observatory, organization, and project panes each offer one). The tree shows the root entity, its direct members, and, recursively, the members reached through member organizations, each with their **effective permission** chips. Nodes are clickable and open the corresponding Manage Members view.

This is distinct from a user's **Access Tree**, which starts from a single user and shows every organization, observatory, and project *that user* can reach.

## Observatory Ownership

### Individual vs Organization Ownership

Observatories can be owned by:

- **Individual User**: A single person controls the observatory
- **Organization**: The organization owns the observatory, and organization members with appropriate permissions can manage it

### Transferring Ownership

Observatory owners can transfer ownership to another user:

1. Go to **Observatories** → Select your observatory
2. Click **Settings** tab
3. Click **Transfer Ownership**
4. Select the new owner (must be a current member)
5. Confirm the transfer

!!! danger "Ownership Transfer is Permanent"
    Once transferred, you lose owner privileges unless the new owner grants them back.

### Organization Observatories

For organization-owned observatories:

- Organization members with `can_manage_observatories` permission can create observatories for the organization
- Observatory membership is separate from organization membership
- You can add non-organization members to an organization's observatory
- When ownership is transferred to an organization, that organization is automatically added to `organization_members` with full permissions
- The owning organization cannot be removed from the observatory's member list

See [Organizations](ORGANIZATIONS.md) for details on organization permissions and [Organization Members](#organization-members) for adding organizations as observatory members.

## Subscription

When subscription limits are being enforced, the observatory details page shows a **Subscription** card in the header identifying the tier that governs the observatory — either its own plan or the one **inherited from its owning organization** (shown as "Inherited from *name*"). Select the card to open a window with the plan description and a full list of entitlements: user, observatory, project, and sub-organization caps, storage, monthly base hours, allowed observation types, API access, and more.

Plan changes are recorded in the observatory's **History** as `subscription_assigned`, `subscription_changed`, or `subscription_cancelled` events. The card appears only when the server is enforcing subscriptions; it is hidden when enforcement is off or warn-only.

## Common Scenarios

### Research Group Setup

A university research group might configure:

| Member | Permissions | Rationale |
|--------|-------------|-----------|
| Professor | can_admin | Full control |
| Postdoc | can_operate | Manages queue and assists students |
| Graduate students | can_observe | Submit and manage own observations |
| Undergrads | can_view | Monitor progress, learn the system |

### Amateur Astronomy Club

A club sharing telescope time might use:

| Member | Permissions | Rationale |
|--------|-------------|-----------|
| Club president | can_admin | Manages membership |
| Equipment manager | can_operate, can_admin | Maintains equipment, manages operations |
| Active members | can_observe | Submit observation requests |
| New members | can_view | Observe before getting telescope time |

### Remote Hosting Service

A hosting provider managing customer access:

| Member | Permissions | Rationale |
|--------|-------------|-----------|
| Provider admin | can_admin | System administration |
| Customer | can_observe | Full access to their telescope time |
| Customer's collaborator | can_view | View results only |

## Operations and Dispatch Controls

Observatory administrators can control observatory operations through the **My Observatories** page:

### Dispatching Control

| Setting | Effect |
|---------|--------|
| **Dispatching ON** | Scheduler can assign new observations to this observatory |
| **Dispatching OFF** | No new observations assigned; current observation may complete |

Disable dispatching during maintenance, testing, or when you need to run manual sequences.

### Operations Control

| Setting | Effect |
|---------|--------|
| **Operations ON** | Observatory accepts and executes observations normally |
| **Operations OFF** | Observatory stays connected but pauses execution |

The Operations state is useful during weather holds or equipment issues when you want to maintain the connection but not execute observations.

!!! note "Operations is read-only in the web GUI"
    Operations cannot be toggled from the web interface — it is **set in the NINA plugin** and reported to the server. The web GUI displays the current Operations state but does not change it. The only operational control you can toggle from the web is **Dispatching** (above).

Dispatching changes take effect immediately and the status is visible to all users viewing the observatory.

## Observatory Shutdown and Resume

**Shutdown** stands a running observatory down from Asterism: for maintenance, unsafe conditions, or any other reason to stop it remotely. The server keeps the shutdown until it is resumed (or its timer runs out) and sends it to the plugin, including again after the plugin reconnects.

**Who can use it:** the observatory's owner, members with `can_admin`, and server admins.

### Shutting Down an Observatory

Start a shutdown from either of these:

| Where | Control |
|-------|---------|
| Observatory detail page | **Shut down** button in the header action row |
| Operations View, **Observatory** tab | **Shut down observatory** button under the observatory name |

In the admin Control Center's **Observatories** pane, a shut-down observatory shows a warning icon on its row (see [Resuming](#resuming)).

The **Shut down observatory** dialog asks two things:

- **When should it come back online?** Choose **Shut down for tonight (auto-resume)** or **Shut down indefinitely (resume manually)**. An indefinite shutdown stays in effect until someone resumes it.
- **Reason (required)**: for example "maintenance tonight" or "unsafe weather". You can't send a shutdown without one.

For **Shut down for tonight**, choose when it resumes under **Resume**:

| Choice | Resumes |
|--------|---------|
| **Until a date & time I pick** | At the date and time you enter, in **UTC** (24-hour). The field shows the same moment in your local time underneath, and accepts a pasted ISO, JD or MJD time |
| **Until local sunrise** | At the next sunrise at the observatory |
| **Until astronomical dawn** | At the next astronomical dawn (Sun at −18°) at the observatory |
| **For a number of hours** | After the number of hours you enter |

Sunrise and astronomical dawn need the observatory's location to be set. A timed shutdown resumes on its own within about a minute of the chosen time.

After you click **Shut down**, a message says either **Shutdown sent to the observatory**, or that the plugin is offline and will apply the shutdown when it reconnects.

### What the Observatory Does

The plugin interrupts the running observation and leaves the observing loop of its N.I.N.A. sequence. Asterism doesn't park the telescope or close the shutter itself: **your sequence does that**, in the instructions after the loop. Build the sequence like this:

1. Put the observing work inside a loop with the **Asterism Shutdown** condition (category **Asterism**) set to **Until**: *Loop Until shutdown commanded*. It interrupts the work as soon as a shutdown arrives, even in the middle of an exposure.
2. After that loop, put your park and close instructions.
3. To wait for a resume, add a loop with the **Asterism Shutdown** condition set to **While**: *Loop While shutdown commanded*. It ends when the observatory is resumed.

!!! warning "Plugin and sequence requirements"
    - The plugin must be a version that supports remote shutdown. If the connected plugin doesn't, the dialog warns *"This observatory's plugin may ignore the shutdown"*: the shutdown is recorded on the server, but the plugin doesn't act on it until it's updated.
    - If the plugin is offline, its support can't be checked. The shutdown is recorded and delivered when it reconnects.
    - Only a sequence that uses the **Asterism Shutdown** condition stops. Others record the command but keep running.

### Resuming

While a shutdown is in effect, the observatory shows a **Shut down by an operator** (or **Shut down by an administrator**) banner with the reason, when it auto-resumes (or *Indefinite — stays down until resumed*), who requested it, and when. Both times are shown in **UTC**, for example `2027-05-01 03:30 UTC`. Click **Resume** on the banner or the header button, or the icon in the Control Center Observatories pane. The plugin is told at once, or when it next connects.

!!! note "Shutdowns set by a server administrator"
    A shutdown set by a server administrator shows **Shut down by an administrator** and *"Only a server administrator can clear this shutdown."* Owners and observatory admins can't resume it. A timed one still resumes on its own at its time.

Each shutdown, resume and re-send is recorded in [Observatory History](#observatory-history).

## Schedule Workspace (Target Planning)

The operator **Schedule** view is a target-planning workspace that shows the search tools side by side — **Exoplanet Transit Predictions**, **Deep Sky Predictions**, **Target Library**, and **Name Resolver** — each with its own criteria form and an explicit **Search** button, feeding a shared timeline below.

- Any tool can be **popped out into its own browser tab**; the pop-out inherits your current filters, and selections you make in it **sync back** to the timeline in the main tab in real time.
- On the Deep Sky and Target Library tools you can choose the **Project** new observations are filed under and open a **Telescope Configuration** dialog (aperture, focal length, pixel size, exposure limits, filter, binning) that is remembered per observatory.

It is available to any signed-in user with access to the observatory (typically the observatory's operators).

## Pipeline Performance Stats

The observatory operations view includes a **Performance Stats** panel that breaks the observation-to-archive pipeline into its component stages, so you can see where time is spent and spot bottlenecks (a slow uplink, a backed-up processing queue, long slews). Metrics are averaged over a selectable window (**7 / 30 / 90 days**) and refresh as observations complete.

| Stage | What it measures |
|-------|------------------|
| **Assigned → Started** | Time from assignment until the plugin reports the observation started |
| **Started → First image** | Setup time to the first uploaded image (slew, autofocus, first exposure) |
| **Inter-image capture** | Average gap between consecutive captures within an observation |
| **Captured → Uploaded** | Time from image capture to the file landing on the server (upload lag) |
| **Link throughput** | Effective upload throughput in MB/s |
| **Uploaded → Job created** | Server queue latency from file arrival to a processing job being created |
| **Job created → Completed** | Processing job duration to successful completion |

A footer summarizes the sample size (observations and files) and the processing **job success rate** for the period. The panel is visible to members with `can_view` on the observatory.

!!! tip "Diagnosing Slow Sites"
    A large **Captured → Uploaded** time or low **Link throughput** points to a bandwidth-limited uplink — expected at residential sites and the reason the server tolerates long calibration upload lag. A large **Uploaded → Job created** time instead points to a backlog in server-side processing.

## Reservations (Blocking Time)

Reservations let an observatory admin block out a window of time during which the scheduler will not use the observatory — for partner programs, guest observers, classes, outreach, or maintenance.

**Who can manage reservations:** Members with `can_admin` on the observatory (and server admins).

### Creating a Reservation

From the **Observatories** card, click the **reservations icon** (*"Manage reservations (blocked time)"*) on the observatory's row to open the reservations page, then click **New reservation**. A reservation has these fields:

| Field | Required | Notes |
|-------|----------|-------|
| **Title** | Yes | Short name shown on the schedule (e.g., "Maintenance", "Guest Observer") |
| **Purpose** | Yes | Longer description of why the time is blocked |
| **Contact name** | Yes | Person responsible for the reservation |
| **Contact email** | No | |
| **Contact phone** | No | |
| **Start time** | Yes | Entered in **UTC** |
| **End time** | Yes | Entered in **UTC**; must be after the start |

!!! note "Times Are UTC"
    Reservation start/end times are entered and displayed in **UTC**. There is no recurrence — each reservation is a single, one-off window. Schedule recurring blocks by creating them individually.

### What a Reservation Does

While an observatory is inside an active reservation:

- **New work is blocked** — the scheduler will not assign new observations to the observatory for the duration of the block. This is absolute; there is no override/bypass while a reservation is active.
- **In-progress observations auto-suspend** — any observation running when the block begins is automatically **suspended** (not cancelled), with the reason "Observatory Reserved".
- **Automatic resume** — when the reservation ends (or is cancelled early), suspended observations are automatically resumed from where they left off, within about a minute. No manual action is needed.
- **Timeline awareness** — for observatories that bypass dark-time constraints (daytime operation), flexible proposed observations are visually shifted past the block on the schedule so they don't appear to collide with it.

### Editing and Cancelling

- **Scheduled** (future) reservations can be edited (pencil icon). Once a reservation has **started**, it can no longer be edited.
- **Active** or **scheduled** reservations can be canceled. Cancelling asks for a **cancellation reason** and an **actual end time** (UTC, defaulting to now) — useful when a maintenance window finishes early so the scheduler can resume sooner.
- A toggle on the reservations page shows cancelled reservations alongside active ones.

### How Reservations Appear

- On the schedule timeline (and the [Schedule Analytics](#schedule-analytics) pane), reservations show as **orange hashed bands** ([Direct Control windows](#direct-control-windows) show as solid blue bands). Hovering shows the title, start/end, purpose, and contact details, with status (active / scheduled / completed / cancelled).
- Clicking a band opens the reservations page for that observatory (admins only).
- On an observation's constraint checks, a blocking reservation appears as a red `reserved_time` chip.

Reservation changes broadcast in real time, so open schedule and analytics views refresh automatically when a reservation is created, edited, or cancelled.

## Direct Control Windows

A **Direct Control** window is a short block of time, booked by an observer, during which they drive the observatory themselves in real time instead of the scheduler running it. It works like a [reservation](#reservations-blocking-time) that one person books for their own use.

### Enabling Remote Control

Direct Control is only available on observatories with Remote Control turned on. An observatory admin turns it on with the **Enable Remote Control** switch in the observatory's edit form (*"When disabled, prevents Remote Control sessions from being started."*). The **Observatory Management** list also has a **Remote Control** column showing Enabled/Disabled with a switch, and — when enabled — an **Authorized users…** button for granting real-time control to individuals beyond the observatory's owners and admins.

### Booking a Window

Anyone with observer access to the observatory can book a window:

1. In the Operations View, open the **Obs** menu and choose **Schedule Direct Control**. (If Remote Control is off, the item is disabled with the hint *"Remote Control is not enabled for this observatory"*.)
2. Pick a **Start (UTC)** — times are in UTC, 24-hour, on the quarter hour.
3. Choose a **Window length** from 15 to 90 minutes, in 15-minute steps.
4. Click **Book window**.

The dialog helps you pick a valid time:

- It shows that night's **dark hours** (UTC). Unless the observatory bypasses dark time, the **whole window must be in dark time**.
- It lists everything **already booked** that UTC day. A window that overlaps another reservation or Direct Control window is refused.
- It shows the window in the observatory's local time as well as UTC.

The [Asterism Assistant](ASTERISM_ASSISTANT.md) can also draft a booking for you to confirm.

### What a Window Does

- **Scheduled work is held** — the scheduler doesn't start new observations during the window. An observation in progress when it begins is suspended and resumes automatically afterwards, exactly as for a [reservation](#what-a-reservation-does).
- **Only the booker (and admins) can take control** during the window.
- **It is visible on the schedule** — a solid blue band labelled **Direct Control: …** on the schedule timelines and in [Schedule Analytics](#schedule-analytics), and a row with a blue **Direct Control** badge on the Multi-Day Schedule.

### Controller and Spectator Links

After booking, the dialog shows two links, and you are emailed them as well:

- **Controller (you)** — opens the real-time control page. You must be signed in to control the observatory.
- **Spectator (shareable)** — lets others watch.

The links work only during your window. Opened too early, the page shows **Not started yet**; after the window ends or is cancelled, it shows **Reservation over**. The session starts automatically when your time arrives.

!!! warning "Open the controller link within 15 minutes"
    If the controller link isn't opened within **15 minutes** of the start, the window is cancelled automatically, the rest of the time goes back to the scheduler, and you are emailed to say why. If an admin cancels your window, you are emailed the reason and who cancelled it.

## Admin Control Center

The admin Control Center opens for server admins, for observatory owners and members with `can_admin`, and for organization owners and members who can manage the organization's members, observatories or projects. What each pane lists is limited to what you can reach.

### Own / Can Access

The **Observatories** card and pane, and the **Projects** pane, have a selector at the top:

| Choice | Lists |
|--------|-------|
| **Own** | Observatories you own, directly or through an organization you own. Projects you own, directly or through an organization or observatory you own. |
| **Can Access** | Everything you can reach: as owner, as a member, through an organization, or (observatories) through a network share; projects also include public ones. |

**Can Access** is the default. The Observatories card and pane share one choice, so they always list the same observatories. Choosing on the card doesn't open the pane.

### Organizations Pane

The **Organizations** pane lists the organizations you own or can manage members of.

- A **Type** column shows each organization's type (University, College, High School, Research Institute, Observatory, Company, Nonprofit, Sponsored, Department, Team, Course, Virtual Telescope Network, Other), and a **Type** filter limits the list to one type.
- **Show member orgs** shows the member organizations nested under each organization.
- The **Access tree** icon on a row opens the **Organization Access Tree**: every observatory that the organization's members (and the members of its member organizations) can reach, and how each member reaches it — **Owner**, **Named member**, **Org-owned**, or **Org-shared**. **Green** observatories are reached through this organization; **gray** ones only through members' other access (their own observatory, another organization, or a named membership). Tick **Only observatories reached through this organization** to hide the gray ones. Click an observatory for its membership tree, or a member for their own access tree.

Organizations that this one owns are listed as **Owns: …** but aren't walked: owning an organization gives control of it, not membership, so their members aren't counted. Retired observatories are left out. The access tree opens for the organization's owners and members who can manage its members.

### Observation Analytics

The **Observation Analytics** card and pane, and the **System Analytics** page, are computed on the server and cover what you administer: the observatories you own or have `can_admin` on (including those owned by an organization you own), and the organizations you own or manage members of. The page says *"Showing the observatories and organizations you administer."*

| Figure | How it's counted |
|--------|------------------|
| **Total Observations** | Leaves out deleted and calibration observations; the card shows how many of each were not counted |
| **Completion Rate** | Completed runs (including completed series) ÷ runs that ended (completed, partially completed, failed, aborted). Canceled and expired observations aren't in it. |
| **Total Exposures**, shutter-open time, **Telescope Time** | Every run, including observations deleted afterwards |

The pane also shows a **Deleted** count: deleted observations aren't in the total or the completion rate, but the exposures they took are counted.

## Schedule Analytics

The admin Control Center's **Schedule Analytics** pane stacks tonight's schedule for several observatories on one shared time axis, so you can compare them at a glance. Each observatory gets a row showing its observations (colored by filter), its reservations and Direct Control windows, and a red line for the current time. A moon or sun icon shows whether the observatory respects dark time (tonight's twilight window) or bypasses it (a 12-hour window). Tick the observatories at the top of the pane to choose which rows appear, and click **Open in new tab** for the larger **Schedule Analytics — Expanded** page.

**Who sees what:** anyone who can open the admin Control Center sees **every observatory they can access** — directly, as owner, or through an organization. Observatories you can't administer are **read-only**:

- In the pane they are marked with an eye icon (*"View only — you can't change this observatory's schedule"*); on the expanded page they carry a **view only** chip.
- A note above the rows says which schedules are read-only (*"Read-only view: you can see these schedules but not change them."* when all of them are).
- Reservations still show their details on hover, but clicking one doesn't open the reservation editor, and fixed-time bars can't be dragged to new times.

Clicking an observation still opens its details page, where the usual permissions apply.

## Observatory Map

The Observatory Map is a live, geographic view of every observatory in the fleet, plotted on a Google map. It's available to **server administrators**.

### Opening the Map

Click the **map icon** (*"Open observatory map (new tab)"*) in the header of the **Observatories** card. The map opens in a new browser tab.

!!! note "Requires a Google Maps API Key"
    The map button only appears when the server has been configured with a Google Maps API key (`REACT_APP_GOOGLE_MAPS_API_KEY`, built into the web GUI). If no key is configured, the entry point is hidden. Server administrators set this up in Google Cloud Console (enable the Maps JavaScript API, restrict the key by referrer to your deployment domain) and rebuild the web GUI.

### What the Map Shows

- A **live marker for each observatory** at its registered location. The marker icon shows whether the observatory is **idle** (dome icon) or **actively observing** (telescope icon).
- The **marker border color** reflects heartbeat health: green (healthy, reported within ~5 min), orange (warning, 5–15 min — also shown for an observatory that has never reported or has no active session), red (critical, > 15 min), gray (a narrower "inactive" case — a known session but no heartbeat timestamp).
- Observatories at the **same coordinates** (multi-telescope sites) are spread into a small ring so each stays clickable; nearby markers **cluster** with a count at lower zoom.
- **Hovering** a marker shows the observatory name, owner, and — if observing — the current target and observer. **Clicking** a marker opens the active observation (if observing) or the observatory's detail card.
- A collapsible **legend** explains the icons and heartbeat colors. The map defaults to the **Terrain** view; use the map-type dropdown to switch.

The map refreshes automatically (every ~30 seconds and on live status events), so markers track fleet activity in near real time.

## Observatory History

The system automatically logs observatory lifecycle events:

| Event Type | Description |
|-----------|-------------|
| `plugin_connected` | Observatory plugin connected to server |
| `plugin_disconnected` | Observatory plugin disconnected |
| `system_info_changed` | System information updated (OS, hardware, NINA version) |
| `equipment_configuration_changed` | Equipment setup changed (camera, mount, filters) |
| `safety_status_changed` | Safety device status changed (safe/unsafe) |
| `organization_added` | Organization added as observatory member |
| `organization_removed` | Organization removed from observatory members |
| `organization_permissions_updated` | Organization member permissions changed |
| `subscription_assigned` / `subscription_changed` / `subscription_cancelled` | Subscription tier assigned, changed, or cancelled for the observatory |
| `master_frame_uploaded` / `master_archive_uploaded` | A master calibration frame (or an archive of them) was uploaded |
| `plugin_software_downloaded` | The plugin downloaded an update package from the server |
| `shutdown_commanded` | A [shutdown](#observatory-shutdown-and-resume) was commanded: mode, resume time, reason, and whether a server admin set it |
| `shutdown_cleared` | The shutdown was cleared: resumed by someone, or automatically when its timer ran out |
| `shutdown_reasserted` | A shutdown still in effect was sent again when the plugin reconnected |

View history from the observatory detail page under the **History** tab.

**Retention and privacy:**

- Observatory history is kept permanently; entries don't expire.
- People's names, user IDs, email addresses and IP addresses in history entries are shown only to the observatory's managers: the owner, members with `can_admin`, and server admins. Other members see the events without them. (Some older kinds of entry name a person in the description itself, for example "API key generated by …".)

## NINA Equipment Options

When connected, the NINA plugin reports detailed equipment configuration to the server. Administrators can view these settings on the observatory detail page:

- **Telescope**: Name, focal length, focal ratio
- **Camera**: Model, pixel size, sensor info
- **Mount**: Type, sync settings, settle time
- **Dome**: Type, sync enabled
- **Autofocus**: Enabled, step size, tolerance
- **Plate Solving**: Solver type, configuration

These are read-only in the web interface and reflect the actual NINA configuration at the observatory.

### Last Reported Status

When a device (mount, camera, weather, dome, or safety monitor) is disconnected, its equipment card offers a **Last Reported Status** button. Selecting it shows the last values the device sent while it was connected — position, temperature, and other readings — with the card tinted amber, a "Last reported" marker, and an "as of *time*" stamp so you can see how recent the snapshot is. These retained values are for reference only: safety checks and scheduling always use current live telemetry, never the snapshot.

## Autofocus Configuration

Observatory administrators can configure autofocus behavior that applies to all observations at the observatory. The configuration includes:

- **Plugin-managed vs external mode** — Choose whether the scheduler controls autofocus or you manage it through NINA's Advanced Sequencer
- **Initial autofocus** — One-shot autofocus at the start of each observation
- **Five trigger types** — Time-based, temperature-based, HFR-based, filter change, and after N exposures

Users can override these defaults on a per-observation basis when submitting observations.

For complete configuration details, examples, and troubleshooting, see the **[Autofocus Guide](AUTOFOCUS_GUIDE.md)**.

## Plugin Updates

Keeping the NINA plugin up to date ensures observatories have the latest features and bug fixes. The plugin includes a built-in update system that observatory administrators should be aware of.

### How Update Checks Work

The plugin automatically checks for new versions:

- **At startup** when NINA launches
- **Every 4 hours** while NINA is running
- **On WebSocket connection** when the plugin connects to the scheduler server

No action is required from the user for these checks — they happen silently in the background.

### Update Notifications

When a new version is available, a **green banner** appears at the top of the plugin settings page showing the available version. The banner includes a dropdown to select which version to install and an **Install** button.

### Installing Updates

1. Open the plugin settings page in NINA
2. Select the desired version from the dropdown (defaults to the latest)
3. Click **Install**
4. Restart NINA to complete the update

The plugin can install any available version, including older versions if a downgrade is needed.

### Required Updates

Server administrators can enforce a **minimum plugin version**. When a plugin is below the required version:

- A **red "UPDATE REQUIRED" banner** appears in the plugin settings
- The plugin **will not execute observations** until updated
- The banner shows which version is required

This ensures all observatories run a compatible plugin version and is typically used when a server update introduces breaking protocol changes.

### Manual Update Check

The **Check for Updates** button in plugin settings triggers an immediate check. This works even without an active WebSocket connection — it queries the server's REST API directly.

> **See also**: [Plugin Setup — Plugin Updates](PLUGIN_SETUP.md#plugin-updates) for the full installation walkthrough including first-time setup.

## Uncompressed Upload Warning

An observatory whose NINA is not set to Rice compression uploads plain `.fits` files. They upload more slowly and use about twice the storage, because the server keeps the original beside its own compressed copy. No frames are lost. To make such an observatory easy to spot, it gets an orange **Uncompressed uploads** badge.

### Where the Badge Appears

- On the observatory's row in the **Observatories** list
- At the top of the observatory's own page

Hover over the badge to see when the last uncompressed file arrived (in UTC) and the NINA settings that fix it. The steps are also in [Plugin Setup — Rice Compression](PLUGIN_SETUP.md#rice-compression-for-fits-files).

### How Long the Badge Stays

The badge is tied to the **most recent uncompressed file**, not to the files that come after it:

| Event | What happens to the badge |
|-------|---------------------------|
| An uncompressed file arrives | The badge appears within minutes |
| More uncompressed files arrive | The 48 hours start again from the latest one |
| NINA is switched to Rice compression | **Nothing changes yet.** Compressed files do not remove the badge |
| 48 hours pass with no uncompressed file | The badge disappears on its own |

So after you fix the setting, expect the badge to stay for up to **48 hours** after the last uncompressed file. This is normal and needs no action. The 48 hours are there so that an observatory which only observes on some nights keeps its warning between sessions.

!!! tip "Checking that the fix worked"
    Hover over the badge after the next night of observing. If the "last at" time has not moved, no uncompressed file has arrived since, and the badge will clear when the 48 hours are up. If the time has moved forward, NINA is still saving plain `.fits` files.

The time shown can be up to 10 minutes earlier than the very last uncompressed file, because the server notes at most one per observatory every 10 minutes.

### If the Site Wants Uncompressed Files

Some sites keep uncompressed files on purpose, for example for their own copies on the telescope computer. On the observatory's edit page, next to the **Log upload** switch, turn on **Uncompressed uploads are intentional**. The badge goes away at once and does not come back while the switch is on. The switch is saved immediately and does not restart NINA.

## Weather and Safety Monitoring

The system monitors safety device status from connected observatories:

- **Safe**: Observatory is operating normally and eligible for observations
- **Unsafe**: Observatory safety device reports unsafe conditions

When an observatory becomes unsafe:
- No new observations are dispatched
- Active observations may be suspended
- The event is logged in observatory history

Administrators can review safety events in the observatory history to diagnose weather-related issues.

## Weather History

The system supports continuous weather history collection for trend analysis and diagnostics.

### Enabling Weather History

Server administrators can enable weather history from **System Settings**:

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable Weather History** | Master toggle for continuous logging | Off |
| **Sampling Interval** | How often to capture weather snapshots | 60 seconds |
| **Retention Period** | How long to keep history data | 30 days |
| **Omit Observatories** | Exclude specific observatories from logging | None |

### What Gets Recorded

Each weather snapshot captures:
- Temperature, humidity, dew point, pressure
- Wind speed, direction, and gusts
- Cloud cover, sky temperature, rain rate
- Safety device status (safe/unsafe)
- Weather and safety device connection status

### Observatory Omit List

Administrators can exclude observatories from weather logging (e.g., observatories without weather stations or test installations). When adding or removing an observatory from the omit list, the system prompts for a reason and records the change in the observatory's history for auditing.

### Weather Snapshots on State Transitions

When an observatory enters a **weather hold**, a weather snapshot is automatically captured and included in the observatory history event. This provides a record of conditions at the time the hold was triggered.

## Custom Observatory Page

Observatory owners and admins can customize how their observatory detail page looks and what information is shown to different user roles. To access these settings, click the **Customize** button on the observatory detail page.

!!! note "Permissions"
    Only observatory owners, admin members, and server administrators can access page customization. Regular users see the page as configured by the owner/admin.

The customization dialog has seven tabs:

### Section Visibility

Control which sections of the observatory detail page are visible to each role. Every section has independent toggles for three roles:

| Role | Description |
|------|-------------|
| **Owner** | The observatory owner |
| **Admin** | Members with `can_admin` permission |
| **User** | All other members |

**Available sections:**

| Section | Default Visibility | Description |
|---------|-------------------|-------------|
| Alerts | All roles | Alert notifications |
| Location | All roles | Observatory location information |
| Current Observation | All roles | Currently executing observation |
| Latest Image | All roles | Most recent captured image |
| Compact Status | All roles | Condensed status overview |
| NINA Options | Owner and Admin only | NINA configuration options |
| System Status | All roles | System health and metrics |
| Observatory History | All roles | Event history log |
| Clear Sky Chart | All roles | Weather forecast chart |
| Navigation Buttons | All roles | Quick navigation links |
| Branding | All roles | Observatory description and logo |
| Live Feeds | All roles | Embedded live camera feed |
| Custom Links | All roles | Custom navigation links |
| Planetarium View | **Off (opt-in)** | Enables the observatory's [Planetarium](OVERVIEW.md#planetarium-view) sky-map tab for the selected roles (requires the observatory's location to be set) |

**Equipment visibility** can be controlled at the device level. Each equipment type has its own per-role toggles:

- Mount, Camera, Filter Wheel, Focuser, Rotator, Dome, Weather Station, Safety Monitor, Guider, Switch Hub, Flat Device

Use the **Select All** toggle to quickly show or hide all equipment for a given role.

Click **Reset to Defaults** to restore all visibility settings to their defaults.

### Section Order

Reorder the major sections on the observatory detail page using the up/down arrow buttons. The default order is:

1. Observatory Description (branding)
2. Compact Status
3. Equipment Status
4. System Status
5. Observatory History
6. Clear Sky Chart
7. Latest Image
8. Live Observatory Feed
9. Navigation Buttons

Click **Reset to Default Order** to restore the original ordering.

### Page Behavior

Configure how the page displays certain content.

| Setting | Description | Default |
|---------|-------------|---------|
| **Hide Disconnected Equipment** | Hide equipment cards for devices that are not connected. Configured per role (Owner, Admin, User). | Off for all roles |
| **Latest Image Preview Height** | Height of the latest captured image preview, in pixels. Range: 100–800px. | 200px |

### Branding

#### Logo

Upload an observatory logo that appears on your detail page.

| Setting | Details |
|---------|---------|
| **Supported formats** | JPEG, PNG, WebP, SVG |
| **Maximum file size** | 5 MB |
| **Display size** | Small (56px), Medium (80px), Large (120px), Extra Large (160px), Huge (200px) |
| **Link URL** | Optional — clicking the logo opens this URL in a new tab |

Use the **Remove Logo** button to delete the current logo. Clearing out the **Link URL** will remove the link associated with the logo.

#### Description

Add a rich-text description for your observatory using HTML. The description supports common HTML tags such as `<b>`, `<i>`, `<a>`, `<br>`, and `<img>`.

- Maximum length: 5,000 characters
- Switch between **Edit** and **Preview** modes to see how your description will render
- Use the **Validate HTML** button to check for issues like unclosed tags or missing attributes

### Clear Sky Chart

Link your observatory to a [Clear Dark Sky](https://www.cleardarksky.com/csk/) weather forecast chart.

| Field | Description |
|-------|-------------|
| **Chart Link URL** | The URL of your Clear Dark Sky forecast page (e.g., `https://www.cleardarksky.com/c/YourLocationkey.html`) |
| **Chart Image URL** | The URL of the forecast chart image (e.g., `https://www.cleardarksky.com/c/YourLocationcsk.gif`) |

!!! tip "Paste embed code directly"
    You can paste the full embed code from Clear Dark Sky and the URLs will be extracted automatically.

To find your chart: visit [cleardarksky.com](https://www.cleardarksky.com/csk/), search for the location closest to your observatory, and copy the link URL and image URL from the embed code provided.

### Live Feed

Embed a live camera feed, YouTube stream, or other embeddable content on your observatory detail page.

| Setting | Details |
|---------|---------|
| **Feed URL** | The embed URL (e.g., `https://www.youtube.com/embed/your-stream-id`). Displayed in an iframe. |
| **Feed Height** | Height of the embedded feed in pixels. Range: 100–2,000px. Default: 480px. |

A live preview of the feed is shown in the dialog after entering a URL.

## Pushover Configuration (Server Administrators)

To enable Pushover push notifications for your users, server administrators must configure the Pushover application token.

### Obtaining a Pushover App Token

1. Register an application at [pushover.net](https://pushover.net)
2. Copy the **API Token/Key** from your application dashboard

### Docker Compose Configuration

Add the token to the `nina-scheduler-api` service in your Docker Compose file:

```yaml
nina-scheduler-api:
  environment:
    - PUSHOVER_APP_TOKEN=${PUSHOVER_APP_TOKEN:-}
```

Add to your `.env.prod` file:

```
PUSHOVER_APP_TOKEN=<YOUR_PUSHOVER_APP_TOKEN>
```

### FITS Processor Configuration

The FITS processor service requires these environment variables for service-to-service communication:

| Variable | Description |
|----------|-------------|
| `SCHEDULER_API_URL` | URL of the scheduler API server |
| `INTERNAL_API_KEY` | Shared key for internal service authentication |
| `CONTAINER_NAME` | Name of the FITS processor container |

!!! note "Pushover is optional"
    Email notifications work without any Pushover configuration. If `PUSHOVER_APP_TOKEN` is not set, only email notifications will function and admins will receive a warning on server startup.

## System Notifications

The server sends automated notifications to administrators for important system events.

### Server Start Notification

When the server starts, all server admins receive a notification (email + Pushover) with:

- Server IP address
- Server version
- Start timestamp

### Pushover Not Configured Warning

If `PUSHOVER_APP_TOKEN` is not set, an email-only warning is sent to admins on startup indicating that Pushover notifications are unavailable.

### Missing Star Database Alert

If the FITS processor cannot find ASTAP star catalogs (`.290` or `.1476` files in `/usr/share/astap/data`), an error notification is sent to all server admins. The notification includes a download link to [hnsky.org](https://www.hnsky.org) for obtaining the catalogs.

!!! warning "Plate solving requires star catalogs"
    Without the ASTAP star catalogs, plate solving will fail for all uploaded FITS files.

### Controlling System Notifications

Admins can toggle the **System Events** category in their [Notification Preferences](NOTIFICATIONS.md#category-toggles-server-administrators) to control whether they receive these alerts.

## Announcements (MOTD)

Observatory owners and admins can post announcements (Message of the Day) to communicate important information to observatory members — planned downtime, power outages, maintenance windows, weather closures, or general notices.

### Creating an Announcement

1. Go to **Observatories** → Select your observatory
2. Click **New MOTD** on the observatory details page
3. Fill in the announcement details:

| Field | Description | Required |
|-------|-------------|----------|
| **Title** | Short headline for the announcement | Yes |
| **Message** | Full announcement text | Yes |
| **Severity** | `info`, `warning`, or `critical` — controls the alert banner color | Yes |
| **Expiration Date** | When the announcement automatically expires | Yes |
| **Delivery Type** | `message` (in-app only), `email` (email only), or `both` | Yes |

4. Click **Create**

The announcement appears as an alert banner on the observatory details page. Members must acknowledge the banner to dismiss it.

**Warning** and **Critical** announcements on an observatory — and on a project — must also be acknowledged by anyone booking an observation there, every time they book, even if they acknowledged it before. See [Creating Observations](CREATING_OBSERVATIONS.md).

!!! note "Creator Auto-Acknowledge"
    The announcement creator is automatically marked as acknowledged and will not see their own announcement banner.

### Email Delivery

When delivery type is set to `email` or `both`, the announcement is sent via email to all observatory members (including organization members with indirect access). Email recipients are automatically marked as acknowledged. The reply-to address is set to the creator's email.

### Severity Levels

| Severity | Use For | Display |
|----------|---------|---------|
| **Info** | General notices, minor updates | Blue banner |
| **Warning** | Upcoming maintenance, potential issues | Yellow/orange banner |
| **Critical** | Immediate outages, safety issues, urgent notices | Red banner |

### Acknowledgment Tracking

Each announcement tracks which recipients have acknowledged it:

- Click the **eye icon** on an announcement to view the recipients list with their acknowledgment status
- Recipients are listed with status filter and sortable columns
- The announcement status automatically transitions:
    - **Active** — created, pending acknowledgments
    - **Acknowledged** — all targeted recipients have acknowledged
    - **Expired** — past expiration date without full acknowledgment

### Cancelling an Announcement

To cancel an active announcement:

1. Click the **cancel icon** on the announcement
2. Enter a reason for cancellation (required)
3. Confirm the cancellation

Cancelled announcements store the cancellation reason, who cancelled it, and when. The recipients view shows cancellation details for cancelled announcements.

### Viewing Announcement History

Observatory owners and admins can view all past announcements (active, acknowledged, expired, and cancelled) from the observatory announcements management table.

## New Observatory Registration

When an observatory registers via the NINA plugin:

1. The plugin sends registration details to the server
2. An observatory record is created automatically
3. The plugin gets a temporary API key, valid for 14 days. The permanent key you generate is collected by the plugin automatically; the temporary key works until then
4. The observatory appears in the **Observatories** list

Administrators can view new observatories in the observatory list and configure their settings, add members, or remove them if needed.

See [Observatory Registration](OBSERVATORY_REGISTRATION.md) for details on the plugin registration process.

---

*See also: [Organizations](ORGANIZATIONS.md) | [Observatory Registration](OBSERVATORY_REGISTRATION.md)*
