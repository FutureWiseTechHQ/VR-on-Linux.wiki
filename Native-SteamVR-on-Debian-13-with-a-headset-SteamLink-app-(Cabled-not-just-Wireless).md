# Native SteamVR on Debian 13 with a headset SteamLink app (Cabled not just Wireless)

**Author:** FutureOnVR / FutureWiseTechHQ  
**Status:** Experimental Debian 13 adaptation; successfully tested on one Quest 3 system.  
**Last tested:** 23 October 2026  
**Document revision:** v2 (contents added; wear detection moved to its dedicated guide)  

## Contents

- [Read this first: experimental, not guaranteed](#read-this-first-experimental-not-guaranteed)
- [Tested hardware and software](#tested-hardware-and-software)
- [Overview of the method](#overview-of-the-method)
- [1. Prerequisites](#1-prerequisites)
- [2. SteamVR setup warning on Debian: experimental workaround](#2-steamvr-setup-warning-on-debian-experimental-workaround)
- [3. Start Steam with VRLink forced on](#3-start-steam-with-vrlink-forced-on)
- [4. Open the required UFW ports on the normal PC network](#4-open-the-required-ufw-ports-on-the-normal-pc-network)
- [5. Configure the USB network profile in NetworkManager](#5-configure-the-usb-network-profile-in-networkmanager)
- [6. ADB check and first cabled connection](#6-adb-check-and-first-cabled-connection)
- [7. Normal startup after it has worked once](#7-normal-startup-after-it-has-worked-once)
- [8. Troubleshooting a grey cable icon](#8-troubleshooting-a-grey-cable-icon)
- [9. Known-good state at the end of the experiment](#9-known-good-state-at-the-end-of-the-experiment)
- [10. Related author-written guides](#10-related-author-written-guides)

## Read this first: experimental, not guaranteed

This guide documents a real working result on Debian 13 KDE: native SteamVR, the Steam Link app on a Meta Quest 3, and a demanding VR game streaming over USB with the Steam Link cable icon white/active. The image quality and performance were excellent in the test.

The route to success was experimental. Several different network profiles, firewall rules, Steam client branches and SteamVR setup attempts were tried. The cable icon finally became active after the USB NetworkManager profile had IPv4 disabled and IPv6 set to link-local, ADB was confirmed working with `adb devices`, and Steam Link was opened on the Quest. I cannot prove that running `adb devices` itself caused the change, or that every step described here is necessary on every machine. Your mileage may vary.

The intended target is Debian 13 with native/system Steam, SteamVR Beta, and a headset that supports the Steam Link app. **Only Meta Quest 3 has been tested with this Debian adaptation.** Other Steam Link-compatible headsets may expose USB networking differently, so compatibility is not claimed for them until tested.

This is the native SteamVR + Steam Link route. It is not an ALVR or WiVRn guide, and neither is required by this method.

## Tested hardware and software

The successful test machine used:

- OS: Debian 13 (Trixie), KDE Plasma desktop
- Display session: KDE Wayland
- Motherboard: Gigabyte X870E AORUS ELITE WIFI7 ICE
- CPU: AMD Ryzen 7 9800X3D
- GPU: NVIDIA GeForce RTX 5080
- NVIDIA driver: 615.71.09 (the driver installed at the time of testing)
- Kernel: Debian 13 with a newer kernel from trixie-backports (7.2.6 at the time of testing)
- Steam: native/system installation, not Steam Flatpak or Snap
- SteamVR: SteamVR Beta, current build at the time of testing in late October 2026
- Steam Link: Steam Link Beta on Quest 3, version 2.0.24.2395 at the time of testing
- Quest software: Horizon OS 2.7 at the time of testing
- PC network: wired Ethernet; PC Wi-Fi was disabled during the USB tests
- USB network driver: `cdc_ncm`; interface name on this Debian machine was `enxcea7ae91e954` (your interface will almost certainly differ)
- Firewall: UFW

Versions and driver numbers change quickly. Treat the versions above as a record of the tested machine, not as a requirement to install exactly those versions.

## Overview of the method

Steam Link creates a USB network interface on the Linux host when its USB connection is brought up. In the successful Debian configuration, the USB connection used:

- IPv4: disabled
- IPv6: link-local
- No default route through the USB connection

The regular PC network remains available for pairing/control traffic. SteamVR is started manually before connecting from the headset. The Quest's Wi-Fi remains enabled during initial discovery/pairing, even when the video stream ultimately uses USB.

Do not assign the Quest USB link the static `10.86.13.x` IPv4 addresses as part of this configuration. That was tried during debugging and did not work on the tested machine.

## 1. Prerequisites

1. Debian 13 and KDE are installed and updated.
2. NVIDIA drivers are working correctly for normal desktop/gaming use.
3. A native/system Steam installation is working. This guide has not been tested with Flatpak or Snap Steam.
4. Install SteamVR from Steam, then select the **SteamVR Beta** branch in SteamVR's Properties > Betas.
5. Install **Steam Link Beta** on the Quest/headset if a beta channel is available for the app.
6. Enable Steam Remote Play: Steam > Settings > Remote Play > Enable Remote Play.
7. For a Quest 3, enable Developer Mode and USB debugging. Connect it with a known-good USB data cable, and authorise the computer's USB debugging key in the headset when asked.
8. Keep the headset's Wi-Fi enabled for the initial setup and PC discovery. The PC should have a normal network connection; Ethernet is recommended.

Do not change SteamVR render resolution, per-game resolution, encoded video size, or other quality settings before the first successful headset connection. Get the connection working first.

## 2. SteamVR setup warning on Debian: experimental workaround

During this test, SteamVR repeatedly displayed:

> SteamVR setup is incomplete, some features might be missing.

The usual `/tmp/SteamVRLauncherSetup.log` was not present. Adding `/usr/sbin`, `/sbin`, and `/usr/local/sbin` to the user's PATH did not by itself clear the warning.

What finally got the setup process to complete was:

1. In Steam, open Settings > Interface > Client Beta Participation.
2. Temporarily switch the **Steam client** from `Steam Beta Update` to the stable/no-beta option, and restart Steam.
3. Leave SteamVR itself on its **SteamVR Beta** branch.
4. Launch SteamVR manually. A superuser authentication prompt appeared during setup; approve it if it is genuinely the SteamVR setup process requesting permission.
5. Wait for the setup attempt to finish and check whether the warning has gone.
6. In this test, the Steam client was later returned to Beta and SteamVR remained installed on its Beta branch.

This is an observed workaround, not a universal rule. Do not enter a password into an unexpected prompt; make sure it is the legitimate local SteamVR setup authentication request. If this does not resolve the warning on your system, investigate the actual setup error rather than applying random permissions or deleting SteamVR files.

## 3. Start Steam with VRLink forced on

Fully exit Steam first, including its tray process. Open Konsole from the KDE desktop and run:

```bash
steam -pipewire -vrlinkforceenable
```

Leave Steam running. After Steam opens, launch SteamVR manually from Steam. Do this before attempting to connect the headset.

Do not enable the experimental SteamRT3 client for this procedure.

If SteamVR shows a desktop prompt offering to set SteamVR as the OpenXR runtime, dismiss or ignore it during initial Steam Link USB setup. This USB setup does not require changing the OpenXR runtime.

## 4. Open the required UFW ports on the normal PC network

Steam Link may need Remote Play / VR control and pairing traffic on the PC's normal network even if video is intended to stream over USB. The tested native guide lists these ports:

- UDP 27031
- UDP 27036
- TCP 27036
- TCP 27037
- UDP 10400
- UDP 10401

First identify the normal network interface used for the default route:

```bash
ip route show default
```

The output includes `dev INTERFACE`. In the test machine it was `enp14s0`, but yours may be different. Set `LAN_IF` to your own interface name. Do not blindly copy `enp14s0` if that is not your interface:

```bash
LAN_IF="enp14s0"  # CHANGE this to the interface shown by your own default route
```

Add the rules, one at a time:

```bash
sudo ufw allow in on "$LAN_IF" to any port 27031 proto udp
sudo ufw allow in on "$LAN_IF" to any port 27036 proto udp
sudo ufw allow in on "$LAN_IF" to any port 27036 proto tcp
sudo ufw allow in on "$LAN_IF" to any port 27037 proto tcp
sudo ufw allow in on "$LAN_IF" to any port 10400 proto udp
sudo ufw allow in on "$LAN_IF" to any port 10401 proto udp
sudo ufw status verbose
```

These rules are limited to the selected normal network interface. If your firewall policy or interface layout differs, review the resulting rules before proceeding. Do not disable UFW just to test VR.

## 5. Configure the USB network profile in NetworkManager

### 5.1 Make the USB interface appear

1. Connect the Quest to the PC with the USB data cable.
2. Open Steam Link on the Quest.
3. Do **not** interact with the Quest's generic USB notification; Steam Link's USB streaming path is separate from that notification.
4. On Debian, open Konsole and run:

```bash
nmcli device status
```

Find the USB network interface. On the tested PC it appeared as `enxcea7ae91e954` and used the `cdc_ncm` driver. Another system might call it `usb0` or give it a different `enx...` name.

For the commands below, set `USB_IF` to the actual USB interface name shown by `nmcli device status`:

```bash
USB_IF="enxcea7ae91e954"  # CHANGE this to your actual Quest USB interface
nmcli -f GENERAL.STATE,GENERAL.CONNECTION,GENERAL.DRIVER,WIRED-PROPERTIES.CARRIER device show "$USB_IF"
```

The device should be connected and carrier should be on when the USB network session is active. Your interface name will differ from the example.

### 5.2 Set IPv4 disabled and IPv6 link-local

Find the active NetworkManager connection profile associated with the USB interface:

```bash
USB_PROFILE="$(nmcli -g GENERAL.CONNECTION device show "$USB_IF")"
printf 'USB interface: %s\nUSB profile: %s\n' "$USB_IF" "$USB_PROFILE"
```

Make sure `USB_PROFILE` is a real profile name, not `--`. Then apply the tested configuration:

```bash
sudo nmcli connection modify "$USB_PROFILE" \
  ipv4.method disabled \
  ipv4.addresses "" \
  ipv4.never-default yes \
  ipv6.method link-local \
  ipv6.never-default yes

sudo nmcli connection down "$USB_PROFILE"
sudo nmcli connection up "$USB_PROFILE"
```

Verify it:

```bash
nmcli -f connection.id,ipv4.method,ipv6.method connection show "$USB_PROFILE"
ip -6 addr show dev "$USB_IF"
```

The connection profile should show `ipv4.method: disabled` and `ipv6.method: link-local`. The interface should have an IPv6 link-local address beginning with `fe80::`.

If the interface appears before Steam Link has created a profile, fully close Steam Link, leave the cable connected, reopen Steam Link, and check `nmcli device status` again. Do not confuse an old saved USB connection from another streaming tool with the connection created by Steam Link.

### 5.3 UFW and the dedicated USB interface

On the tested Debian machine, the USB interface was also given an incoming UFW allow rule during troubleshooting. If the icon remains grey or pairing hangs even though the interface is up, you can test a rule limited to the dedicated Quest USB interface:

```bash
sudo ufw allow in on "$USB_IF"
sudo ufw status numbered
```

This permits incoming traffic on that interface, so only use it when `USB_IF` really is the dedicated direct USB connection to the headset. Do not apply the same broad rule to your general LAN or Wi-Fi interface. Keep a note of the rule if you later wish to remove it; UFW can remove it with `sudo ufw delete allow in on "$USB_IF"`.

## 6. ADB check and first cabled connection

This section records the exact final sequence that preceded the successful connection on the test machine. The native Steam Link USB method does not officially require ADB for the actual stream, and this test does **not** establish that `adb devices` is the cause. Nevertheless, because it was part of the successful sequence, it is worth trying as written.

### 6.1 Confirm ADB can see the Quest

With the Quest connected by USB and awake, run:

```bash
adb devices
```

The Quest should appear with status `device`, for example:

```text
List of devices attached
<serial-number>    device
```

If it says `unauthorized`, put on the headset and approve the USB debugging prompt. If the command is missing, install/configure ADB using the Debian 13 companion guide: [Debian 13 ADB setup notes](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Debian-13). That guide uses Google's current Android Platform Tools and also covers USB permissions.

### 6.2 Use this startup order

1. Keep the USB data cable connected.
2. Keep Quest Wi-Fi enabled for initial discovery and pairing.
3. Make sure Steam Remote Play is enabled in Steam settings.
4. Start Steam from Konsole:

   ```bash
   steam -pipewire -vrlinkforceenable
   ```

5. Launch SteamVR manually and leave it running.
6. On the PC, run `adb devices` and confirm the Quest is listed as `device`.
7. Open Steam Link on the Quest.
8. Do not interact with the generic Quest USB notification.
9. Select the PC and complete PIN pairing if requested.
10. Wait for the cable icon to become white/active, then select Connect.
11. Once you are inside SteamVR, launch a game.

On the successful Debian test, after switching the USB profile to IPv4 disabled / IPv6 link-local and confirming ADB with `adb devices`, simply opening Steam Link resulted in the cable icon turning white. A demanding game then streamed beautifully over USB. The exact reason the connection began working remains unknown.

## 7. Normal startup after it has worked once

Try to preserve the known-good settings. The usual sequence is:

1. Boot Debian and connect the Quest by USB.
2. Keep the Quest awake, with Wi-Fi enabled for discovery.
3. Start Steam using `steam -pipewire -vrlinkforceenable`.
4. Start SteamVR manually.
5. Run `adb devices` and check that the Quest is authorised (this was part of the successful experimental sequence).
6. Open Steam Link on the headset.
7. Wait for the cable icon to be white/active, select Connect, and launch the VR game.

If it continues to work, do not keep changing the NetworkManager profile, UFW rules, Steam branches, or video settings without a specific reason.

## 8. Troubleshooting a grey cable icon

Work through these checks without making several changes at once.

### 8.1 Reinitialise Steam Link's USB session

1. Fully close Steam Link on the headset.
2. Leave the cable connected.
3. Reopen Steam Link.
4. Do not touch the generic USB notification.
5. On Debian, run:

   ```bash
   nmcli device status
   ip -6 addr show dev "$USB_IF"
   ```

Check that the USB interface is present and has a `fe80::` address.

### 8.2 Check the USB profile

```bash
nmcli -f connection.id,ipv4.method,ipv6.method connection show "$USB_PROFILE"
```

For this configuration, IPv4 should be disabled and IPv6 should be link-local. The static `10.86.13.38` IPv4 configuration was tested during development and did not resolve the problem on the author's Debian system; it is not part of the recommended configuration in this guide.

### 8.3 Check that the PC has bound VRLink to the USB interface

While SteamVR is running:

```bash
grep -Ei 'SVLDataLinkTransferUDP::Init|Found primary link|vrlink|10400' \
  "$HOME/.steam/debian-installation/logs/vrserver.txt" | tail -n 60
```

The Steam installation path varies. If that file does not exist, locate `vrserver.txt` under your Steam installation's `logs` directory. A log entry showing the USB interface means SteamVR has bound a socket to it; it does not, by itself, prove that the Quest is sending traffic over USB.

### 8.4 Check ADB separately

```bash
adb devices -l
```

The Quest should show as authorised (`device`). If ADB is unauthorised or disconnects repeatedly, resolve that USB/ADB problem separately. Avoid adding USB kernel quirks unless ADB actually shows USB3 `Protocol error`, `error: closed`, `errno 71`, or timeouts; those are a separate issue. Quest 3 wear-detection instructions are maintained in the [dedicated wear-detection guide](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Disable-Quest-3-Wear-Detection-on-Debian-13).

### 8.5 If the SteamVR setup warning returns

If SteamVR again says setup is incomplete, try the experimental workaround in Section 2: temporarily switch the Steam client (not SteamVR) from Beta to Stable, restart Steam, launch SteamVR and approve the legitimate setup authentication prompt. Keep SteamVR on its Beta branch.

Quest 3 wear detection is outside the scope of this guide. For instructions to disable or restore it, see the [How to Disable Quest 3 Wear Detection on Debian 13 guide](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Disable-Quest-3-Wear-Detection-on-Debian-13).

## 9. Known-good state at the end of the experiment

The working result on the tested machine was:

- Debian 13 KDE with native/system Steam
- SteamVR Beta running on the PC
- Steam Remote Play enabled
- Steam started with `steam -pipewire -vrlinkforceenable`
- USB NetworkManager profile with IPv4 disabled and IPv6 link-local
- Quest USB network interface up, using `cdc_ncm`
- UFW active, required Steam Remote Play/VR ports allowed on the ordinary PC network, and an incoming allow rule on the dedicated Quest USB interface during testing
- Quest 3 connected by USB, with Steam Link Beta open
- `adb devices` showing the Quest as `device`
- Steam Link cable icon white/active
- Demanding game streaming over USB with excellent visual quality

The exact cause of success is not isolated. Consider this a tested experimental recipe and a starting point for further testing, not a guarantee that every Debian system or headset will behave identically.

## 10. Related author-written guides

- [Native SteamVR to Quest 3 (NVIDIA GPU, Cabled and Wi-Fi)](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Native-SteamVR-to-Quest-3-%28Nvidia-GPU%2C-Cabled-and-Wifi%29)
- [VR on Linux Mint v1.2](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/VR-on-Linux-Mint-v1.2)
- [Linux Mint 22.3](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3)
- [How to Disable Quest 3 Wear Detection on Debian 13](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Disable-Quest-3-Wear-Detection-on-Debian-13)
