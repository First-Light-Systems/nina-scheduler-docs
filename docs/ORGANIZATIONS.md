# Organizations

**Document Version**: 1.8 | **Last Updated**: December 2026

Organizations allow groups of users to share observatories and collaborate on observations. Users can belong to multiple organizations, each with its own set of permissions.

## Overview

Organizations provide:

- **Shared Observatories**: Organization-owned observatories can be accessed by all members
- **Multi-Membership**: Users can belong to multiple organizations simultaneously
- **Permission-Based Access**: Granular control over what members can do
- **Flexible Ownership**: An organization is owned either by a person or by another organization. Ownership gives control, not nesting (see [Transferring Ownership](#transferring-ownership) and [Nesting Organizations](#nesting-organizations))

## Organization Types

When creating an organization, you can specify its type:

| Type | Description |
|------|-------------|
| University | Academic institution with astronomy programs |
| College | Smaller academic institution |
| High School | Secondary education institution |
| Research Institute | Dedicated research organization |
| Observatory | Observatory organization |
| Company | Commercial astronomy business |
| Nonprofit | Amateur astronomy clubs, outreach organizations |
| Department | A department within a larger institution |
| Team | A working group or team |
| Course | An academic course or class |
| Sponsored | An organization whose usage is sponsored or underwritten (shown with a distinct chip) |
| Virtual Telescope Network | A network of observatories shared with it by their owners (see [Virtual Telescope Networks](#virtual-telescope-networks)) |
| Other | Any other type of organization |

## Organization Permissions

Members can be granted specific permissions within an organization:

| Permission | Description |
|------------|-------------|
| `can_manage_members` | Add/remove users and change their permissions |
| `can_manage_observatories` | Create, configure, and delete organization observatories |
| `can_manage_projects` | Create and manage organization projects |
| `can_manage_billing` | Manage organization billing and subscription settings |
| `can_manage_storage` | Configure organization external storage destinations |

!!! note "Owner Permissions"
    The organization owner automatically has all permissions and cannot be removed. Ownership can be transferred to another member or to another organization (see [Transferring Ownership](#transferring-ownership)).

### Plans and Billing

A member with `can_manage_billing` can choose the subscription plan for their organization (an observatory's admins can likewise choose its plan). Overrides to a plan's limits, changes to a subscription's status or expiry date, and any change to a suspended subscription are made only by a server administrator — ask your server administrator if you need one.

## Creating an Organization

1. Log in to the Asterism web interface
2. Navigate to **Organizations** in the main menu
3. Click **Create Organization**
4. Fill in the organization details:
    - **Name**: Full organization name (e.g., "Springfield Astronomy Club")
    - **Short Name**: Abbreviated identifier (e.g., "SAC") - must be unique
    - **Type**: Select the organization type
    - **Description**: Optional description
    - **Contact Email**: Primary contact email
5. Click **Create**

You automatically become the owner of organizations you create.

## Managing Members

### Adding Members

If you have `can_manage_members` permission:

1. Go to **Organizations** → Select your organization
2. Click **Members** tab
3. Click **Add Member**
4. Search for the user by email
5. Set their permissions using the checkboxes
6. Click **Add**

### Updating Member Permissions

1. Go to **Organizations** → Select your organization
2. Click **Members** tab
3. Find the member and click **Edit**
4. Adjust permissions as needed
5. Click **Save**

### Removing Members

1. Go to **Organizations** → Select your organization
2. Click **Members** tab
3. Find the member and click **Remove**
4. Confirm the removal

!!! warning "Cannot Remove Owner"
    The organization owner cannot be removed. To change owners, use **Transfer Ownership** instead.

### Emailing Members

The email dialogs for an organization, observatory or project send only to registered people you manage, or to yourself:

- members of an organization you own or administer, **including members of every sub-organization below it and of every organization it owns**;
- members and the owner of a project you manage;
- members of an observatory you administer.

Sharing a project or observatory with an organization does **not** let you email that organization's members — a share gives them access, not you authority over them.

The dialog lists the group's direct members; you can add other people you manage (for example, members of a sub-organization) in **CC**. Addresses outside the people you manage are not accepted: if any address isn't permitted, **nothing is sent** and the error lists the addresses to remove. Replies go to your own email address.

### Viewing Members' Observations

Organization owners and admins (members with `can_manage_members`) can view the observations submitted by members of their organization **and of every sub-organization below it or organization it owns** — but not the other way round: a sub-organization's admin does not see the parent organization's members. Project owners and admins can likewise view every observation under their project.

On **My Observations**, switch on **Everyone I manage** to list them alongside your own (the page title becomes "Observations I Manage"). The [Asterism Assistant](ASTERISM_ASSISTANT.md) can answer questions about the same observations.

### Member Relationship

Alongside permissions, each member can be assigned a **Relationship to Organization** describing their role. The available relationships depend on the organization type — for example Administrator / Faculty / Instructor / TA / Student for schools and courses, Researcher / Docent / Staff for observatories, or Lead / Member for teams — plus a universal **Other**. The relationship is optional, is shown in the Members table, and can be edited inline by anyone with `can_manage_members`.

## Organization Observatories

Organizations can own observatories that are shared among all members with appropriate permissions.

### Creating an Organization Observatory

If you have `can_manage_observatories` permission:

1. Go to **Observatories** → **Create Observatory**
2. Select **Organization** as the owner type
3. Choose your organization from the dropdown
4. Complete the observatory setup

### Observatory Member Permissions

Members of an organization observatory have separate permissions that control what they can do at the observatory level:

| Permission | Description |
|------------|-------------|
| `can_view` | View observatory status and observation queue |
| `can_observe` | Create and manage their own observations |
| `can_operate` | Manage the queue and all observations |
| `can_admin` | Configure observatory settings and manage members |

See [Observatory Registration](OBSERVATORY_REGISTRATION.md) for more details.

### Organization as Observatory Member

In addition to owning observatories, organizations can be added as **members** of any observatory. This allows observatory administrators to grant access to an entire organization at once, rather than adding members individually.

When an organization is added as an observatory member, each member's inherited permissions are derived from their organization role **but capped by the permissions the organization itself was granted on that observatory**. A member never receives more access than the organization's own observatory-membership grant holds — for example, if the organization is granted only `can_view` + `can_observe`, even an organization owner inherits at most `can_view` + `can_observe` on that observatory.

| Organization Role | Inherited Observatory Permissions |
|-------------------|-----------------------------------|
| **Owner** | Highest level the organization holds (up to `can_admin` + `can_operate`) |
| **Admin** (has `can_manage_members` or `can_manage_observatories`) | Up to the organization's granted level (`can_admin` + `can_operate`) |
| **Regular Member** | Up to the organization's granted level (typically `can_view` + `can_observe`) |

In all cases, the inherited permissions are limited to what the organization was granted on the observatory — the role above describes the *intended* level, which is then clamped to the organization's edge.

Key behaviors:

- When observatory ownership is transferred to an organization, that organization is automatically added as a member with full permissions
- The owning organization **cannot be removed** from the observatory's member list
- Adding or removing users from the organization automatically updates their observatory access
- Organization membership changes are logged in the observatory's history

See [Observatory Administration — Organization Members](OBSERVATORY_ADMINISTRATION.md#organization-members) for step-by-step management instructions.

## Organization as a Project Member

Just as an organization can be a member of an observatory, an organization can be granted access to a **project**. From the project's Members page, **Add Organization** shares the project with all of that organization's members at once, each capped by the permissions the organization is granted. This is the quickest way to give a whole team access without adding people individually.

Owning an organization does **not** share access with it: an organization owned by another one is not its sub-organization, and its members inherit nothing from the owner. Only [nesting](#nesting-organizations) passes access between organizations. (See [What ownership by an organization gives](#what-ownership-by-an-organization-gives).)

See the [Collaboration Guide](COLLABORATION.md) for how these grants combine with a user's other access.

## External Storage

Organizations can configure shared external storage destinations (Dropbox, Google Drive, Google Cloud Storage) that are available to all members when creating observations. This is managed from the organization's edit dialog under the **External Storage** tab.

An organization admin can switch on **Selected by default for new observations** for an organization destination. It then starts out checked whenever a member creates an observation, and the member can uncheck it. This affects the form only — editing an existing observation doesn't change its destinations.

For setup instructions and configuration details, see the **[External Storage Guide](EXTERNAL_STORAGE.md)**.

## Transferring Ownership

**Transfer Ownership** is in the organization's **Manage Members** view, shown to anyone who can manage its members. The dialog offers two choices:

| Choice | New owner | Who can transfer |
|--------|-----------|------------------|
| **To a person** | A current member of the organization | The current owner, or an admin of the organization that owns it or of its parent organization |
| **To an organization** | Any other organization | Someone with authority over **both** organizations: the current owner (or an admin of the owning or parent organization), who also manages members of the new owner organization |

1. Click **Transfer Ownership**
2. Choose **To a person** or **To an organization**
3. Select the new owner
4. Click **Transfer Ownership** and confirm

The previous owner stays a member of the organization. An organization cannot own itself, and a transfer that would create an ownership loop (the organization already owns the new owner, directly or further up) is refused. An organization owned by another organization can be handed back to a person the same way.

!!! danger "Ownership Transfer is Permanent"
    Once transferred, you will lose owner privileges unless the new owner grants them back to you.

### What ownership by an organization gives

Ownership confers **control**, not nesting:

- The owning organization's **owner** has full control of the owned organization, and its **admins** have their management permissions there (members, observatories, projects, billing, storage).
- The owning organization's **plain members get nothing** in the owned organization.
- The owned organization does **not** become a sub-organization: its members don't count as the owner's members and don't inherit the owner's access. To share access, nest it explicitly (see [Nesting Organizations](#nesting-organizations)).

Owner columns show organization-owned organizations as "*Name* (org)".

## Nesting Organizations

Organizations can be nested into a hierarchy — a parent organization with sub-organizations beneath it — which is how larger institutions model departments, courses, or partner groups.

### Adding a sub-organization

In an organization's **Manage Members** view, the **Member Organizations** section lists its sub-organizations. **Add Organization** attaches an existing organization beneath this one, and you choose which management permissions its members inherit here. Cycles and duplicates are refused.

Because a sub-organization's members count as members of the parent — the parent's admins can then see their observations and email them — you need authority over **both** organizations: you must manage the parent, and also **manage or own the organization you're adding** (or it must already sit inside a hierarchy you run, for example adding one of your departments under a second parent you manage). You can't attach an organization you don't run, even beneath one you own.

### Moving an organization under a parent

From an organization's **Manage Members** view, **Move Under Organization** nests that organization beneath a parent, detaching it from any current parent. You choose which parent-level management permissions its members inherit, and can optionally check **Make the parent organization the owner**, which transfers ownership to the parent org and demotes the current owner to a regular member. A nested organization **inherits the parent's subscription tier**, and cycles are prevented.

To move an organization you must manage the **new parent** and also **manage or own the organization being moved** (or already manage every hierarchy it currently sits in — for example, a university admin rearranging its own departments). An organization with no parent can only be moved by its own managers or owner.

Checking **Make the parent organization the owner** both nests the organization and makes the parent its owner, so there is no single owning person and the parent's managers control it (see [What ownership by an organization gives](#what-ownership-by-an-organization-gives)).

### Viewing the hierarchy

In the admin Control Center's Organizations pane, organizations display as a tree: top-level organizations expand to reveal their sub-organizations, and a **Show member orgs** switch (off by default) expands or collapses the whole tree at once. To see who can reach an organization and how, open its **membership tree** (see [Observatory Administration — Membership Trees](OBSERVATORY_ADMINISTRATION.md#membership-trees)).

## Virtual Telescope Networks

A **Virtual Telescope Network** is an organization type for a network of observatories run by different owners. Owners share their observatories with the network by adding it as an [observatory member](#organization-as-observatory-member); the network's members then reach those observatories.

A network **owns nothing**: it cannot own observatories, projects or organizations, and projects cannot be shared with it. It can be a member only of an observatory or of another network, not of an ordinary organization. When one network is a member of another, observatory access flows down only. An existing organization can be changed to a network only if none of this is already true of it.

What network members see:

- **Organization picker at login** — anyone who belongs to more than one organization chooses which one to log in under (**Choose an organization**). **Make this my default organization**, or **Default Organization** in your Profile, preselects it.
- **Network world map** — logging in under a network, or under an organization that belongs to one, opens a world map of the network's observatories, titled "*network* powered by Asterism". Click an observatory to open its Operations view. The header has **Schedule Observation**, **Schedule Real-time**, and **My Projects**, **My Observations**, **My Files** and **My Activities**. A side panel lists the network and the owners of other observatories you can access (your own as **Mine**); tick or untick them to change what the map shows, or use **Reset to defaults**. A member of several networks clicks the network name to switch. **Virtual Telescope Network** can also be chosen as your Default View.
- **Grouped observatory pickers** — in Operations View, Schedule Observation and Schedule Real-time, observatories are grouped by network and by organizations that own two or more observatories. An observatory appears under every network it belongs to, and each group expands or collapses.

## Announcements

Organization owners and admins can send announcements to all organization members. Click the **announcement button** on the Organization Management page to create an announcement with a title, message, severity level, and optional expiration date.

Announcements support email delivery and require member acknowledgment. Organization members with indirect access to observatories or projects through the organization will also receive relevant announcements.

For full details on announcement features (severity levels, acknowledgment tracking, cancellation, status lifecycle), see [Observatory Administration — Announcements](OBSERVATORY_ADMINISTRATION.md#announcements-motd).

## Multi-Organization Membership

Users can belong to multiple organizations simultaneously. This is useful for:

- **Consultants** working with multiple astronomy groups
- **Researchers** collaborating across institutions
- **Educators** supporting multiple schools or clubs

Each organization membership has its own set of permissions, allowing different levels of access in different organizations.

---

*See also: [Collaboration Guide](COLLABORATION.md) | [Getting Started](GETTING_STARTED.md) | [Observatory Registration](OBSERVATORY_REGISTRATION.md)*
