# Observation Files

**Document Version**: 1.6 | **Last Updated**: December 2026

This guide explains how to view, browse, and download observation files (FITS images) from Asterism.

## Overview

The Observation Files page provides access to all files captured during an observation. You can view metadata, preview images, and download files individually or in bulk.

---

## Accessing Observation Files

There are two ways to reach the Observation Files page:

**Via Projects (Recommended)**:
1. Navigate to **Projects** from the main menu
2. Expand your project to see targets and observations
3. Look for the **folder icon** in the Files column
4. Click the folder icon to open the Observation Files page

**Via Observation Details**:
1. Navigate to **My Observations** or find the observation in **Projects**
2. Click on a **completed** observation to view its details
3. Click the **View Files** button
4. The Observation Files page opens showing all captured files

---

## File Grid

Files are displayed in a grid view showing:

- **Thumbnail preview** of each captured image
- **Filename** and capture timestamp
- **Filter** used for the exposure
- **Exposure time** in seconds
- **File size**
- **Calibration status chip** — **Cal**, **Cal Ready**, **Cal · stale**, or **No Cal** (see [Calibration Status](CALIBRATION_GUIDE.md#calibration-status-in-the-file-browser))
- **External storage delivery chip** — whether the file reached your external storage, for observations that use it (see [Delivery chips](EXTERNAL_STORAGE.md#delivery-chips-on-files))

A frame's **star list** (`.star` file), when it has one, is listed beside it. Click **View star list** to read it in the browser; see [Star Lists](FILE_BROWSER.md#star-lists).

### Frames Still Uploading

An observation's frames are captured at the observatory and uploaded afterwards, so an observation can show as completed before all its frames have arrived. When that is the case, the observation page shows a notice saying how many frames this run captured, how many have been received, and where the rest are: waiting to upload at the observatory, held there after a failed upload (and retried automatically), or still being processed. It disappears once everything has arrived. See [Troubleshooting](TROUBLESHOOTING.md#frames-still-uploading-on-an-observation) for what each notice means.

### "Uploads paced"

During busy periods the server paces how quickly each observatory's frames are taken in, so processing stays fair across observatories. While that is happening for your observatory, the Observation Files page shows a notice:

> Some frames may still be uploading. This observatory's uploads are being paced so the processing pipeline stays fair across observatories — your frames are safe on the observatory and will appear here as they finish.

The observatory itself shows an **Uploads paced** chip in observatory lists and on its detail page. This is **not an error** — nothing is lost. The frames are held safely at the observatory and finish uploading on their own; just check back later.

---

## FITS Metadata Display

Click on any file to open the metadata dialog, which displays:

### Image Information
- **Dimensions** (width x height in pixels)
- **Bit depth** and data type
- **Filter** and exposure time
- **Binning** mode

### Coordinates
- **RA/Dec** in both sexagesimal (HH:MM:SS / DD:MM:SS) and decimal formats
- **Object name** from FITS header
- **Epoch** (typically J2000)

### Show on Sky

When you open a **solved** image's details from the observation detail page (or the floating detail window), a **Show on sky** button appears — but only if the image has a recorded sky footprint (a plate-solved frame with an ObsCore `s_region`). Clicking it opens an interactive **Aladin Lite** sky view in a new browser tab, centered and zoomed on your field, with the image footprint outlined over a Digitized Sky Survey background. You can click the sky to identify objects via SIMBAD and toggle catalogs such as Gaia DR3 from the layers control — a quick way to confirm exactly where a frame landed without downloading it.

### Quality Metrics

The file detail view and the per-file quality dialog show the metrics present on each file, most-relevant first. Older frames processed before a given metric existed simply show fewer rows.

- **FWHM** — star sharpness, in arcseconds and pixels
- **Limiting magnitude (5σ)** — faintest star reliably detected (supported photometric filters only — see [below](#limiting-magnitude-and-photometric-zero-point))
- **Stars detected**
- **Signal-to-noise** — labelled **(photometric)** or **(peak)** depending on how it was measured (see below)
- **Zero-point (MAGZERO)** — photometric calibration constant (supported photometric filters only)
- **Background** — sky level ± noise RMS
- **Min / Max (ADU)** — a saturation/clipping indicator

### Embedded Quality Headers

When quality analysis runs on a **light frame**, the server writes the measured metrics into that frame's FITS header, so the file you download carries them. Calibration frames (darks, flats, bias) are not quality-analyzed and get no quality keywords. A keyword is written only when it has a value — for example, a frame with no detected stars has no `FWHM`, and a narrowband frame has no `MAGZERO` or `LIMMAG`.

| FITS Keyword | Description |
|-------------|-------------|
| `FWHM` | Median FWHM in pixels |
| `FWHMARC` | Median FWHM in arcseconds |
| `NSTARS` | Number of stars detected |
| `NSTARSM` | Number of stars measured for FWHM |
| `IMGSNR` | Median star signal-to-noise ratio |
| `IMGMEAN` | Image mean value (ADU) |
| `IMGMED` | Image median value (ADU) |
| `IMGSTD` | Image standard deviation (ADU) |
| `IMGMIN` | Image minimum value (ADU) |
| `IMGMAX` | Image maximum value (ADU) |
| `BGLEVEL` | Background level (ADU) |
| `BGNOISE` | Background noise RMS (ADU) |
| `PXSCALE` | Pixel scale (arcsec/pixel) |
| `MAGZERO` | Photometric zero-point (mag) — [supported photometric filters](#limiting-magnitude-and-photometric-zero-point) only |
| `LIMMAG` | 5σ limiting magnitude (mag) — supported photometric filters only |

These headers allow you to assess image quality directly in any FITS viewer without needing the web interface.

!!! note "Quality analysis can be turned off"
    Your server administrator can switch quality analysis off server-wide (for example, to keep processing fast under heavy load). Frames processed while it is off have no quality metrics and no quality keywords.

### Understanding Quality Metrics

Quality analysis runs automatically as part of server-side processing. It is ordered after plate solving in the pipeline but does not depend on plate solving succeeding — quality metrics are measured whether or not plate solving works. If quality analysis encounters an error, the file is still saved — quality analysis is non-fatal and never blocks processing.

Here's what each metric tells you and how to interpret it:

#### FWHM (Full Width at Half Maximum)

FWHM measures star sharpness — how spread out the star profiles are. Reported in both **pixels** and **arcseconds**.

| FWHM (arcsec) | Interpretation |
|----------------|---------------|
| < 2.0" | Excellent seeing, sharp stars |
| 2.0" – 3.5" | Good conditions, typical for most sites |
| 3.5" – 5.0" | Mediocre seeing, consider reviewing focus and conditions |
| > 5.0" | Poor seeing or focus problem — check autofocus logs |

!!! tip
    FWHM in pixels depends on your pixel scale. A 2.0" FWHM at 1.0 arcsec/pixel is 2 pixels, but at 0.5 arcsec/pixel it's 4 pixels. Arcsecond values are more comparable across different equipment.

#### SNR (Signal-to-Noise Ratio)

SNR is an overall image quality indicator. Higher values mean the signal (your target) is stronger relative to background noise. These values are for **individual frames** — stacking N frames improves SNR by a factor of sqrt(N).

Two kinds of SNR may be shown, and the value is labelled to say which:

- **(photometric)** — the median signal-to-noise of the stars actually measured in the frame. This is the preferred value and reflects real photometric quality.
- **(peak)** — a legacy whole-image peak-pixel estimate, shown only for older frames processed before the photometric SNR existed.

The interpretation table below applies to both.

| SNR | Interpretation |
|-----|---------------|
| > 100 | Excellent — sub-1% photometric precision, publication-quality data |
| 50 – 100 | Good — reliable photometry with a few percent precision |
| 20 – 50 | Adequate for most science; photometric error ~5–10% |
| 10 – 20 | Marginal — detection is solid but photometric accuracy is limited (~10%+) |
| 3 – 10 | Weak — object detected but data quality is low; consider longer exposures or more frames |
| < 3 | Below detection threshold — signal is indistinguishable from noise |

These thresholds are based on standard astronomical practice. For further reading, see [ESO Signal, Noise and Detection](https://www.eso.org/~ohainaut/ccd/sn.html), [STScI SNR Estimation](https://www.stsci.edu/instruments/wfpc2/Wfpc2_hand_current/ch6_exposuretime6.html), and [Boyce Astro SNR](https://boyce-astro.org/snr/).

#### Limiting Magnitude and Photometric Zero-Point

When a frame is taken in a **supported photometric filter** and the processor can cross-match its stars against a star catalog, two photometric metrics are measured:

- **Limiting magnitude (5σ)** — the faintest star that would be detected at 5σ in this frame, expressed as a real on-sky magnitude. It is the practical "depth" of the exposure: a limiting magnitude of 19.5 means stars down to roughly 19.5 mag are measurable. **Deeper (larger) is better.** It improves with exposure time, aperture, and good conditions, and degrades with clouds, moonlight, or poor focus. A sudden drop versus other frames of the same target is a good cloud/transparency indicator.
- **Zero-point (MAGZERO)** — the photometric calibration constant that ties the image's instrumental magnitudes to the catalog's standard magnitudes. It is mainly useful for photometry and for comparing throughput between nights or filters; a sudden drop can indicate clouds, dew, or a dirty optic.

!!! note "Which filters get photometry"
    These are reported only for frames taken in a **Johnson-Cousins B, V, R or I** filter or a **Sloan g′, r′ or i′** filter, and only when the catalog cross-match succeeds. Frames in other filters — **luminance, clear, green, blue** (RGB imaging filters), or any **narrowband** filter — get no zero-point or limiting magnitude, and neither do frames the processor couldn't match. Those rows are simply omitted; that is expected, not an error.

#### Star Count

Two star counts are reported:

- **Stars detected** — total objects found by the detection algorithm
- **Stars measured** — objects that passed quality filters (not saturated, not too faint, well-formed)

A significant drop in star count compared to previous frames of the same target may indicate cloud cover, fog, or dew forming on the optics.

#### ADU Statistics

ADU (Analog-to-Digital Unit) statistics describe the brightness distribution of the image:

| Statistic | What It Shows |
|-----------|--------------|
| **Mean** | Average pixel brightness across the image |
| **Median** | Middle value — less affected by bright stars than the mean |
| **Std Dev** | Spread of pixel values — higher means more contrast |
| **Min / Max** | Darkest and brightest pixel values |

For a well-exposed image, the **median** should be above the noise floor but well below saturation. If the median is very high, the sky background is bright (twilight, moon, light pollution). If the max is at the camera's bit depth (e.g., 65535 for 16-bit), some pixels are saturated.

#### Background Level and Noise

- **Background level** — the average brightness of the sky background in ADU
- **Background noise** — the RMS noise in the background (excludes stars and the target)

Together these indicate sky conditions. A rising background level over the night may indicate increasing light pollution, twilight, or thin clouds scattering moonlight.

#### Pixel Scale

Pixel scale is the angular size of each pixel in arcseconds per pixel. This is calculated from the focal length and camera pixel size and is used to convert FWHM from pixels to arcseconds.

---

### Capture Details
- **Camera** name and settings
- **Telescope** and focal length
- **Capture timestamp** (UTC)
- **Software** used for capture

---

## Downloading Files

### Individual Download

Click the **download icon** on any file in the grid to download it individually.

### Download All (Batch Download)

The page offers two ways to download a whole observation:

| Button | Browsers | What you get |
|--------|----------|--------------|
| **Download All** / **Download Calibrated** | Chrome and Edge only | Each file saved separately into a folder you choose |
| **Download All (zip)** / **Download Calibrated (zip)** | Every browser | One ZIP file (see [Download as ZIP Archive](#download-as-zip-archive)) |

The two calibrated buttons appear only when at least some of the observation's frames have calibration masters available.

**Folder download (Chrome/Edge)**:

1. Click **Download All** (or **Download Calibrated**)
2. Your browser prompts you to select a destination folder (using the File System Access API)
3. Files download in parallel (up to 4 at a time) for faster completion
4. A progress indicator shows download status
5. The session is kept alive during long downloads to prevent timeouts

**Download Calibrated** saves the calibrated version of each frame that has masters, and the raw file for any frame that doesn't.

**Requirements**:
- **HTTPS connection** required for folder downloads in Chrome
- Browser with File System Access API support (Chrome, Edge). In other browsers the folder buttons are hidden — use the zip buttons instead.

**Tips**:
- Large observations with many files may take time — the progress indicator tracks completion
- Downloads continue even if you navigate to other tabs (session keep-alive is active)
- If a download fails, you can retry individual files or restart the batch download
- Large downloads are **resumable**: if a big FITS download is interrupted, your browser or download tool can pick up where it left off instead of starting over (this applies to files held on the Asterism server; files served from external storage as a fallback download in full without resume)

### Download Selected Images

Instead of downloading everything, you can download just a subset of an observation's images. Click to select an image, **shift-click** to select a range, or **ctrl/cmd-click** to add or remove individual images. A toolbar then shows **Select all**, how many are selected, and **Download Raw** / **Download Calibrated** buttons that save only your selection to a folder you choose. (Download Calibrated applies only to the selected images that have calibration masters available.)

!!! note "Chrome/Edge only"
    Subset download uses the browser folder picker, so it's available in Chrome and Edge. In other browsers, clicking an image opens its preview as usual.

### Download as ZIP Archive

**Download All (zip)** and **Download Calibrated (zip)** work in **every browser** (no folder picker or HTTPS needed) and sit beside the Chrome/Edge folder buttons. The ZIP is streamed to you as it is built, so the download starts straight away.

- **File name**: `<target>_<date>.zip`, or `<target>_<date>_calibrated.zip` for the calibrated version
- **Contents**: the observation's FITS frames in exposure order, plus a small `MANIFEST.json` describing the download
- **Calibrated zip**: each frame is calibrated where matching masters exist. A frame without masters, or one whose calibration is refused (for example because the matched dark is brighter than the image), is included **raw**, with `_UNCALIBRATED` added to its name so you can tell which ones they are. `MANIFEST.json` records the reason for each.
- **Size limit**: up to **500 files** or **20 GiB** per ZIP. Above that, the zip buttons are disabled — use [Push Externally](#push-to-external-storage) (or the folder download) instead

!!! warning "A failed ZIP is incomplete, never silently short"
    A refused calibration no longer stops the download: that frame is included raw as `_UNCALIBRATED`. Only if a frame can't be read, or its calibration breaks for some other reason, is the download **aborted** (your browser reports it as failed or incomplete) rather than finishing with frames missing. Just retry it.

### Download Calibrated

On the **file detail page**, the Download button includes a dropdown with two options:

- **Download Raw** - The original file as captured
- **Download Calibrated** - The calibrated version with dark subtraction, flat correction, and bias removal applied

**Download Calibrated** is available whenever matching calibration masters exist for the frame — that is, when its chip shows **Cal** (already calibrated) or **Cal Ready** (masters exist; the frame is calibrated on the fly when you download it). The first calibrated download may take a moment as the calibration is performed on demand; subsequent downloads are served from cache.

If no matching masters are available, the "Download Calibrated" option is grayed out with the tooltip "No matching calibration masters available".

Calibration frames themselves (darks, flats, bias) are never calibrated, so they don't offer **Download Calibrated** or show a Cal Ready chip.

!!! note "Calibrated files carry a 100 ADU pedestal"
    Calibrated frames have **100 ADU added** after calibration, recorded in the header as `CALPED = 100` with a HISTORY line. Without it, the darkest half of a near-zero sky background would be clipped to 0, which biases photometry. Subtract `CALPED` for zero-based values. Calibrated files made before the pedestal was introduced (late November 2026) have none, so they are 100 ADU lower than newer ones: check `CALPED` before stacking or comparing old and new calibrated files. Differential photometry with a local sky annulus is unaffected.

In the **file grid**, frames with matching masters also show a green flask icon button for quick calibrated downloads.

### Push to External Storage

Alongside downloading, a **Push Externally** button copies this observation's files directly to a cloud/SFTP destination you can use — handy for sending data to storage you added after the observation ran. See [Push Externally](EXTERNAL_STORAGE.md#pushing-files-on-demand-push-externally).

---

## Deleting an Observation and Its Images

When you delete an observation — from its detail page, or from **My Observations** one at a time or several at once — the confirmation dialog offers a checkbox:

> **Also delete the associated image files (frees storage; cannot be undone)**

- **Left unchecked** (the default), only the observation record is removed; its captured images are **kept** and remain in [My Files](FILE_BROWSER.md), flagged as belonging to a deleted observation.
- **Checked**, the observation's frames, previews, and thumbnails are **permanently deleted from the server** and that storage is reclaimed — the confirm button then reads **Delete + images**.

The dialog gives the number and size of the image files. When you delete several observations with their images, it first checks whose images they are and warns if the selection includes **other people's images**, **calibration frames** (those in the calibration library stay there) or records of files stored only at an external destination; **Delete + images** waits for that check. If an observation's images can't all be removed, that observation is **kept** and the result says so. For which observations can be deleted together, see [Deleting Observations](CREATING_OBSERVATIONS.md#deleting-observations).

Deletion is irreversible. Note that only server-stored copies are removed; any copies already sent to [external storage](EXTERNAL_STORAGE.md) are not affected.

## Project Multi-Ownership

When an observation belongs to a project with multiple owners, all project owners can access the observation files. This enables collaborative workflows where team members share data from observations.

---

## Related Documentation

- **[Creating Observations](CREATING_OBSERVATIONS.md)** - How to create observations
- **[Projects Guide](PROJECTS_GUIDE.md)** - Organizing observations and managing project file access
- **[Practical Guide](PRACTICAL_GUIDE.md)** - General usage guide
- **[Troubleshooting](TROUBLESHOOTING.md)** - Help with common issues
