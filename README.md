<h1 align="center">Radiant Dicom Viewer - DICOM Review and Measurement Tools on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Radiant Dicom Viewer - DICOM viewer, multi-series layout, measurement annotations, radiology workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Radiant Dicom Viewer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>
​
<p align="center">
  <a href="https://vandanayuan07.github.io/radiant-dicom-viewer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Radiant Dicom Viewer

Radiant Dicom Viewer is a Windows application from Medixant for reviewing medical imaging. It opens DICOM studies, arranges multiple series on one canvas, and provides measurement and annotation tools for diagnostic reading.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 10 capable, 256 MB VRAM | DirectX 11 capable, 1 GB VRAM or more |
| Storage | 500 MB free for installation | SSD with 2 GB free plus study archive space |
| Display | 1280 x 1024 | 1920 x 1080 or higher, dual monitor |

## Recipes

### Recipe 1: Open a DICOM study from a folder

Load an exported study directory and get it on screen for review.

1. Click **File > Open Folder**.
2. Select the folder that holds the DICOM files, then click **Select Folder**.
3. Wait for the import progress bar to finish.
4. Double-click the thumbnail in the series browser to send it to the viewer.

**Gotcha:** Files with renamed or missing extensions may not import, so check that the source folder is unmodified.

### Recipe 2: Build a multi-series layout

Arrange several series side by side for a single comparison pass.

1. Click the **2x2** layout button on the toolbar.
2. Drag series from the series browser into each empty viewer pane.
3. Right-click a pane and choose **Series > Link** to sync scrolling across panes.
4. Use the mouse wheel on any pane to scroll all linked series together.

**Gotcha:** Linking works only between series with matching geometry, so unlink panes showing studies from different acquisitions.

### Recipe 3: Add a measurement to an image

Place a length measurement and keep it attached to the study.

1. Select **Measure length** from the measurement toolbar.
2. Click the start point, then click the end point.
3. Double-click the label to rename it or adjust units.
4. Press **Ctrl+S** to save the annotations into the study.

**Gotcha:** Unsaved annotations live in memory only, so save before closing the study or switching patients.

### Recipe 4: Adjust window level and width

Tune brightness and contrast for the tissue you are reading.

1. Press **W** to activate the window level tool.
2. Drag left or right to change window width.
3. Drag up or down to change window level.
4. Pick a preset from the **Window** dropdown to return to a standard setting.

**Gotcha:** Presets apply to the active pane only, so set each pane separately when comparing series.

### Recipe 5: Export an image with annotations

Produce a shareable image that includes overlays.

1. With the image active, click **File > Export > Image**.
2. Choose PNG or JPEG and tick **Include annotations**.
3. Set the output folder and click **Save**.
4. Confirm the exported file opens with overlays burned in.
​
**Gotcha:** Exporting a multi-frame series writes only the currently displayed frame unless you select a range first.

### Recipe 6: Burn a DICOM CD for referral

Create a portable disc or folder that another viewer can open.
​
1. Click **File > Export > DICOM CD/DVD**.
2. Select the studies to include and the destination drive or folder.
3. Optionally add the bundled viewer for the recipient.
4. Click **Burn** and verify the media after it finishes.

**Gotcha:** Patient identifiers are written to the disc as stored, so check the export list before burning.

## FAQ

### How do I open a study that arrives as a ZIP archive?

Extract the archive to a folder first, then use **File > Open Folder** on the extracted directory. The viewer reads folders of DICOM files, not compressed containers.

### Can I compare two studies from different dates?

Yes. Open both studies, apply a 2x2 or 1x2 layout, and place one study in each pane. Link the panes only if their geometry matches.

### Where are annotations stored after I save?

Annotations are written back into the study as a DICOM overlay or structured object. They travel with the study when you export it through the DICOM export option.

### Does the viewer support multi-frame and cine playback?

Multi-frame series load into the viewer and a playback control appears for cine review. Use the toolbar play button to loop the frames and the slider to step through them.

## Notes

Radiant Dicom Viewer is a product of Medixant. Windows is a trademark of Microsoft Corporation. DICOM is a registered mark of the National Electrical Manufacturers Association. Refer to the vendor documentation for version-specific behavior.

<!-- m:d978eb9559 -->

