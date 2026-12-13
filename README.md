<h1 align="center">Merging Pyramix - Multichannel Audio Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-8957e5?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Merging Pyramix - digital audio workstation, multichannel mixing, DSD editing, broadcast mastering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Merging Pyramix on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://pengmarcus08.github.io/merging-pyramix/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Merging Pyramix

Merging Pyramix is a digital audio workstation from Merging Technologies for recording, editing, and mixing multichannel audio. It is used in mastering suites, broadcast facilities, and post-production rooms, with native support for high-resolution PCM and DSD formats.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel or AMD, 2.5 GHz | 8-core Intel or AMD, 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Audio hardware | Any ASIO-compatible interface | Merging MassCore or Horus/Hapi over RAVENNA |
| Storage | 256 GB SSD | 1 TB NVMe SSD for multichannel and DSD sessions |
| Project formats | PCM, DSD, Broadcast Wave, MXF | DXD and multichannel DSD256 workflows |

## Recipes

### Recipe 1: Create a multichannel project from scratch

Set up a session with the right track layout before recording anything.

1. Open Pyramix and choose **File > New Project**.
2. In the project dialog, set the sample rate and bit depth, then pick a channel layout such as 5.1 or 7.1.
3. Add tracks via **Track > Add Tracks** and assign each to a bus in the Mixer.
4. Save the project as a `.pmx` file to lock the structure before recording.

**Gotcha:** Changing the channel layout after tracks are assigned can scramble bus routing, so settle the format first.

### Recipe 2: Record a multitrack take with punch-in
​
Capture a full ensemble take and repair a single section cleanly.

1. Arm the tracks in the Track header and set input sources in the Mixer.
2. Enable **Punch In/Out** on the transport and set the punch range on the timeline.
3. Press **Record**, let the punch fire automatically, then **Stop**.
4. Review the new take in the timeline and trim the punch boundaries if needed.

**Gotcha:** Punch points snap to the timecode grid, so disable Snap if you need sample-accurate punch edges.

### Recipe 3: Edit with crossfades on a multichannel bus
​
Smooth a cut between two takes without clicks across all channels.

1. Overlap the two clips on the timeline so the edit point falls inside both.
2. Select the overlap region and choose **Edit > Crossfade**.
3. Pick a crossfade shape in the dialog and confirm.
4. Play back the edit and adjust the curve in the fade editor if the seam is audible.

**Gotcha:** A multichannel crossfade applies the same curve to every channel, so check phase on correlated channels after the edit.

### Recipe 4: Route a session to a 5.1 mix bus

Send stems into a surround bus and check the speaker mapping.

1. Open the Mixer via **View > Mixer**.
2. Create a 5.1 bus under **Buses** and set its output to your interface's surround outputs.
3. Assign each stem track to the bus and set pan positions per channel in the surround panner.
4. Solo and check each channel with the surround monitoring panel.

**Gotcha:** Default panner law differs from stereo, so verify level in the LFE and center channels separately before printing.

### Recipe 5: Export a broadcast-ready WAV deliverable
​
Render a finished mix to the file format the client specified.

1. Open **File > Export** and choose the mix bus as the source.
2. Set the file type to Broadcast Wave, choose bit depth and sample rate, and enable any metadata fields.
3. Set the destination folder and the filename template.
4. Click **Export** and confirm the rendered file in the Media Manager.

**Gotcha:** Export uses the bus output at the current fader position, so reset any monitor trim before rendering.

### Recipe 6: Edit DSD material without leaving Pyramix

Trim and assemble a DSD recording while keeping it in the native format.

1. Import the DSD source via **Media > Import** and confirm it appears as a DSD track.
2. Perform edits with the standard cut and crossfade tools; DSD edits stay in DSD.
3. Set the album track markers using the marker tools on the timeline.
4. Export the edited result as DSDIFF or convert to PCM in **File > Export** if the client needs PCM.

**Gotcha:** Some DSD sample rates require a compatible interface for real-time monitoring; edits are fine offline but monitoring may fall back to PCM.

## FAQ

### How do I move a Pyramix project to another machine?

Copy the `.pmx` project file together with all referenced media folders, then relink media using **Media > Relink** if paths differ. Keep the folder structure identical to avoid relinking.

### Does Pyramix support MassCore and native processing at the same time?

MassCore and native modes are separate engines selected at startup. Switch modes in the Pyramix launcher before opening a project, not while a session is open.

### How do I configure RAVENNA devices for Pyramix?

Install the Merging RAVENNA driver and device firmware, then discover and map the Horus or Hapi in the RAVENNA configuration tool. Confirm channels appear in the Pyramix Mixer input list before recording.

### Why does my surround mix collapse to stereo on export?

The export source bus is probably a stereo bus rather than the 5.1 bus. Select the surround bus explicitly in **File > Export** and verify channel count in the output dialog.

## Notes

Merging Pyramix is a product of Merging Technologies. Windows, ASIO, RAVENNA, and related names are trademarks of their respective owners. Feature availability and menu labels can change between Pyramix versions, so consult the release notes for your installed build.

<!-- m:508ab20449 -->

