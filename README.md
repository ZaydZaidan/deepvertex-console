<img src="assets/manta.png" width="88" alt="Manta">

# Manta Mission Console

DeepVertex's desktop mission console for BlueROV2 and BlueOS. Monitor the front and stereo cameras, pilot with a gamepad, follow telemetry, and keep video, snapshots and sensor logs together for each dive.

![Manta Pilot Focus with sample camera imagery and simulated telemetry](assets/pilot-focus-v1.2.2.webp)

## Downloads

| Platform | Package |
| --- | --- |
| Windows 10/11 x64 | [Windows installer 1.2.2](https://github.com/ZaydZaidan/manta-console/releases/download/v1.2.2/DeepVertexMarineConsole-Setup-1.2.2.exe) — 1.4.0 follows the mirrored build |
| Ubuntu 24.04 x64 | [Ubuntu package 1.4.0](https://github.com/ZaydZaidan/manta-console/releases/download/v1.4.0/manta-console_1.4.0_ubuntu24.04_amd64.deb) |
| BlueROV2 robot agent | [manta-robot-agent-2.2.0.tar.gz](https://github.com/ZaydZaidan/manta-console/releases/download/v1.4.0/manta-robot-agent-2.2.0.tar.gz) — agent + installer |

The [release page](https://github.com/ZaydZaidan/manta-console/releases/latest) includes release notes and SHA-256 checksums.

### Windows

Run the installer, accept the terms, and open **Manta Mission Console** from the Start menu. The installer includes the video runtime and supports upgrades over the previous DeepVertex Marine Console installation.

### Ubuntu

Install the downloaded package with your package manager and open **Manta Mission Console** from Applications. From a terminal in the download directory, use `sudo apt install ./manta-console_1.4.0_ubuntu24.04_amd64.deb` and run `manta-console`. Existing saved preferences are imported automatically.

## What's new in 1.4.0

- **RAW rate selector in the app.** The Onboard RAW panel offers `SAFE · 8 fps` (18.4 MB/s, default) and `FAST · 10 fps` (23.0 MB/s, only on a proven card). Stop RAW before changing; the choice is stored on the robot and survives a reboot. No `agent.conf` edit is required. Requires robot agent 2.2.0+.
- **Stereo capture that survives the field.** The onboard `manta-capture` agent reads each Arducam B0495 once and writes two outputs: raw YUYV survey chunks and a 2 Mbit/s H.264 preview. Chunk rotation happens inside the muxer, so there is no gap at chunk boundaries, and raw chunks are whole-frame aligned with a paired `manifest.json`.
- **RAW and preview at the same time.** The encoder branch never blocks the raw writer. Both eyes are locked to one mode and checked against the measured SD write budget (18.4 MB/s field default: 960×600 sensor 10 fps / raw 8 fps; raw 10 fps = 23.0 MB/s optional if the SD is proven). USB2 is the accepted Phase 1 baseline; USB3 is an optional upgrade after cable validation.
- **History lives in `Documents/Manta`.** Existing `Documents/DeepVertex` sessions are moved once, safely; old settings are imported into the Manta config folder.
- **Stereo camera ON/OFF** now controls the Manta agent (the BlueOS camera manager cannot encode the B0495's YUYV stream).
- Front-camera card and layout fixes, plus the deep-black cobalt palette from 1.2.1/1.2.2.

## First dive

1. Connect the topside computer to the BlueROV2 tether. In Manta, open **Connection** and verify the network setup.
2. Confirm the MAVLink and camera links, select a workspace, and complete the pre-dive checklist.
3. Give the dive a name and select a media folder on first capture. The default location is `Documents/Manta`.
4. For stereo mapping, the accepted Phase 1 baseline is USB2 at 960×600 sensor 10 fps / raw 8 fps (18.4 MB/s). Use **RAW rate → SAFE · 8 fps** for normal dives; switch to **FAST · 10 fps** (23.0 MB/s) only with a proven SD card. USB3/1920×1200 is optional: only adopt it after a custom cable proves 5000M for 30 minutes.

## Builds and distribution

The application is built from the private `manta-console-admin` repository. This public repository contains downloads, checksums and end-user documentation only; it never contains source code or tuning data.

Third-party components remain subject to their own licenses — see `THIRD_PARTY_NOTICES.md`.

Terms of use: see `END-USER-TERMS.txt` (PolyForm Strict 1.0.0).
