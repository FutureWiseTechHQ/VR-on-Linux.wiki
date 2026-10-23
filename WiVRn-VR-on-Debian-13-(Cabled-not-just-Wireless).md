# WiVRn VR on Debian 13 (Cabled not just Wireless)

**Author:** FutureOnVR / FutureWiseTechHQ  
**Status:** Experimental Debian 13 KDE adaptation. WiVRn has been used on the author's Quest 3 setup; performance and exact setup behaviour may differ between systems.  
**Last revised:** 23 October 2026  
**Document revision:** v2 (contents added; wear detection moved to its dedicated guide)  

## Contents

- [Read this first](#read-this-first)
- [1. Tested PC configuration and relevant history](#1-tested-pc-configuration-and-relevant-history)
- [2. Install the required desktop software](#2-install-the-required-desktop-software)
- [3. Configure WiVRn for Steam games](#3-configure-wivrn-for-steam-games)
- [4. Wireless setup and firewall prerequisites](#4-wireless-setup-and-firewall-prerequisites)
- [5. Cabled WiVRn using ADB port forwarding](#5-cabled-wivrn-using-adb-port-forwarding)
- [6. Startup sequence after setup](#6-startup-sequence-after-setup)
- [7. Audio routing](#7-audio-routing)
- [8. Graphics, codec and latency notes](#8-graphics-codec-and-latency-notes)
- [9. Troubleshooting](#9-troubleshooting)
- [10. Quick reference: cabled connection](#10-quick-reference-cabled-connection)
- [11. References and related author guides](#11-references-and-related-author-guides)

## Read this first

This guide is for using **WiVRn on Debian 13 KDE with a standalone VR headset over USB as well as over Wi-Fi**. It is based on the author's earlier WiVRn setup work on Linux Mint and Nobara, later testing on Debian 13, and the current upstream WiVRn USB instructions.

The cabled method described here uses **ADB port forwarding (`adb reverse`)**. It is not the same as the USB Ethernet / NetworkManager method used by Steam Link's native USB streaming, and it does not require manually assigning an IP address to a Quest USB network interface. Do not copy the Steam Link-specific `quest-usb` profile from the separate native SteamVR guide into this setup.

WiVRn is its own OpenXR streaming stack. It does **not** use SteamVR as the OpenXR runtime. OpenVR games can be supported through a compatibility layer such as **xrizer** or OpenComposite. The WiVRn Flatpak includes both compatibility options.

This is a best-effort, experimental guide, not a promise that every Quest firmware, USB controller, GPU driver, Flatpak runtime or headset will behave identically. The wired route uses USB debugging and port forwarding, and may behave differently on headsets other than the tested Quest 3.

## 1. Tested PC configuration and relevant history

The Debian machine used during testing had this configuration:

- OS: Debian 13 (Trixie), KDE Plasma, Wayland session
- Motherboard: Gigabyte X870E AORUS ELITE WIFI7 ICE
- CPU: AMD Ryzen 7 9800X3D
- GPU: NVIDIA GeForce RTX 5080
- NVIDIA host driver at the time: 615.71.09
- Kernel during later Debian testing: 7.2.6 from trixie-backports; the machine had also used Debian 13's 6.12-series kernel
- Steam: native/system Steam installation at `/home/free/.steam/debian-installation`
- WiVRn desktop app: system Flatpak `io.github.wivrn.wivrn`, version 26.9 during the late-October 2026 test
- Headset: Meta Quest 3; USB debugging/ADB was authorised

Treat those version numbers as the record of one machine, not as a requirement to install those exact versions. The WiVRn desktop server and headset client must be compatible, and upstream recommends matching their versions. Check the current WiVRn release notes before troubleshooting a version mismatch.

### What the author observed

- The WiVRn server Flatpak and Quest client have been used on this Debian 13 machine.
- The USB route was explored using the WiVRn USB/ADB workflow. ADB could detect the Quest as an authorised `device`.
- Earlier testing needed a Flatpak NVIDIA graphics-runtime adjustment involving the `595` runtime while the host driver was `615.71.09`. This is a historical observation, **not** a general recommendation to force an older runtime. Prefer the Flatpak NVIDIA runtime matching the installed host driver and inspect errors before changing runtimes.
- AV1 was more stutter-prone in the author's tests than expected. Do not assume AV1 is automatically the smoothest codec on every GPU/driver/game combination.
- The xrizer/OpenVR compatibility route helped with some game behaviour. Results can differ by game.
- Getting the connection to work over USB did not automatically make it smoother than Wi-Fi on this specific setup. Wired transport can reduce dependence on Wi-Fi, but performance still depends on codec, bitrate, rendering resolution, encoding, the game and the USB link.

## 2. Install the required desktop software

### 2.1 Install Flatpak and ADB

If Flatpak or ADB is already installed, you do not need to reinstall it. On Debian, run:

```bash
sudo apt update
sudo apt install flatpak adb avahi-daemon pavucontrol
```

If your ADB binary is from a separately downloaded Google Android Platform Tools directory instead of Debian's package, use that binary's full path or add its directory to your PATH. The commands below assume `adb` is available in your terminal.

Add Flathub if it is not already configured:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak remotes
```

Install WiVRn as a **system Flatpak**, matching the author's test installation:

```bash
flatpak install --system flathub io.github.wivrn.wivrn
```

If it is already installed, check the installed version:

```bash
flatpak info io.github.wivrn.wivrn
```

You can launch the desktop dashboard from KDE's application launcher as **WiVRn server** or try:

```bash
flatpak run io.github.wivrn.wivrn
```

### 2.2 Install the headset client

On a Meta Quest, install WiVRn from the official Meta Quest Store. For other supported Android headsets, follow the installation wizard and current WiVRn documentation to get the appropriate client. Avoid mixing a nightly/test client with a stable desktop server unless you know they are compatible.

Launch the desktop WiVRn dashboard and complete its setup wizard. Allow it to configure the required components and note the Steam launch-options line it recommends. The wizard can change between releases, so prefer the current text shown by the installed dashboard if it differs from the example below.

## 3. Configure WiVRn for Steam games

WiVRn provides an OpenXR runtime. It does not use SteamVR's compositor or SteamVR's per-game resolution settings. Adjust streaming quality in the **WiVRn dashboard and headset app**, then adjust game-specific graphics settings in the game.

For Steam games using the system Steam installation and the system-installed WiVRn Flatpak used in this test, the launch option shown in the author's earlier setup guide was:

```text
PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/flatpak/app/io.github.wivrn.wivrn %command%
```

Apply this in Steam > game Properties > General > Launch Options for the relevant game **if the WiVRn wizard asks for it**. If the current wizard displays a different launch option, use the one it provides. You usually need to set launch options for each game that requires them.

For OpenVR-only games, choose the xrizer/OpenComposite compatibility route recommended by WiVRn. The Flatpak includes both; try xrizer if a game is not behaving properly with the other option. The author's earlier tests found the xrizer path useful for some games.

## 4. Wireless setup and firewall prerequisites

The cabled ADB-reverse path in Section 5 does not need LAN discovery to carry the WiVRn TCP connection. However, wireless operation and first-time network discovery use Avahi and WiVRn's network ports, so configure these if you also want wireless fallback.

Enable Avahi:

```bash
sudo systemctl enable --now avahi-daemon
systemctl status avahi-daemon --no-pager
```

If UFW is enabled, open the standard WiVRn discovery and connection ports for normal network use:

```bash
sudo ufw allow 5353/udp
sudo ufw allow 9757/tcp
sudo ufw allow 9757/udp
sudo ufw status verbose
```

These are broad LAN-facing rules. If you need stricter security, limit access to your trusted local network and review the rule scope before applying. Do not disable the firewall wholesale just to test VR.

For wireless mode, connect the PC by Ethernet if possible and connect the headset to the same network using a capable 5 or 6 GHz Wi-Fi access point. Start the WiVRn desktop dashboard, open WiVRn on the headset, select the PC, pair using the PIN if asked, then launch a VR game.

## 5. Cabled WiVRn using ADB port forwarding

This is the important section for USB. It follows the **manual wired-connection method documented by WiVRn upstream**. It uses ADB to forward the WiVRn connection through USB. No manual `nmcli` setup or static IP address is needed for this method.

### 5.1 Enable and authorise ADB

1. Enable Developer Mode on the Quest if required by your headset/firmware.
2. Connect the Quest to the PC with a known-good USB data cable and a USB port capable of at least 5 Gb/s where available.
3. Put on the headset and approve the USB debugging prompt. Choose **Always allow from this computer** if this is your own trusted PC.
4. On Debian, run:

```bash
adb devices
```

The Quest should appear with status `device`, not `unauthorized` or `offline`. If it is `unauthorized`, approve the prompt in-headset and rerun the command. If it is missing, check the cable, port, Developer Mode and USB debugging before continuing.

### 5.2 Start the PC server first

1. Open **WiVRn server** from the KDE application launcher.
2. Make sure the dashboard/server is running.
3. Connect the Quest over USB and confirm `adb devices` shows the headset as `device`.

### 5.3 Create the ADB reverse tunnel and launch the headset app

Run:

```bash
adb reverse tcp:9757 tcp:9757
adb reverse --list
```

The reverse list should include a mapping for TCP port `9757`. If the list is empty, rerun the first command and look for an ADB error.

For a Quest app installed from the official Meta Store, upstream currently documents this launch command:

```bash
adb shell am start -a android.intent.action.VIEW -d "wivrn+tcp://localhost" org.meumeu.wivrn
```

This opens the WiVRn client using the local forwarded connection. Depending on how you installed the headset app, the package ID may differ:

- Meta Store: `org.meumeu.wivrn`
- Official GitHub release APK: `org.meumeu.wivrn.github`
- GitHub nightly APK: `org.meumeu.wivrn.github.nighly`
- GitHub testing build: `org.meumeu.wivrn.github.testing`
- Local developer build: `org.meumeu.wivrn.local`

If Android reports `Error: Activity not started` or cannot find the package, check the installed package name rather than repeatedly running a command with the wrong ID. You can inspect installed packages with:

```bash
adb shell pm list packages | grep -i wivrn
```

Continue the pairing process in the headset if prompted. Keep the WiVRn desktop dashboard/server running while connecting.

### 5.4 Make sure WiVRn is actually using the cable

For the wired route, WiVRn upstream recommends ensuring the headset is not simultaneously using Wi-Fi for the streaming connection. Once the ADB reverse connection has been set up, turn **Wi-Fi off on the headset** for the test. Do not change the PC's ordinary network settings or create a USB Ethernet profile just for this ADB-tunnel method.

If the connection drops, check the basics again:

```bash
adb devices
adb reverse --list
```

If the Quest has disconnected or rebooted, reconnect USB, reauthorise it if asked, and rerun:

```bash
adb reverse tcp:9757 tcp:9757
```

Then launch the client again with the appropriate package ID command above. The reverse mapping may not persist through a headset reboot or a renewed ADB connection.

## 6. Startup sequence after setup

For cabled sessions, use this order:

1. Connect the Quest 3 to the Debian PC by USB.
2. Open WiVRn server on the PC.
3. Run `adb devices` and confirm the headset is authorised.
4. Run `adb reverse tcp:9757 tcp:9757`.
5. Launch the WiVRn headset app through the ADB intent command from Section 5.3, or continue in the already-open app if it successfully connected through the tunnel.
6. Turn off Wi-Fi on the headset for the wired-session test.
7. Complete the connection/pairing if needed.
8. Start your VR title from the WiVRn launcher or Steam.

For wireless sessions, use the normal server discovery instructions in Section 4 instead; the ADB reverse tunnel is not required.

## 7. Audio routing

When the headset connects, WiVRn creates virtual audio input/output devices. On KDE/PipeWire, install and open PulseAudio Volume Control if you need a simple GUI:

```bash
sudo apt install pavucontrol
pavucontrol
```

With WiVRn connected, select the WiVRn output device as the default output if you want game audio in the headset. Set WiVRn microphone as the input if needed, and grant microphone permission in the headset app. Device names can vary by WiVRn version and audio stack.

## 8. Graphics, codec and latency notes

Start with the WiVRn defaults. Change one setting at a time so you can tell whether it helped.

- **Codec:** AV1 was more stutter-prone in the author's tests on this NVIDIA setup. Try another available codec such as HEVC or H.264 and compare in the same game/scene rather than assuming AV1 is best.
- **Resolution and bitrate:** if you see stutter, corrupted frames, audio issues or high motion latency, reduce resolution and/or bitrate before changing several other settings.
- **NVIDIA / Flatpak graphics runtime:** this PC used NVIDIA host driver `615.71.09` and installed Flatpak NVIDIA GL runtimes for more than one driver branch during troubleshooting. Check the present state with:

  ```bash
  nvidia-smi
  flatpak list --runtime | grep -E 'org\.freedesktop\.Platform\.GL(32)?\.nvidia'
  flatpak update
  ```

  Do not blindly force `595` or any older GL runtime because it appeared in the author's troubleshooting history. Resolve an actual driver/runtime mismatch based on the current host driver and the Flatpak error message.
- **OpenVR titles:** try the xrizer/OpenComposite option recommended by WiVRn if a particular OpenVR game will not start or behaves badly. In the author's tests the xrizer route improved some behaviour.
- **Expectations:** on NVIDIA, some WiVRn workloads may show greater motion latency at high rendering resolutions. A USB connection avoids relying on Wi-Fi but does not automatically guarantee a higher frame rate or lower latency for every title.

## 9. Troubleshooting

### The PC does not appear in the WiVRn app

For wireless use, make sure the devices are on the same LAN, check Avahi and allow UDP 5353 for discovery. For the cabled method, make sure the dashboard/server is running, ADB sees the Quest, and the reverse mapping on port 9757 exists.

### The Quest sees the PC but cannot connect

For wireless, check UFW ports 9757/TCP and 9757/UDP and make sure the server and headset client versions are compatible. For USB, rerun `adb reverse tcp:9757 tcp:9757`, check `adb reverse --list`, and launch the headset app with the correct package ID.

### USB connection works but WiVRn is still using Wi-Fi

Turn Wi-Fi off on the Quest during the cabled test, as upstream's USB troubleshooting recommends. Check that the reverse mapping remains present. Re-enable Wi-Fi only if you are deliberately switching back to wireless mode.

### Dashboard does not launch or video encoding fails

Check that the host NVIDIA driver is working with `nvidia-smi`, update Flatpak runtimes, and inspect WiVRn's own log files. From the dashboard, use **Troubleshoot > Open server logs**. For a system Flatpak, dashboard logs are normally under:

```text
~/.var/app/io.github.wivrn.wivrn/.local/state/wivrn/wivrn-dashboard
```

Prefer the error log over guessing at runtime versions. If the client and server versions differ, update them to compatible versions.

### Resetting WiVRn settings

If the stream has become unstable after multiple changes, use the reset button at the bottom of the WiVRn settings tab (where available), then begin with default resolution, codec and bitrate. Re-test before adding tweaks back one by one.

Quest 3 wear detection is separate from WiVRn streaming. For instructions to disable or restore it, see the [How to Disable Quest 3 Wear Detection on Debian 13 guide](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Disable-Quest-3-Wear-Detection-on-Debian-13).

## 10. Quick reference: cabled connection

With the PC server already running and the Quest connected by USB:

```bash
adb devices
adb reverse tcp:9757 tcp:9757
adb reverse --list
adb shell am start -a android.intent.action.VIEW -d "wivrn+tcp://localhost" org.meumeu.wivrn
```

Then complete the connection in the headset and switch headset Wi-Fi off during the wired test. If using an APK from a different channel, substitute the correct package ID from Section 5.3.

## 11. References and related author guides

- [Official WiVRn project and documentation](https://github.com/WiVRn/WiVRn)
- [WiVRn Flathub page](https://flathub.org/apps/io.github.wivrn.wivrn)
- [FutureWiseTechHQ: Part 2 WiVRn Setup and Usage](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Part-2-WiVRn-Setup-and-Usage)
- [Native SteamVR to Quest 3 (NVIDIA GPU, Cabled and Wi-Fi)](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Native-SteamVR-to-Quest-3-%28Nvidia-GPU%2C-Cabled-and-Wifi%29)
- [VR on Linux Mint v1.2](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/VR-on-Linux-Mint-v1.2)
- [Linux Mint 22.3](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3)
- [How to Disable Quest 3 Wear Detection on Debian 13](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Disable-Quest-3-Wear-Detection-on-Debian-13)

The main cabled connection method above follows the official WiVRn README's manual wired procedure using `adb reverse` on TCP port 9757. It is separate from Steam Link's USB transport and from manual USB Ethernet/IP configuration.
