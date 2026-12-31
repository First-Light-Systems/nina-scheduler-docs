# Observatory Registration and API Key Management

**Document Version**: 1.6 | **Last Updated**: December 2026

> **What's New in v1.6** (plugin 5.9.0.12):
> - The contact's **First name** and **Last name** are two fields, both required to register
>
> **What's New in v1.5** (December 2026, plugin 5.9.0.11):
> - **Register Observatory** button: register from the plugin options page, without a sequence
> - **Test Connection** and **Validate Key**, with the reason when a key is refused
> - The API key is hidden, and a new key is entered in its own window
>
> **What's New in v1.3** (March 2026):
> - API fingerprint reset for hardware changes (admin feature)
>
> **What's New in v1.2** (February 2026):
> - Observatory History events (online/offline, equipment changes)
> - Registration management for server administrators and organization owners/observatory admins

This guide explains how observatories register with the Asterism server and how API keys work.

## Overview

The Asterism server uses a secure registration process to:
- **Identify observatories** using hardware fingerprints
- **Authenticate connections** using API keys
- **Protect the system** from unauthorized access

## Registration Scenarios

### Scenario 1: New Observatory (First-Time Registration)

If your observatory has never connected to the Asterism server:

1. **Fill in the plugin settings** in NINA under **Options > Plugins > Asterism** (see [Plugin Setup](PLUGIN_SETUP.md#server-configuration)):
    - **Server**: the host name, or leave it blank for the default server
    - **ID/Code**, **Name**, and the contact's **First name**, **Last name** and **Email** (all required)
    - Your latitude and longitude, in NINA's own options

2. **Click Test Connection** to check that this PC can reach the server

3. **Click Register Observatory**
    - A summary shows the values that will be registered: name, code, description, site, contact, location, time zone, and the operations, log upload and center after drift settings
    - Check them, then confirm. If something is wrong, cancel, correct it, and click **Register Observatory** again. Nothing is sent until you confirm
    - No sequence is needed

4. **The observatory connects with a temporary key**
    - The plugin sends the hardware fingerprint and the values you confirmed
    - The server returns a temporary key, valid for 14 days, which the plugin saves
    - Your registration appears in the admin panel, waiting for approval

5. **Receive the permanent key automatically**
    - An administrator approves the observatory and generates its permanent key
    - Leave NINA running and the key arrives by itself. If NINA is closed, the plugin collects it the next time it connects
    - The temporary key keeps working until the permanent one has been collected

6. **Start observing**
    - Plugin status changes to "Ready"
    - Your observatory now receives observation assignments

---

### Scenario 2: Existing Observatory (Have API Key)

If you already have an API key (provided by administrator or from previous setup):

1. **Enter the settings**: **Server** and the observatory information

2. **Enter the key**
    - Click **API Key**, then **Enter API Key**, and paste the key you were given
    - The plugin tests it before saving it. A key the server refuses is not saved, and any saved key stays unchanged
    - You are asked before a saved key is replaced
    - No approval wait required

3. **Start observing**
    - Plugin shows "Ready" status
    - Observations begin when available

---

### Scenario 3: API Key Update or Refresh

API keys may be updated by administrators for security rotation:

1. **Automatic update**
    - When administrators generate a new key, it's sent to your plugin
    - Plugin automatically saves and uses the new key
    - No action required from you

2. **If the plugin missed the update**
    - Click **Validate Key**. If the saved key is refused and a new one is waiting on the server, the plugin collects and saves it
    - This also works when the observatory has no working key: the server recognizes the PC by its hardware fingerprint

3. **Manual update**
    - If an administrator sends you a key, click **API Key**, then **Enter API Key**
    - The plugin reconnects with the new key. If an observation is running, it reconnects when that ends

---

## What Registration Creates for You

When your observatory registers, the system automatically creates a **Personal project** so you have somewhere to schedule observations right away — you don't have to create one first. It's named after your observatory (with a project code ending in `-PROJECT`) and you're set as its owner; rename or reconfigure it at any time (see the [Projects Guide](PROJECTS_GUIDE.md)). This is automatic, and if the project can't be created for any reason your registration still succeeds.

---

## Hardware Fingerprint

### What It Is

A hardware fingerprint is a unique identifier for your observatory computer, generated from:
- Windows Machine GUID
- Network adapter MAC address
- Computer name
- CPU identifier
- Other hardware characteristics

These values are combined and hashed using SHA256 to create a fingerprint like:
```
sha256:a1b2c3d4e5f6...
```

### Why It Matters

The hardware fingerprint:
- **Identifies your specific computer** to the server
- **Prevents spoofing** - others can't impersonate your observatory
- **Enables automatic reconnection** - server recognizes your system

### Privacy Protection

**No actual hardware information is transmitted.** The fingerprint is a one-way hash:
- Server only sees the hash value
- Cannot be reversed to reveal your hardware details
- Does not contain personal information

### If Your Hardware Changes

Significant hardware changes (new motherboard, different computer, Windows reinstall, VM recreation) will generate a new fingerprint.

**What happens:**
1. Plugin generates a new fingerprint on startup
2. Server detects a mismatch with the stored fingerprint
3. The connection is rejected. **Validate Key** shows that this PC does not match the one on record

**How to resolve:**
1. Contact a **server administrator** and let them know your hardware changed
2. The server admin resets your fingerprint from the admin interface (see [Fingerprint Reset](#fingerprint-reset) below)
3. Your plugin automatically re-enrolls the new fingerprint on the next connection attempt
4. No re-registration or new API key is needed — your existing key continues to work

**To minimize downtime:**
- Contact a **server administrator** *before* major hardware changes so they can reset the fingerprint as soon as you're ready to reconnect

### Fingerprint Reset

When an observatory's hardware changes, a **server administrator** can reset the stored fingerprint so the plugin can re-enroll with its new hardware identity. Observatory admins cannot perform this action.

**What the reset does:**
- Clears the stored fingerprint from the server
- The next plugin connection automatically enrolls the new fingerprint
- The observatory's API key, settings, and history are preserved
- A security audit event is logged for the reset

**How it works (server admins only):**
1. Navigate to **Observatory Management** in the admin interface
2. Find the affected observatory in the list
3. Click the **fingerprint icon** (orange) in the action buttons
4. Confirm the reset in the dialog
5. Notify the observatory operator that they can reconnect

After reset, the plugin's next connection will be accepted and the new fingerprint enrolled automatically. No restart or reconfiguration is needed on the plugin side.

---

## API Key Types

### Extended API Key (Standard)

- **Duration**: 12 months
- **Use case**: Normal operation for approved observatories
- **Expiry**: Enforced at validation time — expired keys are rejected. Contact an administrator for a new key before expiry.

### Temporary API Key

- **Duration**: 14 days
- **Use case**: Initial registration, testing
- **Upgrade**: Replaced by an extended (permanent) key after approval. The temporary key works until its replacement has been collected or used

### Legacy API Key (Deprecated)

- **Status**: Automatically migrated to extended format
- **Action**: None required - migration is automatic

---

## Registration Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    NEW OBSERVATORY REGISTRATION                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Plugin                          Server                  Admin  │
│    │                               │                       │    │
│    │  1. Registration Request      │                       │    │
│    │  (fingerprint + info)         │                       │    │
│    ├──────────────────────────────>│                       │    │
│    │                               │                       │    │
│    │                               │  2. Creates pending   │    │
│    │                               │     registration      │    │
│    │                               │                       │    │
│    │                               │  3. Notifies admin    │    │
│    │                               ├──────────────────────>│    │
│    │                               │                       │    │
│    │                               │  4. Admin reviews     │    │
│    │                               │     and approves      │    │
│    │                               │<──────────────────────┤    │
│    │                               │                       │    │
│    │  5. Permanent key available   │                       │    │
│    │<──────────────────────────────┤                       │    │
│    │                               │                       │    │
│    │  6. Authenticated             │                       │    │
│    │     Connection Ready          │                       │    │
│    │                               │                       │    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting Registration

### "Configuration Required" Error

**Problem**: Plugin shows configuration error instead of connecting.

**Solution**: Check all required fields are filled:
- [ ] Server is a valid host name, or blank for the default server
- [ ] Observatory ID/Code (3-20 characters, letters/numbers/dashes/underscores)
- [ ] Observatory Name
- [ ] Contact first name and last name (both, up to 50 characters each)
- [ ] Contact email (valid format)

### "Contact first name is required" or "Contact last name is required"

**Problem**: The observatory is not registered, because the contact's first or last name is missing.

**Solution**: Fill in both **First name** and **Last name** on the plugin options page and register again. If the page has no such fields, the plugin is older than 5.9.0.12: [update it](PLUGIN_SETUP.md) first.

### "Fingerprint Mismatch" Error

**Problem**: The server refuses the connection because a different PC is on record for the observatory. **Validate Key** shows this at the **Hardware fingerprint** step.

**Causes**:
- Hardware was changed (new computer, motherboard)
- Virtual machine was recreated
- Windows was reinstalled
- A different computer is attempting to use the observatory's API key

**Solution**:
1. Contact a **server administrator**
2. Server admin clicks **Reset Hardware Fingerprint** in Observatory Management
3. Click **Validate Key**, or restart NINA — the new fingerprint enrolls when the plugin connects
4. Your API key and all observatory settings are preserved

### "API Key Invalid" Error

**Problem**: Server rejects your API key.

**Solution**: Click **Validate Key** on the plugin options page. It collects a new key if one is waiting; if not, it says why the key is refused:

| Reason | What to do |
|--------|------------|
| **The server does not know this API key** | Check that **Server** is the right one, then ask an administrator for a new key |
| **The API key has expired** | Ask an administrator for a new key |
| **The API key was replaced or revoked** | Ask an administrator for a new key |
| **This PC does not match the one on record** | Ask a server administrator to [reset the hardware fingerprint](#fingerprint-reset) |

After an administrator generates a new key, click **Validate Key** again to collect it, or enter it under **API Key**.

### Registration Pending Too Long

**Problem**: You've been waiting for approval and nothing happens.

**Solution**:
1. Contact your administrator directly
2. Provide your:
    - Observatory ID/Code
    - Contact email used
    - Approximate registration time

### No Observations After Registration

**Problem**: Registered and connected, but no observations assigned.

**Check**:
- [ ] **Enable Operations** is ON in plugin settings
- [ ] Queue has observations for your location
- [ ] Your observatory has appropriate equipment capabilities

---

## Observatory History and Events

Once registered, your observatory's lifecycle events are automatically logged:

- **Online/Offline transitions**: When your plugin connects or disconnects
- **Equipment configuration changes**: When your NINA equipment setup changes (camera, mount, filters)
- **System info changes**: When your computer's hardware or OS information changes

This history is visible to administrators and helps diagnose connectivity or configuration issues.

---

## For Administrators

Key admin tasks:
- Viewing pending registrations
- Approving/rejecting observatories
- Generating and managing API keys
- **Resetting hardware fingerprints** when observatory hardware changes
- Revoking access when needed

### Resetting a Hardware Fingerprint

**Server admin only.** When an observatory operator reports a hardware change or fingerprint mismatch error:

1. Go to **Observatory Management** in the admin interface
2. Locate the observatory in the list
3. Click the **fingerprint icon** (orange button) in the observatory's action column
4. Confirm the reset when prompted
5. A success notification confirms: *"Hardware fingerprint reset. Plugin can now reconnect."*

The reset:
- Clears the stored fingerprint (the next plugin connection auto-enrolls the new one)
- Preserves the observatory's API key, configuration, and observation history
- Logs a `fingerprint_reset` security event in the observatory's history with your admin email

**Who can manage registrations**:
- A **server administrator** can approve registrations for any organization and reset hardware fingerprints
- Organization-admin authority comes from owning the organization or holding observatory admin permission (it is not a separate role); with that authority you can approve registrations for observatories in your organization

---

## Next Steps

- **Setup complete?** See [Getting Started](GETTING_STARTED.md) for first observation
- **Problems?** See [Troubleshooting](TROUBLESHOOTING.md)
- **Questions about scheduling?** See [Scheduler Features](SCHEDULER_FEATURES.md)
