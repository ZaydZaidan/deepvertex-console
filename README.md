<img src="assets/manta.png" width="88" alt="Manta">

# Manta Mission Console

DeepVertex's desktop mission console for BlueROV2 and BlueOS. Monitor the front and stereo cameras, pilot with a gamepad, follow telemetry, and keep video, snapshots and sensor logs together for each dive.

![Manta Pilot Focus with sample camera imagery and simulated telemetry](assets/pilot-focus-v1.2.0.webp)

## Downloads

| Platform | Package |
| --- | --- |
| Windows 10/11 x64 | [Windows installer](https://github.com/ZaydZaidan/deepvertex-console/releases/download/v1.2.1/DeepVertexMarineConsole-Setup-1.2.1.exe) |
| Ubuntu 24.04 x64 | [Ubuntu package](https://github.com/ZaydZaidan/deepvertex-console/releases/download/v1.2.1/manta-console_1.2.1_ubuntu24.04_amd64.deb) |

The [release page](https://github.com/ZaydZaidan/deepvertex-console/releases/latest) includes release notes and SHA-256 checksums.

### Windows

Run the installer, accept the terms, and open **Manta Mission Console** from the Start menu. The installer includes the video runtime and supports upgrades over the previous DeepVertex Marine Console installation.

### Ubuntu

Install the downloaded package with your package manager and open **Manta Mission Console** from Applications. From a terminal in the download directory, use `sudo apt install ./manta-console_1.2.1_ubuntu24.04_amd64.deb` and run `manta-console`. Users of the previous Python installation can switch by installing the package. Existing saved preferences and dive files stay in their usual locations.

## First dive

1. Connect the topside computer to the BlueROV2 tether. In Manta, open **Connection** and verify the network setup.
2. Confirm the MAVLink and camera links, select a workspace, and complete the pre-dive checklist.
3. Give the dive a name and select a media folder on first capture. The default location is `Documents/DeepVertex`.

[DeepVertex Marine](https://www.deepvertex.asia/marine) · [End-User Terms](END-USER-TERMS.txt) · [Third-party notices](THIRD_PARTY_NOTICES.md)

For support or licensing, contact founder@deepvertex.asia.
