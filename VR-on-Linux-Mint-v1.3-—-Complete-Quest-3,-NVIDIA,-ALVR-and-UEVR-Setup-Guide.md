# VR on Linux Mint v1.3 — Complete Quest 3, NVIDIA, ALVR and UEVR Setup Guide

### SteamVR-native games, wired and wireless ALVR, WayVR overlays, Satisfactory with Dortamur's enhancements, GTA San Andreas Definitive Edition with UEVR, and Resident Evil 2 with REFramework

**For Meta Quest 3 + Linux Mint 22.3 Cinnamon (X11) + NVIDIA GeForce RTX 5080**  
**By FutureOnVR — consolidated and updated 5 November 2026**  
**Based on the original [VR on Linux Mint v1.2 wiki](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/VR-on-Linux-Mint-v1.2), first published/updated 30 April 2026.**

> This is the **ALVR / SteamVR** route as WiVRn requires Wayland, not X11. The older UEVR game tutorials and WayVR/streaming material are retained, but earlier aggressive bitrate and supersampling recommendations are clearly marked as historical rather than the proven November starting point.

---

## Contents

**Part I — Linux Mint and prerequisites**

1. [Acknowledgements and scope](#1-acknowledgements-and-scope)
2. [Prepare a Linux Mint installation USB](#2-prepare-a-linux-mint-installation-usb)
3. [Install Linux Mint and configure storage](#3-install-linux-mint-and-configure-storage)
4. [Update Mint and configure the firewall](#4-update-mint-and-configure-the-firewall)
5. [Install the Nvidia Driver and Enable 32-bit Architecture](#5-install-the-nvidia-driver-and-enable-32-bit-architecture)
6. [Optional Mint hardening and terminal shortcuts](#6-optional-mint-hardening-and-terminal-shortcuts)
7. [Install native Steam and a clean public SteamVR](#7-install-native-steam-and-a-clean-public-steamvr)

**Part II — ALVR installation, Quest 3, wireless and USB-C**

8. [Select a matching ALVR release or nightly](#8-select-a-matching-alvr-release-or-nightly)
9. [Prepare the Quest 3, Developer Mode and ADB](#9-prepare-the-quest-3-developer-mode-and-adb)
10. [Install the ALVR APK on the Quest 3](#10-install-the-alvr-apk-on-the-quest-3)
11. [Install the ALVR Linux streamer and run the wizard](#11-install-the-alvr-linux-streamer-and-run-the-wizard)
12. [Register the ALVR driver with SteamVR](#12-register-the-alvr-driver-with-steamvr)
13. [SteamVR launch options and NVIDIA GPU selection](#13-steamvr-launch-options-and-nvidia-gpu-selection)
14. [Connect ALVR wirelessly](#14-connect-alvr-wirelessly)
15. [Connect ALVR over wired USB-C](#15-connect-alvr-over-wired-usb-c)
16. [The known-smooth November 2026 settings](#16-the-known-smooth-november-2026-settings)
17. [Reference: daily wired and wireless startup](#17-reference-daily-wired-and-wireless-startup)

**Part III — Critical SteamVR fixes, deep diagnostics and complete recovery**

18. [The crucial compositor scheduling capability](#18-the-crucial-compositor-scheduling-capability)
19. [What our failing setup looked like](#19-what-our-failing-setup-looked-like)
20. [SteamVR error 303, fullscreen, DRM and Qt troubleshooting](#20-steamvr-error-303-fullscreen-drm-and-qt-troubleshooting)
21. [USB permission errors, discovery, and Searching for streamer](#21-usb-permission-errors-discovery-and-searching-for-streamer)
22. [ALVR desync, codecs, bitrate and frame timing](#22-alvr-desync-codecs-bitrate-and-frame-timing)
23. [A completely clean SteamVR purge and reinstall](#23-a-completely-clean-steamvr-purge-and-reinstall)
24. [OpenVR driver registry and compositor-wrapper diagnostics](#24-openvr-driver-registry-and-compositor-wrapper-diagnostics)
25. [Historical SteamVR depots: what we tried and why not to repeat it](#25-historical-steamvr-depots-what-we-tried-and-why-not-to-repeat-it)
26. [Detailed November troubleshooting timeline and lessons](#26-detailed-november-troubleshooting-timeline-and-lessons)

**Part IV — SteamVR games, overlays and UEVR modding**

27. [Test SteamVR-native games and Proton versions](#27-test-steamvr-native-games-and-proton-versions)
28. [Create ALVR and other Cinnamon desktop launchers](#28-create-alvr-and-other-cinnamon-desktop-launchers)
29. [Clean unwanted Cinnamon .desktop entries](#29-clean-unwanted-cinnamon-desktop-entries)
30. [WayVR window pinning and Twitch chat](#30-wayvr-window-pinning-and-twitch-chat)
31. [Optional Chatty Twitch chat client](#31-optional-chatty-twitch-chat-client)
32. [UEVR general prerequisites and how Proton prefixes work](#32-uevr-general-prerequisites-and-how-proton-prefixes-work)
33. [Satisfactory + Dortamur UEVR enhancements: complete setup](#33-satisfactory--dortamur-uevr-enhancements-complete-setup)
34. [Satisfactory: everyday startup reference](#34-satisfactory-everyday-startup-reference)
35. [GTA San Andreas Definitive Edition with UEVR](#35-gta-san-andreas-definitive-edition-with-uevr)
36. [How to change Proton and GE-Proton versions correctly](#36-how-to-change-proton-and-ge-proton-versions-correctly)
37. [Resident Evil 2 Remake with REFramework VR](#37-resident-evil-2-remake-with-reframework-vr)
38. [Final checklist, update protection and conclusion](#38-final-checklist-update-protection-and-conclusion)
39. [Sources, version notes and licence](#39-sources-version-notes-and-licence)

---

# Part I — Linux Mint and prerequisites

## 1. Acknowledgements and scope

This guide was created for playing PCVR on a Quest 3 from Linux Mint with a dedicated NVIDIA GPU, without needing Windows for the actual session. Credit goes to the ALVR and SteamVR teams, the UEVR/REFramework and WayVR developers, Dortamur's Satisfactory mod work, the Linux VR community, including DipiVR who was the first person to open my eyes to the reality of being able to play (and stream!) VR on Linux!

**Tested environment on 5 November 2026:** Linux Mint 22.3 Cinnamon/X11; Ryzen 7 9800X3D; Gigabyte X870E AORUS ELITE WIFI7 ICE; NVIDIA RTX 5080; proprietary NVIDIA 595.99.02; Steam installed natively with its Debian/Ubuntu path at `~/.steam/debian-installation`; SteamVR public build reporting 2.18.4; ALVR **nightly** streamer and matching Quest APK; Quest 3 via a USB-C cable; integrated AMD graphics disabled in BIOS during final tests. The final stream reported smooth movement at a 72 Hz starting point. 

**Terminology:** "SteamVR Connected" or ALVR "Server connected" does not prove video is streaming to the headset. Check what you actually see in the Quest 3. "Wired" means USB-C between Quest and PC, not merely having Ethernet between PC and router. ALVR may continue to discover the headset via Wi-Fi while streaming through USB.

**Safety rules:** Never start the Steam client or SteamVR with `sudo`; grant only narrowly scoped capabilities when needed. Don't paste commands with example version numbers or paths without adapting them. Before a destructive SteamVR purge, confirm the actual Steam root. Keep Steam games and ALVR data out of the deletion targets. Do not use old depot files for a new installation.

## 2. Prepare a Linux Mint installation USB

1. Download the **Cinnamon** edition of Linux Mint from https://www.linuxmint.com/download.php. The original guide targets **Mint 22.3**.
2. Verify the ISO's SHA-256 checksum against Linux Mint's published checksum; on Windows a file-hash checking app may be used, or a native hash tool on Linux/macOS.
3. Download balenaEtcher from https://etcher.balena.io/ or another trustworthy USB image writer.
4. Insert a USB flash drive of **at least 8 GB**. Back it up; writing the image erases it.
5. In Etcher, select the Mint ISO, select the correct USB device, flash it, and wait for verification.
6. Reboot, repeatedly tap **Delete** to enter the BIOS on the tested Gigabyte motherboard. Choose the USB stick as the boot target.
7. Save and exit with **F10**, boot the live Mint environment and run the installer.
8. To retain Windows, install Mint to a *different* designated drive/partition, and verify the disk you are about to format. The original guide suggested a separate NVMe device for Linux.

## 3. Install Linux Mint and configure storage

1. In the Mint installer, select the intended disk deliberately; double-check its capacity and partitions.
2. For the Mint filesystem, **ext4** is a straightforward choice.
3. Whole-disk encryption is optional. The original guide recommended it and warned against stacking separate home-directory encryption on top. Encryption has some performance cost, so do not claim it is literally free; assess your needs.
4. Additional game SSDs may use **ext4** or **btrfs**, and do not need to match the OS filesystem. For Linux game libraries prefer native Linux filesystems over NTFS, especially for Proton prefixes.
5. You can install VR games on a separate fast SSD/NVMe; they do not have to share Mint's disk. The original guide recommended NVMe for best loading and performance, but an SSD is not a universal VR requirement.
6. Complete Mint installation, reboot, remove the installer USB when asked, and sign into Cinnamon.

## 4. Update Mint and configure the firewall

Open Terminal. Check firewall defaults before enabling them:

```bash
sudo ufw enable
sudo ufw status verbose
```

It should say:
- Status: active
- Logging: on (low)
- Default: deny (incoming), allow (outgoing), disabled (routed)
- New profiles: skip


> Caution: If remotely administering a PC over SSH, allow SSH *before* enabling a deny-incoming firewall. ALVR's wizard can create its required rules later. Do not turn off the firewall as a general VR workaround.

Now update the distribution and reboot:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

## 5. Install the Nvidia Driver and Enable 32-bit Architecture

1. Open **Menu → Administration → Driver Manager**.
2. Select the supported "nvidia-driver-595-open (recommended)" option, apply changes and reboot. On the tested setup the driver was **595.99.02**. The old Mint guide used examples from branch 580, but do **not** install `libnvidia-gl-580` if your installed NVIDIA branch is 595.
3. Verify:

```bash
nvidia-smi
```

For activity while playing a VR game:

```bash
nvidia-smi dmon
```

4. Enable 32-bit architecture needed by many Steam/Proton components:

```bash
sudo dpkg --add-architecture i386
sudo apt update
```

5. When both the Ryzen integrated graphics and RTX 5080 are enabled, ALVR can list `NVIDIA` **and** `radv` and can report AMD VA-API support. This does not by itself prove AMD is rendering or encoding the VR stream. I opted to disable integrated graphics in BIOS, which simplified the detection message. Ensure both monitors are connected to the dedicated GPU first; use BIOS **Advanced Mode → Settings / IO Ports → Integrated Graphics → Disabled** if the option exists on your revision; save with F10. BIOS wording varies. If you keep the iGPU active, use explicit NVIDIA GPU selection only where needed (section 13).

**Expected on the tested GPU:** ALVR identified the NVIDIA RTX 5080 and supported H.264/HEVC profiles. A VA-API message `nvidia_drv_video.so ... va_openDriver() returns -1` is *not* proof NVENC is broken: NVIDIA NVENC does not need this VA-API driver. An integrated AMD VA-API encoder being detected is similarly not proof that ALVR's actual stream uses AMD.

## 6. Optional Mint hardening and terminal shortcuts

The original guide included optional AppArmor and unattended-update steps:

```bash
sudo apt install apparmor apparmor-utils unattended-upgrades
sudo systemctl enable --now apparmor
sudo dpkg-reconfigure unattended-upgrades
```

These are optional. AppArmor may already be present on Ubuntu-family systems. Review its policy impact before enabling changes, particularly for Steam and graphics software; the original guide's tests were done without adding AppArmor manually.

The original guide also described configuring Mint Terminal to paste with **Ctrl+V** rather than **Ctrl+Shift+V**: Terminal menu → Preferences → Shortcuts → enable shortcuts → change Paste to Ctrl+V. You can similarly change Copy, but remember **Ctrl+C normally interrupts terminal processes**, so remapping it may affect command-line work. Editors, tmux and other applications can capture keys themselves.

## 7. Install native Steam and a clean public SteamVR

**Do not use Flatpak or Snap Steam for this native SteamVR guide.** Valve recommends the native distribution/DEB installation because container packaging can break required DRM/display integration.

1. Install Steam using Mint's package manager or the official Steam DEB package. On many Mint systems:

```bash
sudo apt update
sudo apt install steam-installer steam-devices
```

2. Launch Steam normally from the Mint menu; sign in and let Steam self-update. Allow it to install its runtime components.
3. In Steam Library, enable **Tools** if SteamVR is hidden.
4. Find **SteamVR**. Open **Properties → Game Versions & Betas**, select **None / public**. Do not select beta or previous while reproducing this tested result.
5. Open **Properties → General → Launch Options** and **clear any launch options carried over from earlier installations**. These are stored in Steam's per-app settings and can survive a SteamVR uninstall.
6. Install SteamVR from Steam, let it finish and close SteamVR if Steam launches it automatically.
7. Confirm the installation location (tested root):

```bash
ls -ld "$HOME/.steam/debian-installation/steamapps/common/SteamVR"
```

8. **Before the first full VR test, check compositor scheduling permissions** in section 18. This was the key missing capability on the supposedly clean installation.

---

# Part II — ALVR installation, Quest 3, wireless and USB-C

## 8. Select a matching ALVR release or nightly

In the November 2026 troubleshooting session, ALVR **20.14.1** had persistent SteamVR shutdowns, desynchronisation and display problems. The user then tested a **newer official ALVR nightly** and installed its matching APK. That nightly eventually produced a smooth headset view after the SteamVR rebuild and scheduling fix. This is a tested combination, not proof that all nightlies are inherently stable.

1. Go to https://github.com/alvr-org/ALVR-nightly/releases/latest . For stable releases see https://github.com/alvr-org/ALVR/releases .
2. Download **both** artifacts from the **same release**: the Linux streamer archive (`alvr_streamer_linux.tar.gz`, or the current equivalent name) and the Android Quest client APK.
3. Do not pair an old PC streamer with a nightly Quest APK, or vice versa; protocol versions may differ.
4. Keep the streamer in its **own directory** rather than extracting it over the old ALVR 20.14.1 files. For example:

```bash
mkdir -p "$HOME/Applications/ALVR-nightly"
# In the folder containing the downloaded archive, adapt its filename if needed:
tar -xzf "$HOME/Downloads/alvr_streamer_linux.tar.gz" -C "$HOME/Applications/ALVR-nightly"
find "$HOME/Applications/ALVR-nightly" -type f -name alvr_dashboard -print
```

5. If the extracted archive contains a top-level `alvr_streamer_linux` folder, use that folder's `bin/alvr_dashboard` executable. **Do not guess the location; use `find`.**
6. The November tested install began from a folder similar to `~/Applications/alvr_streamer_linux`, whereas the older guide used `~/VRonMint/alvr_streamer_linux`. Both are fine as long as all paths and desktop launchers agree.
7. Once the matching nightly has been tested, remove old ALVR desktop shortcuts so you do not inadvertently launch 20.14.1.

## 9. Prepare the Quest 3, Developer Mode and ADB

1. Complete normal Quest 3 setup in the headset and Meta Horizon phone app.
2. In the Meta app, enable **Developer Mode** for the Quest 3 (headset settings → Developer Mode). You may need to complete Meta's developer-account setup first.
3. Connect Quest 3 to the PC with a data-capable USB-C cable and a working PC USB port. A charge-only cable will not work for ADB/streaming.
4. Install ADB through Linux Mint:

```bash
sudo apt update
sudo apt install adb
```

5. Test:

```bash
adb devices
```

6. Put on the Quest. Authorise USB debugging when prompted. Select **Always allow from this computer** if you trust this PC.
7. Your result should show a serial number followed by `device`, for example:

```text
List of devices attached
<your-device-serial>    device
```

8. If `adb` is not found, use the installed `adb` binary on your PATH. The older manual `~/platform-tools/adb` path was **not present** on the tested Mint system; `sudo apt install adb` fixed that immediately.
9. If `adb devices` initially shows `unauthorized`, accept the Quest's USB debugging request. If it shows `insufficient permissions for device`, **first unplug and reconnect the USB cable and tap the USB notification in the headset**; this alone solved the actual November problem. Do not assume immediately that new udev rules are needed.
10. Only if the permission failure persists, install standard Android udev support (package name depends on Mint repository availability):

```bash
sudo apt install android-sdk-platform-tools-common
sudo usermod -aG plugdev "$USER"
```

Log out and back in to activate group membership; verify with `id`. Reconnect the Quest, accept debugging and retry:

```bash
adb kill-server
adb start-server
adb devices
```

11. Never use `sudo adb` as the everyday fix. It can establish a second root-owned ADB daemon and complicate permissions.

## 10. Install the ALVR APK on the Quest 3

**Recommended:** Sideload using ADB from Linux Mint; simply copying the APK into the Quest's storage does not install it.

1. Download the **matching nightly client APK** to your PC's Downloads folder. Verify its actual name:

```bash
find "$HOME/Downloads" -maxdepth 1 -type f -iname '*.apk' -printf '%f\n'
```

2. With `adb devices` reporting `device`, run (replace filename with the *actual* APK):

```bash
adb install -r "$HOME/Downloads/ALVR-NIGHTLY-CLIENT.apk"
```

3. Expect `Performing Streamed Install` followed by **`Success`**. In the tested session the command succeeded.
4. If there is **only one** APK in Downloads you may use `adb install -r "$HOME/Downloads/"*.apk`, but do not use that wildcard if there are multiple APKs.
5. If installation returns `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, the installed ALVR may have a different signing certificate. First find the installed ALVR package name via `adb shell pm list packages | grep -i alvr`, note it, and only then uninstall that ALVR package (which can erase its app data); repeat `adb install`.
6. Inside Quest, find the installed ALVR client under the appropriate apps/unknown-sources area and open it. If the app is merely **"Searching for streamer"**, proceed through section 15's wired-connection steps rather than reinstalling the APK.
7. A file manager already installed on Quest can sometimes install an APK from Quest storage, but the Quest's built-in file browser may not permit it. ADB was simpler and worked here.

## 11. Install the ALVR Linux streamer and run the wizard

1. Use the nightly streamer extracted in section 8, not the older v20.14.1 binary.
2. Navigate into its directory and run the Dashboard, for example:

```bash
cd "$HOME/Applications/ALVR-nightly"
# If the archive extracted its bin directly here:
./bin/alvr_dashboard
# Or run the absolute path returned by `find` in section 8.
```

3. The Setup Wizard opens. Follow each step; at the firewall page click **Add firewall rules** and verify its success message. Use the wizard rather than randomly disabling UFW.
4. When migrating from old ALVR 20.14.1, the nightly may show `Session extrapolated successfully. Old session.json is stored as session_old.json`. This means it imported old settings; it is **not** an error.
5. During the actual November test, the user chose the wizard's **Reset Settings** button to eliminate older tuning and migration issues. To reproduce this fresh-start method, use **Reset Settings** deliberately, knowing it discards resolution, codec, bitrate, networking and other prior preferences.
6. Continue the wizard and reach the Devices/Dashboard screen. Review the **Wired Connection** switch and device trust list.
7. Check that the Dashboard shows the NVIDIA GPU, support for H.264 and HEVC, and the expected RTX 5080. If both `NVIDIA` and `radv` appear because the Ryzen iGPU is enabled, that alone is not an error.
8. On the **Connection** page, select **Wired Client Type = GitHub** when using the GitHub sideloaded Quest APK, and enable wired connection if USB is your target. If ALVR release UI wording changes, follow the official installation guide for that release.
9. The user saw `Server connected` in the Dashboard while the Quest still said "Searching for streamer". This only meant ALVR's SteamVR server process was connected; it did **not** yet prove a client stream. The USB reconnection/notification resolved the actual client connection.
10. In Dashboard Logs, `GPU supports H264 profile` and `GPU supports HEVC profile` are capability checks, not proof that particular video frames are being encoded and delivered.

## 12. Register the ALVR driver with SteamVR

1. In the ALVR Dashboard, follow the setup/driver-installation control for **Register ALVR driver** if offered by the nightly. Keep only the correct/current streamer registered; older ALVR 20.14.1 may remain in the OpenVR registry after installing a nightly in another folder.
2. With both closed, inspect:

```bash
cat "$HOME/.config/openvr/openvrpaths.vrpath"
```

3. The `external_drivers` array should contain the **driver directory matching the active ALVR nightly**. In the earlier test it was:

```json
"external_drivers": [
  "/home/freebird/Applications/alvr_streamer_linux/lib64/alvr"
]
```

That is an **example from the old installation**, not a path to copy blindly. If you install the nightly elsewhere, use the nightly's actual `lib64/alvr` directory and ALVR's own registration process.
4. The ALVR driver manifest should resemble:

```json
{
  "alwaysActivate": true,
  "name": "alvr_server",
  "redirectsDisplay": true,
  "hmd_presence": ["*.*"]
}
```

5. **Do not change `redirectsDisplay` to `false`** just because SteamVR prints a direct-mode warning. The tested manifest was correctly advertising ALVR's redirected display.
6. To isolate crashes temporarily, close SteamVR and ALVR, then remove external drivers **only as a diagnostic**, after making an optional backup of this *small registry file*:

```bash
cp "$HOME/.config/openvr/openvrpaths.vrpath" \
   "$HOME/.config/openvr/openvrpaths.vrpath.before-test"
python3 - <<'PY'
import json
from pathlib import Path
p = Path.home() / '.config/openvr/openvrpaths.vrpath'
data = json.loads(p.read_text())
data['external_drivers'] = []
p.write_text(json.dumps(data, indent=2) + '\n')
PY
```

7. SteamVR should then remain open with **Headset not detected**, as it did in the November isolation test. This demonstrates that SteamVR by itself survives, but does **not** prove the entire ALVR driver is defective. Restore with:

```bash
cp "$HOME/.config/openvr/openvrpaths.vrpath.before-test" \
   "$HOME/.config/openvr/openvrpaths.vrpath"
```

Or re-register the correct nightly driver from the ALVR Dashboard. Do not leave the driver disabled when you actually want to stream.

## 13. SteamVR launch options and NVIDIA GPU selection

ALVR's Linux troubleshooting guide recommends a **`vrmonitor.sh` wrapper** because SteamVR's normal container/runtime launch can break the ALVR driver. The working command differs by native Steam installation path.

1. In Steam Library, right-click **SteamVR → Properties → General → Launch Options**.
2. If the ALVR nightly warns you to insert the wrapper, enter this **single line** for the tested Mint Steam layout:

```text
/home/freebird/.steam/debian-installation/steamapps/common/SteamVR/bin/vrmonitor.sh %command%
```

3. Replace `freebird` with your actual username or use the absolute path reported on your own system. **Do not put `~` inside an unexpanded path and assume Steam expands it correctly.**
4. For systems with both AMD integrated graphics and a dedicated NVIDIA GPU, ALVR may recommend **this longer line instead**:

```text
__GLX_VENDOR_LIBRARY_NAME=nvidia __NV_PRIME_RENDER_OFFLOAD=1 VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json /home/freebird/.steam/debian-installation/steamapps/common/SteamVR/bin/vrmonitor.sh %command%
```

5. For games only when you must force the NVIDIA GPU, use:

```text
__GLX_VENDOR_LIBRARY_NAME=nvidia __NV_PRIME_RENDER_OFFLOAD=1 VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json %command%
```

6. The user eventually disabled the AMD integrated GPU in BIOS. ALVR then reduced its warning to the **shorter** `vrmonitor.sh` line.
7. When diagnosing a damaged SteamVR install, **clear old launch options first**; Steam stores them separately from SteamVR's own files, so they survive uninstall. After installing clean SteamVR, add the ALVR wrapper *only if ALVR requests it*.
8. Optionally launch Steam from a terminal for diagnostics:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia steam
```

`PULSE_LATENCY_MSEC=60 SDL_AUDIODRIVER=pulseaudio` were experimented with during troubleshooting, but they affect audio paths; they were **not** shown to cure the headset stutter or error 303. Likewise, don't globally add the ALVR driver's directory to `LD_LIBRARY_PATH`; this can create library conflicts with Steam's runtime.
9. To enable the OpenXR runtime used by ALVR/SteamVR games, open the SteamVR desktop popup → hamburger menu → **Settings → OpenXR → Current OpenXR Runtime = SteamVR**.

## 14. Connect ALVR wirelessly

The original guide retained a wireless workflow, though the November **successful** result was USB wired, not Wi-Fi.

1. Ideally connect the PC to the router via Ethernet and the Quest 3 via Wi-Fi 5 GHz/6 GHz to the same LAN.
2. Start native Steam on Mint.
3. Start the matching ALVR client in Quest 3 **without** USB-C attached.
4. Launch the ALVR Dashboard on Mint.
5. In **New Wireless Devices**, find the Quest's changing hostname, for example `4925.client` or `3926.client.local.`, and click **Trust** if it is the right device.
6. Configure a moderate wireless bitrate. The original guide used 200–300 Mbps on good Wi-Fi, but this may be much too high for some networks: begin around **50–100 Mbps** and scale based on measured stability.
7. Connect from Quest; wait until the client leaves "Searching for streamer" and SteamVR appears in-headset. Click **Launch SteamVR** manually if auto-launch is disabled.
8. Do not assume a Wi-Fi discovery entry implies the **active video connection** is wireless. USB clients and mDNS discovery can coexist; inspect ALVR's active session and USB state.


## 15. Connect ALVR over wired USB-C

This is the wired USB-C connection procedure that ultimately worked on Linux Mint 22.3 with the Quest 3 and ALVR nightly in November 2026.

### CRITICAL — Authorise the Quest 3 USB Connection Every Time

**DO NOT SKIP THE USB NOTIFICATION PROCEDURE. IT WAS VITAL TO GETTING MY WIRED ALVR CONNECTION WORKING RELIABLY.**

Every time you connect or reconnect your Quest 3 using USB-C, check the headset's notifications and authorise the USB connection before attempting to stream.

### Complete Step-by-Step Connection Procedure

1. **Launch Steam on Linux Mint.** Use the native Steam installation and launch it normally, never with `sudo`.

2. **Launch the ALVR nightly Dashboard** on Linux Mint. Make sure the streamer version matches the ALVR nightly APK installed on your Quest 3.

3. **Check ALVR's wired connection settings:**
   - Open **Devices** and ensure **Wired Connection** is enabled.
   - Open **Settings → Connection** and set **Wired Client Type** to **GitHub**, assuming you installed the Quest APK downloaded from GitHub.
   - Ensure your Quest 3 is listed as a trusted device, or trust it when prompted.

4. **Connect the Quest 3 to your PC** using a working USB-C data cable and USB port.

5. **Immediately put on the Quest 3 headset and open its Notifications panel.**

6. **Find the USB connection notification** indicating that the headset has been connected to a computer.

7. **Click the USB notification and allow your computer to access the Quest 3's files.** This is an essential step in the connection procedure that successfully worked for me.

8. **Return to the Linux Mint desktop and check the file manager.** A file manager window should open showing the Quest 3's internal storage. If no window opens automatically, open your file manager manually and check whether the Quest 3 is available under connected devices. Confirm that you can browse its storage.

9. **If the Quest 3 asks you to allow USB debugging, accept the request.** You can select **Always allow from this computer** if you trust your PC.

10. **Verify ADB connectivity** by opening a Linux Mint terminal and running:

    ```bash
    adb devices
    ```

    The expected output resembles:

    ```text
    List of devices attached
    YOUR_QUEST_SERIAL_NUMBER    device
    ```

    The important part is the word `device`. If the status is `unauthorized`, accept the USB debugging prompt inside the headset.

11. **Launch the ALVR nightly client inside the Quest 3.**

12. **Check the ALVR Dashboard on your PC.** If the Quest 3 appears as an untrusted device, trust it. Verify that the wired connection is enabled and the headset is detected.

13. **Launch SteamVR** using the ALVR Dashboard's **Launch SteamVR** button, or connect through the headset's ALVR client as appropriate.

14. **Wait for the Quest 3 to establish its streaming connection.** The ALVR client should leave the **Searching for streamer** screen and display SteamVR inside the headset.

15. **Confirm the connection is genuinely working:**
    - SteamVR is visible inside the Quest 3.
    - Head movements are reflected smoothly in VR.
    - Both Quest 3 controllers are detected and respond correctly.
    - ALVR's streaming statistics indicate that video is being delivered.

    **IMPORTANT:** ALVR reporting `Server connected`, or SteamVR displaying a green headset outline on the desktop, does not necessarily mean the Quest 3 is receiving video.

### If the Wired Connection Fails

During my November 2026 testing, ADB displayed the following error:

```text
adb: error: insufficient permissions for device: missing udev rules?
user is in the plugdev group
```

Despite the error mentioning missing udev rules, **I did not need to install additional udev packages to resolve this particular failure.**

The solution was:

1. Close the ALVR client inside the Quest 3.
2. Unplug the USB-C cable from the Quest 3.
3. Reconnect the USB-C cable.
4. **Put on the Quest 3 and open its Notifications panel.**
5. **Click the USB connection notification and authorise file access again.**
6. Return to Linux Mint and confirm the Quest 3's storage is accessible through the file manager.
7. Accept any USB debugging request inside the Quest.
8. Run:

   ```bash
   adb devices
   ```

9. Confirm that the Quest 3 appears with the status `device`.
10. Reopen the ALVR client inside the headset and reconnect the streaming session.

**This procedure restored USB access and allowed ALVR to establish its wired streaming connection successfully.**

If the problem persists after following these steps, check the USB cable, port, ADB authorisation and ALVR logs before changing SteamVR or NVIDIA settings.

### Important Technical Notes

**USB notification and file access:** During my testing, accepting the Quest 3's USB notification was essential to restoring the working connection. Repeat this check every time the USB-C cable is connected or reconnected, whenever the headset presents the notification.

**File manager access versus ADB:** Being able to browse Quest 3 storage in Linux Mint confirms USB file-transfer access. Running `adb devices` and receiving `device` separately confirms ADB authorisation. Neither check alone guarantees that ALVR is streaming video, but both are useful connection diagnostics.

**Wired versus wireless discovery:** ALVR may occasionally display a numbered wireless device such as `3926.client.local.` even when your Quest 3 is physically connected over USB-C. This does not automatically mean the video stream has switched to Wi-Fi. ALVR's wired connection may appear as `client.wired`.

**Manual ADB reverse forwarding:** During troubleshooting, I attempted:

```bash
adb reverse tcp:9943 tcp:9943
```

However, ADB reported insufficient permissions at that moment. After reconnecting USB-C and accepting the Quest's notification, ALVR connected successfully without any confirmed need for manual port forwarding.

**Therefore, the `adb reverse` command is NOT a required step in this tested wired ALVR setup.**

**SteamVR and ALVR troubleshooting:** If the Quest 3 connects but SteamVR is severely stuttering, first consult Section 18 to check the SteamVR compositor's `cap_sys_nice=eip` scheduling capability before changing bitrates, codecs, drivers or SteamVR installations.

### Daily Connection Reminder

**EVERY TIME YOU CONNECT THE QUEST 3:**

**USB-C cable → Quest 3 Notifications → Click USB notification → Allow file access → Confirm Quest 3 appears in Linux Mint's file manager → Accept USB debugging if prompted → Verify ADB → Open ALVR → Connect to SteamVR.**

This is the procedure that worked for me on Linux Mint 22.3.


## 16. The known-smooth November 2026 settings

The following is the best **reproducible starting point** from the tests, not a claim of optimum visual quality for every game:

| Setting | Tested starting point | Notes |
| --- | --- | --- |
| Linux Mint | 22.3 Cinnamon X11 | Tested distro/session |
| GPU | RTX 5080, driver 595.99.02 | Ryzen iGPU disabled during final test; optional |
| Steam | Native DEB/Mint install | Not Flatpak/Snap |
| SteamVR | Fresh public **2.18.4** | Not manually mixed with older depots |
| ALVR | Official nightly on PC and matching Quest APK | Not v20.14.1 mixed with nightly |
| Connection | Wired USB-C | GitHub wired client type, debugging authorised |
| Protocol | **TCP** | More stable in the reported trial |
| Codec | **H.264** | HEVC also tested, but H.264 had lower measured encode/decode latency |
| Bitrate | **100 Mbps constant** | The tests used approximately 100 Mbps; quality can be raised after stability |
| Refresh rate | **72 Hz** | Reported 72 FPS after connection |
| Render resolution | Start with ALVR default/Medium; SteamVR 100% | Avoid starting at 250–300% until frame pacing is stable |
| SteamVR scheduling | `cap_sys_nice=eip` on `vrcompositor-launcher` | Restored after installing fresh SteamVR |
| SteamVR launch options | ALVR-recommended `vrmonitor.sh` wrapper | Apply when Dashboard requests it |

In an earlier 100 Mbps experiment, **HEVC** produced about **55 ms total latency**, **5.38 ms encoder latency**, **3.81 ms transport latency**, **14.43 ms decoder latency**. **H.264** at roughly 100 Mbps produced **51 ms total**, **3.17 ms encoder**, **3.18 ms transport**, **9.41 ms decoder**. H.264 reduced decoder latency by about 5 ms, **but stuttering still existed at that point**. Only after rebuilding SteamVR and restoring the compositor scheduling permission did the user report truly smooth VR. No after-fix detailed statistics screenshot was supplied.

The old v1.2 **1,000 Mbps** recommendation and **250%/300%** SteamVR resolution recommendations were historical experiments, **not** demonstrated stable in the November 2026 recovery. Test increases carefully, one parameter at a time, and watch headset motion smoothness as well as codec latency/FPS.

## 17. Reference: daily wired and wireless startup


**CRITICAL USB-C REMINDER:** Every time you connect or reconnect the Quest 3, put on the headset, check Notifications, and click the USB connection notification to allow file access. Confirm that Linux Mint can access the Quest 3's storage through its file manager. Accept any USB debugging prompt and verify `adb devices` reports `device` before troubleshooting ALVR. This procedure was essential to restoring our working wired connection.


**Wired — recommended proven path**

1. Boot Mint; ensure Quest is charged and the data-capable USB-C cable is working.
2. Open Steam normally (not as root).
3. Open the ALVR **nightly** Dashboard.
4. Ensure Wired Connection is ON and Client Type is GitHub.
5. Attach Quest USB-C and acknowledge the Quest USB/debugging notification.
6. If uncertain, run `adb devices` and confirm `device`.
7. Launch the ALVR nightly client in the Quest.
8. Trust the headset in Dashboard if requested. Launch SteamVR using the ALVR button if auto-launch is disabled.
9. Confirm a proper SteamVR scene **inside** Quest and that controllers respond.
10. Begin with TCP, H.264, 100 Mbps, 72 Hz. If smooth, only then tune image quality.
11. If shaking returns after a SteamVR update, check section 18 **before** changing video settings.

**Wireless — optional**

1. Put PC and Quest on the same network, with Ethernet to PC recommended.
2. Start Steam, the ALVR nightly Quest client, and the ALVR nightly Dashboard.
3. Trust the detected Quest hostname under New Wireless Devices.
4. Reduce bitrate from cabled aspirations to what the wireless LAN can actually sustain.
5. Connect, manually Launch SteamVR if needed and confirm the in-headset scene.
6. Keep `client.local` discovery messages separate from the actual active streaming transport.

---
# Part III — Critical SteamVR fixes, deep diagnostics and complete recovery

## 18. The crucial compositor scheduling capability

**Do not skip this section.** In the November 2026 investigation, SteamVR kept reporting failure to raise the priority of its compositor threads, and a fresh reinstall still lacked the file capability necessary for this operation.

The SteamVR compositor log contained repeated lines like:

```text
RtkitSetThreadPriority(0, -10, ..., vrcompositor): MakeThreadHighPriority failed
Could not get pidns: pidns required but no pidfd provided
Original OS function setpriority error: 13
Failed to set thread (..., vrcompositor) priority
```

The same log also contained:

```text
Direct mode: enabled
Headset is using driver direct mode
Compositor render thread started
```

**Interpretation:** The compositor could render but could not consistently obtain real-time/high scheduling priority. VR needs predictable frame timing. Losing that privilege is a *plausible* explanation for the shaking despite 72 FPS readings; our final test showed smooth movement after a clean SteamVR install and the capability fix.

**Step A — Inspect** (SteamVR closed):

```bash
getcap "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

If **no output**, no capabilities were recorded on that file. In the user's first clean reinstall, it was empty.

**Step B — Restore**:

```bash
sudo setcap cap_sys_nice=eip \
  "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

**Step C — Verify**:

```bash
getcap "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

Expected:

```text
/home/YOUR_USERNAME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher cap_sys_nice=eip
```

Then restart SteamVR and test normal head movements **at the same codec, bitrate and refresh rate**. If the compositor still fails to elevate threads, review the new log (below); the presence of the file capability alone does not guarantee the runtime can use it.

**Never use `sudo steam` or `sudo vrmonitor`** as a substitute. The setcap command grants a capability to one launcher binary and may need reapplying if Steam updates/replaces it. Be aware Linux capabilities increase that executable's privileges; only grant them to the authentic SteamVR binary at the path you have checked.

**Find the latest priority problems:**

```bash
grep -iE 'RtkitSetThreadPriority|MakeThreadHighPriority|setpriority|Failed to set thread' \
  "$HOME/.steam/debian-installation/logs/vrcompositor.txt" | tail -n 60
```

**Watch for successful compositor start:**

```bash
grep -iE 'compositor render thread started|Direct mode: enabled|Failed to start compositor' \
  "$HOME/.steam/debian-installation/logs/vrcompositor.txt" | tail -n 30
```

## 19. What our failing setup looked like

This section preserves the **actual symptoms and commands** we used, so readers can identify their failure rather than blindly reinstalling packages.

**Observed on native SteamVR + ALVR 20.14.1:**

1. SteamVR started and quit almost immediately **only when the ALVR driver was registered**.
2. Removing ALVR's path from `external_drivers` let SteamVR stay open, showing **Headset not detected**.
3. Restoring the ALVR driver made the failure recur. That pointed to their interaction but did not identify the root cause.
4. SteamVR 2.17.10 sometimes failed with `VRInitError_Compositor_CannotDRMLeaseDisplay` after searching for a 3712x1920 direct display and seeing only the PC's monitors.
5. SteamVR 2.18.4 had at other times successfully started the compositor. We therefore did **not** establish that NVIDIA's display driver was fundamentally unusable.
6. The Quest sometimes displayed a 3D Steam interface with no working controllers; sometimes it displayed only **Searching for streamer**, while the Dashboard said **Server connected**.
7. ALVR sent countless `Desync detected. Attempting recovery.` warnings on the earlier stack.
8. After ALVR nightly connected and sent frames, the image was badly shaky at anything resembling decent bitrate. Changing TCP/HEVC/H.264 reduced codec latency but didn't cure the shaking.
9. The compositor log then exposed repeated high-priority thread scheduling errors.
10. A **clean public SteamVR reinstall plus `cap_sys_nice=eip`** finally resulted in reported smoothness.

Logs used during diagnosis:

```bash
# Current/most recent SteamVR compositor errors
grep -iE 'fullscreen|direct.mode|display|compositor|failed|error' \
  "$HOME/.steam/debian-installation/logs/vrcompositor.txt" | tail -n 60

# SteamVR server shutdown/disconnect history
grep -iE 'shutdown|exit|failed|error|disconnect' \
  "$HOME/.steam/debian-installation/logs/vrserver.txt" | tail -n 80

# SteamVR run / selected GPU
nvidia-smi
```

To capture Steam's terminal output, **fully exit Steam first** and launch it in a terminal:

```bash
steam
```

If testing PRIME/NVIDIA selection with integrated graphics enabled, you may instead use:

```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia steam
```

The user's terminal output was important because the SteamVR subprocess, not the main Steam client, emitted missing-library and runtime error lines.

## 20. SteamVR error 303, fullscreen, DRM and Qt troubleshooting

### A. "A key component of SteamVR isn't working correctly" — (303)

1. Note the **exact** error number rather than assuming every "key component" message is identical. In this session it was **303**.
2. The headset sometimes still displayed Steam's VR interface. Therefore the stream was not necessarily wholly dead.
3. Check compositor and server logs from the same attempt, especially `vrcompositor.txt` and `vrserver.txt`.
4. In **Steam → Settings → Interface**, if **Use experimental SteamRT3 Steam Client** is enabled, turn it **off** for this controlled test and restart Steam. In this case it was already **off** when the error occurred, so it **was not established as the cause**. Do not enable it to fix 303.
5. If the ALVR driver is registered and SteamVR crashes, perform the reversible registry isolation from section 12. A surviving no-headset SteamVR session narrows the issue to the interaction; it is not reason to reinstall NVIDIA indiscriminately.
6. Check the SteamVR wrapper launch option required by ALVR and the Steam runtime logs. The user tried both with and without it during diagnosis. The final configuration used the ALVR-recommended approach.
7. If the installation has been mixed with older depots, don't try to debug the mixture forever; use the clean procedure in section 23.

### B. "Headset error: Enable fullscreen mode" / compositor not fullscreen

1. This error can occur on Linux even when a Quest is a streamed/virtual display. **Do not maximise a random desktop window or change physical monitor topology as the first response.**
2. Check for:

```text
Direct mode: enabled
Headset is using driver direct mode
Compositor render thread started
```

3. The final log contained these successful messages despite the earlier fullscreen warning. It also contained compositor priority errors, which became our stronger diagnostic lead.
4. If you instead see `Failed to start compositor: VRInitError_Compositor_CannotDRMLeaseDisplay`, inspect the current runtime/driver configuration, check installed NVIDIA Vulkan support and avoid assuming ALVR's `redirectsDisplay=true` is incorrect. The old 2.17.10 build failed this way during our experiments, whereas 2.18.4 also had successful compositor starts.

### C. Missing `libQt5Multimedia.so.5`

The Steam terminal showed:

```text
vrmonitor: error while loading shared libraries: libQt5Multimedia.so.5:
cannot open shared object file: No such file or directory
```

Check first:

```bash
ldconfig -p | grep libQt5Multimedia.so.5
```

If empty on Mint/Ubuntu, install the missing dependency:

```bash
sudo apt update
sudo apt install libqt5multimedia5
```

This was **actually installed** and fixed the missing-library condition, but **did not by itself stop SteamVR quitting**. It is a dependency fix, not a proven solution for the entire ALVR problem.

### D. Other warnings in Steam's terminal

We also saw Qt OpenSSL unresolved function messages (`CRYPTO_num_locks`, `SSL_library_init`), a `LegacySteamRuntime compat tool not found` fallback message, and cosmetic `libpng`/theme warnings. Those messages **were not proven to be the primary crash cause** and should not trigger risky global `LD_LIBRARY_PATH` changes. The `vrmonitor.sh` path and native Steam runtime matter more for ALVR compatibility.

### E. The "helper app ... run as admin" popup

The user clicked **SteamVR → Developer → Disable Power Management**, then saw a helper failure telling them to run as admin. That USB/power-management tool is not a useful normal procedure for an ALVR Quest 3 connection on Mint. **Do not run SteamVR as root** to satisfy it, and don't confuse it with the compositor priority issue.

## 21. USB permission errors, discovery, and Searching for streamer

**Actual error observed:**

```text
adb: error: insufficient permissions for device: missing udev rules?
user is in the plugdev group
```

Although the error points toward udev, on this PC it was transient: **unplugging USB, plugging it back in, and clicking the USB notification inside the Quest 3 fixed it**. The user then confirmed "fully connected and it's working" without needing the proposed extra package.

**Ordered test sequence:**

1. Inspect `adb devices`. If it says `device`, don't install extra packages just because the headset is still searching.
2. If permission error/unauthorized, replug USB-C and accept the headset notification/debugging prompt.
3. Retry `adb devices`.
4. If still broken, restart ADB:

```bash
adb kill-server
adb start-server
adb devices
```

5. Only then check group membership and udev packages:

```bash
id
sudo apt install android-sdk-platform-tools-common
```

6. Log out/in if you had to add `plugdev`; reconnect and re-authorise USB.
7. Ensure PC-side ALVR Wired Connection is ON and Client Type is GitHub when using a GitHub APK.
8. If Quest still says "Searching for streamer", do not interpret Dashboard's `Server connected` as proof the Quest client is connected. Look for a *client streaming session*, a visible in-headset image and actual streaming statistics.
9. A changing wireless-discovery name such as `3926.client.local.` can appear even with wired USB connected. It is generally a discovery entry, not automatic proof that ALVR switched video transport. Only remove/disallow it if you have identified it and intentionally want wired-only pairing.
10. The tried manual reverse command was:

```bash
adb reverse tcp:9943 tcp:9943
```

It failed because ADB lacked access at that moment, and normal wired ALVR connected later after USB reconnection. **It was NOT established as necessary.**

## 22. ALVR desync, codecs, bitrate and frame timing

### A. Why the original graphics felt bad

The earlier ALVR setup logged repeated `Desync detected. Attempting recovery` messages. SteamVR's interface felt shaky as bitrate approached a visually acceptable level, even after the nightly streamer connected successfully.

The user's screenshot showed approximately **72 FPS** at both ends and **3–4 ms USB transport latency**, but with frame-timing variation. An average FPS counter can hide periodic bad frames. A fast RTX 5080 and a good USB cable do not guarantee a smooth compositor if its render threads fail priority scheduling.

### B. Our controlled video tests

1. Use the same 72 Hz, 100 Mbps and render resolution while changing one encoder/codec parameter at a time.
2. Set protocol **TCP** for the wired test. The user reported this was less stuttery than before.
3. Try **HEVC** (same name as H.265). HEVC at 100 Mbps gave about 14.43 ms decode latency and 55 ms total in one screenshot.
4. Try **H.264**. At 100 Mbps it reduced decoder latency to ~9.41 ms and total to ~51 ms, but **severe stutter persisted**.
5. **AV1** is hardware-supported by the RTX 5080 and the Quest 3 XR2 Gen 2. This alone does not make it the best option. We discussed testing 60 Mbps AV1 but did not verify it as the final smooth codec.
6. Once SteamVR was rebuilt cleanly and priority was restored, the headset was reported smooth. Don't claim the codec change alone caused that breakthrough.

### C. Video settings hierarchy

**First:** get SteamVR stable, the headset connected, and `cap_sys_nice` present.  
**Second:** establish stable 72 Hz at H.264, TCP, ~100 Mbps.  
**Third:** check controller tracking and a real game.  
**Fourth:** raise bitrate and rendering resolution gradually while watching ALVR statistics.

The original v1.2 guide's settings are preserved here as **historical quality experiments**, not a universal preset:

- Presets: Medium resolution, 72 Hz, Quality encoder preset, Light foveation, H.264.
- Video: Passthrough Off; Constant bitrate; Adapt to framerate Off; history size 256; image corruption fix Off; foveated encoding On; colour correction Off; buffering 3, optionally 4 or 5 for microstutter; software decoder Off; transcoding/emulated view scales 1.0; client foveation/post-processing/upscaling Off.
- Encoder configuration: Quality; VBAQ/CAQ Off; H.264 High profile; CAVLC; filler data Off; 10-bit Off; full-range colour On; gamma default 1.0; others default.
- Connection: client discovery On; wired client autolaunch On.
- Extra: open/close SteamVR with ALVR dashboard On was a past preference; in our November session it was **Off**, and the user successfully launched SteamVR manually. Either can work; neither was proven as the stutter fix.
- Historical bitrate: the old guide proposed **800–1,000 Mbps over USB** and **200–300 Mbps wireless**, but those settings were not verified after November's fix and can overwhelm some codec/USB/network configurations.
- Historical SteamVR resolution: **250%** as an all-games starting recommendation and **300%** for GTA in the original guide. Now start at **100%**; increase only after stable frametimes. Higher percentages dramatically increase rendered pixel count.
- Optional ALVR render-scale experimentation: around 0.9 for performance or 1.1–1.2 for clarity was older advice; use only after confirming the stable baseline.

### D. Statistics to inspect

Within ALVR's nightly Dashboard, enable or view its streaming statistics as supported by your version. Compare **Streamer FPS, Client FPS, Encoding latency, Transport latency, Decoding latency, Total latency and frame/packet variation**. If the transport stays ~3 ms, changing a good USB cable is unlikely to address compositor thread errors. If decoder latency spikes, test another codec and slightly lower bitrate. If compositor thread errors remain, return to section 18.

## 23. A completely clean SteamVR purge and reinstall

**This was the successful recovery route.** Use it only if the installation is compromised by failed experiments, mismatched SteamVR builds, extra compositor wrappers, or persistent errors after simpler fixes.

> **Destructive operation:** The following deletes **SteamVR** installation files, logs/configuration and caches at specific paths. It does not intend to delete other Steam games or ALVR. Review every variable before executing, especially on systems using a non-default Steam library. If you want a backup, make one yourself before deletion; the original tester expressly chose *no backup*. **Do not paste a broad `rm -rf ~/.steam` command.**

**A. Uninstall in Steam**

1. Steam Library → right-click **SteamVR → Manage → Uninstall**.
2. Wait for uninstall to complete.
3. Go to SteamVR **Properties → Game Versions & Betas** and remember to choose **None / public** when reinstalling.
4. Close the Steam client completely via **Steam → Exit**.
5. Close ALVR Dashboard and the Quest ALVR client.

**B. Purge the specifically named remnants**

```bash
STEAM="$HOME/.steam/debian-installation"

# Only proceed if this is your actual native Steam root.
if [ ! -d "$STEAM/steamapps" ]; then
    echo "Native Steam installation not found: $STEAM"
else
    rm -rf -- \
        "$STEAM/steamapps/common/SteamVR" \
        "$STEAM/steamapps/common/SteamVR.old" \
        "$STEAM/steamapps/common/SteamVR-Nov2026"

    rm -rf -- "$STEAM/steamapps/shadercache/250820"
    rm -f  -- "$STEAM/steamapps/appmanifest_250820.acf"

    # Remove historical SteamVR depots previously downloaded via Steam Console.
    rm -rf -- \
        "$STEAM/ubuntu12_32/steamapps/content/app_250820" \
        "$STEAM/steamapps/content/app_250820"

    # SteamVR-specific user settings only.
    rm -f -- \
        "$STEAM/config/steamvr.vrsettings" \
        "$HOME/.local/share/Steam/config/steamvr.vrsettings"

    echo "SteamVR files and settings cleaned."
fi
```

The actual user ran that block and got `SteamVR files and settings cleaned.`

**C. Do not delete the entire OpenVR registry**

The file `~/.config/openvr/openvrpaths.vrpath` is separate from SteamVR's app files and can still register ALVR. Inspect it after installing the new nightly and re-register its driver if necessary. Don't delete an unrelated runtime registration indiscriminately.

**D. A launch-options trap we discovered**

After the purge, SteamVR's **old launch option was still visible** in Steam. This did **not** mean that SteamVR's directory survived: Steam stores per-app launch options elsewhere in the Steam client configuration. Therefore:

1. Open Steam.
2. Right-click SteamVR → **Properties → General → Launch Options**.
3. **Delete everything** in the field before the clean test.
4. Keep Steam's own other game settings intact; don't wipe Steam's full `config` directory.

**E. Reinstall clean public SteamVR**

1. Steam Library → SteamVR → **Properties → Game Versions & Betas → None/public**.
2. Click Install. Let Steam download the complete installation. No manual depot copying.
3. Do **not** start ALVR yet. Check the compositor launcher exists:

```bash
ls -l "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

4. Check the scheduling capability:

```bash
getcap "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

5. **In the successful November run this was empty even on the new install.** Apply:

```bash
sudo setcap cap_sys_nice=eip \
  "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

6. Verify `getcap` prints `cap_sys_nice=eip`.
7. Open the **matching ALVR nightly Dashboard**. If it requests the `vrmonitor.sh` launch option, add the appropriate full absolute line (section 13).
8. Launch SteamVR and connect Quest over USB-C, acknowledge the headset notification, and verify ADB if necessary.
9. Keep test settings **H.264, TCP, 100 Mbps, 72 Hz** for a fair comparison.
10. Move your head gently in SteamVR. In the actual session **this was the moment the user reported the image was finally smooth**.
11. Only now re-enable optional overlays, custom render scaling, additional game settings, and quality tuning one at a time.

**F. Confirm no older binaries accidentally survived**

```bash
find "$HOME/.steam/debian-installation/steamapps/common/SteamVR" -type l -ls
```

A normal SteamVR install may legitimately use symlinks; do **not** delete every symlink just because this prints something. In our manually assembled old installation, one special link redirected `bin/linux64/vrcompositor` to ALVR's compositor wrapper. For a fresh installation, trust Steam's own files rather than reusing our hand-assembled setup.

**G. After subsequent updates**

Steam can replace the executable and remove the file capability. Re-run `getcap` after updates or if shaking returns. Do **not** automatically purge again; check the capability first.

## 24. OpenVR driver registry and compositor-wrapper diagnostics

This documents the exact rabbit hole we explored; it is **not** part of normal installation.

### A. The OpenVR registry

```bash
cat "$HOME/.config/openvr/openvrpaths.vrpath"
```

The investigated file included fields `config`, `external_drivers`, `log`, `runtime`, and `version`. SteamVR correctly identified `ActualHMDDriver = alvr_server` when ALVR was registered.

A prior ALVR Dashboard tried to access:

```text
~/.local/share/Steam/config/steamvr.vrsettings
```

but on this native Mint install the actual configuration was:

```text
~/.steam/debian-installation/config/steamvr.vrsettings
```

During troubleshooting a symlink was added so ALVR could locate the settings. This can be a valid workaround **only if paths truly differ**; it wasn't shown to solve the stutter. Prefer ALVR's current registration and runtime scripts over legacy manual symlinks.

### B. Driver binary dependency

We investigated:

```text
.../lib64/alvr/bin/linux64/driver_alvr_server.so
.../lib64/alvr/bin/linux64/libopenvr_api.so
```

`ldd` on the driver library showed `libopenvr_api.so => not found` without a suitable search path. We launched Steam with the ALVR directory prepended to `LD_LIBRARY_PATH`; **that did not solve the problem** and can cause other Steam runtime conflicts. Do not make global `LD_LIBRARY_PATH` changes just because `ldd` on a plugin reports a dependency absent from the standalone search environment.

### C. Compositor symlink and hash experiment

During the attempted July build we found:

```text
bin/linux64/vrcompositor -> /home/freebird/Applications/alvr_streamer_linux/libexec/alvr/vrcompositor-wrapper
```

Both the ALVR wrapper file and the downloaded July depot's `vrcompositor` showed the same 4.7 MB size, then **identical SHA-256**:

```text
1cf03dcee72b16ec44a3ff6efcdd4695ee4eb2d6473d01657bfa582e25cc2ff5
```

Therefore file size/symlink appearance alone **did not prove an ALVR compositor replacement bug**. We copied the July file to replace the symlink but did not establish that as the fix. The eventual clean SteamVR installation was preferable.

### D. The missing symbol hypothesis

We tried:

```bash
readelf -Ws \
  "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor" \
  | grep -c '_ZN13CRenderThread11UpdateAsyncEv'
```

It returned `0`. This alone is **not proof of incompatibility**; compiled binaries can omit or strip symbol tables. We also searched the compiled ALVR installation for `Desync detected` and `RequestDriverResync` source-like strings and got no output, which does not establish whether a patch is present. The decision to try a matching ALVR nightly was reasonable, but the tested major recovery was still the clean SteamVR + priority permission combination.

## 25. Historical SteamVR depots: what we tried and why not to repeat it

The original user wondered whether a June/July 2026 SteamVR version would work better. Steam only offered a September **previous** branch, so we used Steam's developer console to download older depots.

**For historical reference only — DO NOT run on your working installation:**

1. Open Steam developer console via a system terminal command:

```bash
steam steam://nav/console
```

The command may print `Steam is already running, exiting (command line was forwarded)`. That is normal. Do **not** enter `steam://nav/console` itself into Steam's Console; it will say command not found.
2. In Steam Console, we downloaded July 22, 2026 Linux depot 250823:

```text
download_depot 250820 250823 6654190332620348454
```

3. Then the July shared-content depot 250824:

```text
download_depot 250820 250824 634053834998054244
```

4. Then shared depot 250827, using an older manifest we believed still applied:

```text
download_depot 250820 250827 4144201462816264829
```

5. Steam reported success and the actual downloaded folders were:

```text
~/.steam/debian-installation/ubuntu12_32/steamapps/content/app_250820/depot_250823
~/.steam/debian-installation/ubuntu12_32/steamapps/content/app_250820/depot_250824
~/.steam/debian-installation/ubuntu12_32/steamapps/content/app_250820/depot_250827
```

6. We overlaid the files onto the existing SteamVR directory using `cp -a`. **This was a mistake for reliable version testing.** The old and new files were mixed.
7. A comparison showed **thousands of files** in the installation not present in the three downloaded depots, including `vrcompositor.real`, `frame_hmd`, `frame_controller`, `vrlink`, shaders and tooling files. Some were legitimate older/newer resources, and we could not identify them all as "bad" from the list alone. The takeaway is that overlaying depot downloads is not equivalent to installing a coherent historical SteamVR release.
8. SteamVR still reported a newer **2.18.4** runtime in later tests. Thus the attempt did **not** yield a trustworthy July-version experiment.
9. The subsequent **clean purge** deleted the historical depot staging directories and restored a known-public installation.

Do not use these archived manifest numbers as recommended installation steps. They are included so future readers can understand **what failed** and avoid repeating it.

## 26. Detailed November troubleshooting timeline and lessons

For completeness, this is the progression that led from a broken Linux Mint headset to smooth SteamVR. A timeline is useful because many individual steps made the situation appear fixed temporarily even when it was not.

1. **Native Steam validated:** Mint's native Steam package worked. Steam's library root was `~/.steam/debian-installation`, with SteamVR logs under its `logs` folder. Using unsupported Steam container packaging was not part of the working route.
2. **Original ALVR 20.14.1 streamer:** Extracted under `~/Applications/alvr_streamer_linux`; the Quest client and PC streamer were installed. Driver manifest and registry were checked.
3. **SteamVR configuration locations differed:** ALVR tried the conventional `~/.local/share/Steam/config` settings path; the native Steam installation used the Debian path. A symlink was used to reconcile locations, but wasn't a complete fix.
4. **NVIDIA hardware confirmed:** NVIDIA driver **595.99.02**, RTX 5080, H.264 and HEVC support, Vulkan/NVENC working on some attempts. A RADV/AMD iGPU entry was also present.
5. **Plugin library inspected:** `ldd` reported an ALVR plugin's `libopenvr_api.so` as absent from the default loader path. Starting Steam with a manually widened library search path didn't solve the crashes.
6. **SteamVR branches compared:** Current 2.18.4 sometimes started correctly; `previous` 2.17.10 sometimes failed to acquire a direct display. Changing branch was not the answer.
7. **ALVR driver isolated:** Setting OpenVR `external_drivers` to `[]` left SteamVR running with no headset. Restoring ALVR registration brought failures back.
8. **Crash/runtime evidence:** One `vrserver` SIGSEGV was seen in `coredumpctl`; later shutoffs were graceful. Don't assume every SteamVR exit is a new crash without an actual dump.
9. **Driver manifest checked:** The ALVR manifest had `alwaysActivate=true`, `name=alvr_server`, `redirectsDisplay=true`, and broad headset presence. No manifest corruption was demonstrated.
10. **ALVR session file located:** Actual path `~/.config/alvr/session.json`. Searches for old config keys didn't reveal a display override. `linux_async_compute=false`, `linux_async_reprojection=false`; `open_close_steamvr_with_dashboard=false`.
11. **ALVR log capture enabled:** Set `"log_to_disk": true` after closing the Dashboard; discovered the log was saved to `~/alvr_session_log.txt`, not under the assumed `.config/alvr` or `.local/share/alvr` directories.
12. **Steam terminal exposed missing library:** `vrmonitor` failed to load `libQt5Multimedia.so.5`. Installed `libqt5multimedia5`, which resolved that dependency but not the overall shutdown.
13. **First SteamVR reinstall:** Uninstalled SteamVR, renamed possible old directory, deleted `steamvr.vrsettings`, and reinstalled. SteamVR still quit with ALVR, supporting the need for more than a routine reinstall.
14. **Alternative Valve Steam Link considered:** User chose to keep investigating ALVR instead. No evidence this changed the working ALVR result.
15. **Integrated GPU disabled:** User disabled Ryzen integrated AMD graphics in BIOS; ALVR warning simplified to the shorter `vrmonitor.sh` wrapper and only NVIDIA encoder support remained prominent.
16. **ALVR's server began connecting:** Logs showed `Server connected`, socket buffers, 4288x2240 target, 72 Hz, encoder threads; but there were still disconnects and in-headset errors. A server-side connection is not headset streaming.
17. **SteamVR error 303 appeared:** Desktop popup complained a key component wasn't working; controllers also weren't functional on one temporary in-headset attempt. Disabling experimental SteamRT3 was proposed; it was already off when failures started.
18. **Steam command-line flags tested:** NVIDIA PRIME environment and possible PulseAudio/SDL audio variables were discussed. None was proven to cure the core stutter.
19. **Historical July depots downloaded:** 250823, 250824 and 250827 were overlaid into SteamVR. The `vrcompositor` symlink, hashes and leftover files were investigated. The resulting mixed installation was discarded.
20. **ALVR nightly selected:** Downloaded a newer official nightly PC streamer and corresponding Quest APK. Reset settings in ALVR's setup wizard.
21. **ADB installed:** `~/platform-tools/adb` didn't exist on Mint. `sudo apt install adb` supplied `adb` and `adb devices` showed the Quest with status `device`.
22. **Quest APK installed:** `adb install -r ...apk` returned `Success`.
23. **"Searching for streamer" stage:** ALVR nightly showed `Server connected` while Quest still searched. Wired Connection and GitHub client type were already correct.
24. **USB permissions false alarm:** `adb reverse tcp:9943 tcp:9943` gave an insufficient-permissions message; unplugging/replugging USB-C and tapping the Quest USB notification restored the connection. No new udev rules were needed.
25. **Actual video reached Quest:** SteamVR interface appeared. TCP/HEVC at 100 Mbps/72 Hz was somewhat less shaky but not satisfactory.
26. **H.264 measured faster:** At about 100 Mbps, H.264 lowered encoder and decoder latency compared to HEVC, yet substantial stutter persisted.
27. **SteamVR power-management helper error:** User had clicked Disable Power Management in SteamVR Developer settings; Windows-style admin/helper popup was unrelated to Quest USB streaming and was not solved by running Steam as root.
28. **Fullscreen warning appeared:** SteamVR warned to enable fullscreen; `vrcompositor.txt` showed direct mode and render thread actually starting.
29. **Crucial priority error found:** `RtkitSetThreadPriority ... MakeThreadHighPriority failed`, `setpriority error: 13` repeated on compositor threads.
30. **Missing file capability verified:** `getcap .../vrcompositor-launcher` returned empty. Applied `sudo setcap cap_sys_nice=eip` and verified the capability.
31. **User chose full purge:** SteamVR uninstalled in Steam, closed completely, specific SteamVR directory/settings/cache/depot staging files removed. Steam launch options survived separately and were cleared manually.
32. **Clean public 2.18.4 reinstalled:** No July depot overlays or old compositor symlinks reused.
33. **Capability missing AGAIN on clean install:** `getcap` returned nothing. Restored `cap_sys_nice=eip`, verified output, then launched ALVR nightly and connected Quest 3.
34. **Final result:** User reported **"OMG 44 it's finally smooth"**. This is the verified success. The result supports the clean installation + scheduling permission as the strongest lead, while not proving a single exclusive cause.

**Summary lesson:** Check the Linux SteamVR compositor's actual scheduling capability early. Do not substitute repeated codec changes, random older depot overlays or global library-path hacks for an internally consistent native SteamVR install. A good Quest USB handshake and 72 FPS are necessary but not sufficient for smooth frame pacing.

---
# Part IV — SteamVR games, overlays and UEVR modding

## 27. Test SteamVR-native games and Proton versions

Once the Quest 3 is smoothly showing SteamVR:

1. In the SteamVR desktop popup, open **Settings → OpenXR** and set SteamVR as the active OpenXR runtime when required by the game.
2. Choose a SteamVR-native game from Steam Library; install it to a Linux filesystem (ext4/btrfs recommended).
3. Leave its launch options empty by default. Add NVIDIA offload options from section 13 only when the system has multiple GPUs and the game needs them.
4. Start it normally while ALVR and SteamVR are already active. If it fails or stays black after an intro, close that game rather than restarting everything immediately.
5. Under **Steam Library → game → Properties → Compatibility**, test the version of Proton reported working for that title (use https://www.protondb.com/ for community reports). Keep notes per game; don't change the global SteamVR branch to fix one game's Proton issue.
6. The original guide reported these working examples under its earlier settings, **not re-tested after November's recovery**:

| Game | Original guide's note |
| --- | --- |
| Beat Saber | Tested |
| Ragnarock / Ragnarok | Required **Proton 9.0** to avoid black screen after intro on the author's setup |
| Bootstrap Island | Tested |
| Half-Life 2: VR Mod | Tested |
| Paradiddle | Proton 9.0 and a prior/`prev_version` game branch in older testing |
| WRATH: Aeon of Ruin VR — Brutal Edition | Tested |

7. When one title works, restore the exact ALVR/SteamVR render settings that worked before tuning another game. A game-specific Proton version can be very different from SteamVR's own native Linux version.

## 28. Create ALVR and other Cinnamon desktop launchers

The original guide included a desktop launcher so ALVR can be launched from the Cinnamon Menu and pinned to a panel.

1. First determine the **real** ALVR nightly executable path:

```bash
find "$HOME/Applications" "$HOME/VRonMint" -type f -name alvr_dashboard 2>/dev/null
```

2. Create the application folder and open a desktop-entry file with Mint's text editor:

```bash
mkdir -p "$HOME/.local/share/applications"
xed "$HOME/.local/share/applications/alvr-dashboard.desktop"
```

3. Paste this template **after replacing the example `Exec=` with your real absolute path**:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=ALVR Nightly Dashboard
Comment=Launch SteamVR streaming on Linux Mint
Exec=/home/YOUR_USERNAME/Applications/ALVR-nightly/bin/alvr_dashboard
Icon=alvr
Terminal=false
Categories=Game;Utility;
StartupNotify=true
```

4. Save and close. The path in `Exec=` must point to your actual extracted file; a different archive layout may require `/alvr_streamer_linux/bin/alvr_dashboard` in the middle.
5. Update the applications database:

```bash
update-desktop-database "$HOME/.local/share/applications"
```

6. Reopen the Cinnamon menu, search for ALVR Nightly Dashboard, launch it and pin it to panel/dock if desired. The original guide also suggested restarting Cinnamon using `cinnamon -r &` or `cinnamon --replace &`, but restarting the entire desktop isn't generally necessary just to index a `.desktop` file; logging out/in is a safer fallback when the menu doesn't refresh.
7. Remove or rename any *old* ALVR 20.14.1 desktop launcher so you always run the matching nightly streamer with the Quest nightly APK.

## 29. Clean unwanted Cinnamon .desktop entries

The original Mint guide had a separate chapter on removing unwanted application launchers. This is especially useful after installing multiple ALVR versions, SteamVR helper shortcuts, AppImages and Proton tools.

1. Show the per-user launchers:

```bash
find "$HOME/.local/share/applications" -maxdepth 1 -type f -name '*.desktop' -printf '%f\n' | sort
```

2. Search for a known unwanted app name, such as ALVR:

```bash
grep -il 'ALVR' "$HOME/.local/share/applications/"*.desktop 2>/dev/null
```

3. Open a suspicious launcher using `xed` and examine `Name=`, `Exec=`, `Icon=`, and `NoDisplay=`. Confirm it is an obsolete duplicate before deleting it.
4. To suppress a specific unwanted *per-user* launcher without deleting it, edit it and use `NoDisplay=true`, or rename that launcher to a non-`.desktop` extension. To remove an **identified old ALVR launcher**:

```bash
rm -- "$HOME/.local/share/applications/EXACT-OLD-LAUNCHER.desktop"
```

5. Only replace `EXACT-OLD-LAUNCHER.desktop` after inspecting the exact filename; do **not** delete an entire applications folder or use `rm -rf ~/.local/share/applications`.
6. Refresh the app database:

```bash
update-desktop-database "$HOME/.local/share/applications"
```

7. Systemwide desktop entries usually live under `/usr/share/applications`. Prefer hiding a system entry with an overriding local `.desktop` file rather than deleting distribution-managed launchers; a package update can recreate them.

## 30. WayVR window pinning and Twitch chat

The original guide included a way of adding browser/Twitch chat overlays inside SteamVR on Mint. In Windows SteamVR a `+` button may appear for desktop windows, while Linux often lacks the same convenient workflow. The author successfully used **WayVR plus Cage** for tall narrow Firefox/Twitch chat windows.

> **Compatibility note:** The WayVR instructions below preserve the original guide's reported ALVR/X11 workflow. WayVR releases and overlay behavior evolve, and the exact 2026 nightly ALVR + current WayVR combination was not re-tested after today's compositor recovery. Get SteamVR/ALVR smooth *first*. Do not launch WayVR while diagnosing the baseline compositor.

### A. Install WayVR

1. Visit https://github.com/wayvr-org/wayvr/releases .
2. Download the latest WayVR **Linux x86_64 AppImage** to `~/Applications/`. The original guide used `WayVR-v26.2.1-x86_64.AppImage` as an example; use your downloaded filename.
3. Make it executable:

```bash
mkdir -p "$HOME/Applications"
chmod +x "$HOME"/Applications/WayVR*.AppImage
ls -l "$HOME"/Applications/WayVR*.AppImage
```

4. Double-click the AppImage or launch it from Terminal with its exact filename.
5. The original guide required **Cage**, a minimal Wayland kiosk compositor that can present individual application windows in a compatibility environment even while the main Mint desktop runs Cinnamon/X11:

```bash
sudo apt update
sudo apt install cage -y
command -v cage
cage -v
```

The Cage component was especially important for a **tall, narrow Firefox window**. You do not have to switch your entire desktop to Wayland merely to use this *local compatibility component*.

### B. Make WayVR available as an overlay

1. First connect Quest via the known-working **ALVR → SteamVR** procedure.
2. While SteamVR is open in the headset, launch the WayVR AppImage on the desktop.
3. In SteamVR's settings open **Startup / Shutdown → Choose Startup Overlay Apps** and check whether WayVR appears.
4. If it doesn't appear, fully close and relaunch SteamVR after starting WayVR; inspect WayVR's own instructions for changes in current releases.
5. In the original setup, **double-tapping Y on the left Quest 3 controller** opened WayVR in-game. WayVR's keyboard and wrist controls then appeared.
6. Use the keyboard hamburger menu to create a new window set if desired. Use the bottom-left link to the companion apps/dashboard, choose an app, and launch.
7. If the keyboard stays attached to your application, use its hamburger menu, select **Toggle Edit Mode**, then **Remove from current set** on the extra window as appropriate.

### C. Launch a wide browser window

The original author tested **Firefox, Brave and Ungoogled Chromium** as wide browser windows using compatibility/native mode and around **1440p / Wide**. Launch your browser from WayVR's app list, then use the Quest controller grip to drag it to a convenient place. You can watch a video or read a website while playing VR.

### D. Launch tall and narrow Twitch chat (the reported working approach)

1. Close Firefox on the normal desktop first; an existing desktop process may prevent the special geometry from applying correctly.
2. Open WayVR's app launcher/dashboard from inside the headset.
3. Select **Firefox**.
4. Use **compatibility/Cage mode**, a small window resolution such as **480p** (or 720p if more readable), and the rightmost **Tall** shape option.
5. Launch. In the original test Firefox was the only app to open correctly as a tall/narrow overlay in this particular configuration.
6. Navigate to **Twitch**, sign in, open the channel chat's settings gear and choose **Pop Out Chat**.
7. Use the right controller's grip to position the floating window.
8. To keep the chat above/near the main view, move it to that position and **Pin** it.
9. To attach it near the left hand: move it next to the left wrist, click its **Edit** control, select the position/balloon icon, choose **Follow the left hand**, twist the left wrist slightly, and adjust with the right controller. Untwist to hide it in normal play; twist again to glance at chat.
10. Test this in a low-demand game before relying on it during a live stream.

### E. WayVR troubleshooting and limitations retained from the earlier guide

- Tall Firefox worked where Brave, Ungoogled Chromium and the Java Chatty client failed to open as tall/narrow overlays.
- The older workflow sometimes required launching a simple native app such as Calculator first, then launching Firefox in compatibility mode. A restart could help.
- Browser performance and interaction may be limited. Try standard wide mode if tall mode fails.
- ALVR and SteamVR can work perfectly without WayVR; leave WayVR out of basic headset-performance diagnostics.

## 31. Optional Chatty Twitch chat client

The original guide preserved this section **even though Chatty did not open correctly as a narrow WayVR overlay** on the author's Quest 3/NVIDIA/Mint setup. It's retained as an optional experiment, not a recommended streaming overlay.

1. Install Java and Unzip:

```bash
sudo apt update
sudo apt install default-jre unzip
```

2. Visit https://github.com/chatty/chatty/releases , download the standard Chatty ZIP to `~/Downloads/`. The original file example was `Chatty_0.28.zip`.
3. Extract:

```bash
mkdir -p "$HOME/Applications/Chatty"
unzip "$HOME"/Downloads/Chatty*.zip -d "$HOME/Applications/Chatty"
```

4. Locate the actual JAR and icon; archive layout varies:

```bash
find "$HOME/Applications/Chatty" -type f \( -iname '*.jar' -o -iname '*.png' \) | head -n 30
```

5. Create:

```bash
xed "$HOME/.local/share/applications/Chatty.desktop"
```

6. Use this template, **replacing the file paths with the actual locations from step 4**:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Chatty
Comment=Twitch chat for VR experiments
Exec=/usr/bin/java -jar /home/YOUR_USERNAME/Applications/Chatty/Chatty.jar
Icon=/home/YOUR_USERNAME/Applications/Chatty/img/chatty_new_4.png
Terminal=false
StartupNotify=false
Categories=Network;Chat;
NoDisplay=false
```

7. Refresh and launch:

```bash
chmod +x "$HOME/.local/share/applications/Chatty.desktop"
update-desktop-database "$HOME/.local/share/applications"
```

8. In Chatty click **Connect Twitch Account**, choose Open URL, authorise in the browser, and verify the login prompt. Then use **Channels → Join Channel** with the desired Twitch channel. Close Chatty before testing with WayVR.
9. The author's actual result: Chatty ran as a normal desktop app but **did not launch as a useful tall WayVR overlay**. Firefox/Cage is the preserved working method.

## 32. UEVR general prerequisites and how Proton prefixes work

These tutorials preserve the original guide's **game-specific** modding steps. They were not retested in the final November 2026 smooth ALVR session, and game/mod releases may have advanced since the original examples. Follow the exact downloaded filenames, mod compatibility requirements and your game's current release notes rather than assuming an archived filename always matches.

UEVR injects VR into supported Unreal Engine titles. **Resident Evil 2 is different**: it uses Praydog's **REFramework**, not generic UEVR injection in the author's successful workflow.

### Prerequisites

1. Install the game in native Steam using a Linux filesystem and launch it **at least once in flatscreen** to create its Proton prefix/configuration.
2. Install Protontricks and unzip:

```bash
sudo apt update
sudo apt install protontricks unzip
```

3. Have a directory for mods and downloads:

```bash
mkdir -p "$HOME/VRonMint/SatisfactoryVR"
```

4. Download the relevant UEVR nightly at https://github.com/praydog/UEVR-nightly/releases (the original guide used **nightly 01127**) and extract it. Keep the name consistent in later commands:

```bash
unzip "$HOME/VRonMint/uevrNightly01127.zip" -d "$HOME/VRonMint/uevrNightly01127/"
```

5. UEVRInjector.exe is a **Windows program**. Run it using the same Proton version and **the same game's Proton prefix** as the game you intend to inject.
6. To find a Steam App ID, open the game's Steam Library **Properties → Updates** or look up the ID on SteamDB. Each example below uses its actual historical Steam App ID.
7. Typical injection environment:

```bash
SteamAppId=GAME_ID \
SteamGameId=GAME_ID \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/GAME_ID" \
"/ACTUAL/PATH/TO/MATCHING/PROTON/proton" run \
"/ACTUAL/PATH/TO/UEVRInjector.exe"
```

8. Adjust both `GAME_ID` occurrences and the prefix path for each game. If Steam stores that game's library on a secondary disk, inspect its **compatdata** location; a guessed home-library prefix may be wrong. Never inject into the wrong title's prefix.
9. Some UEVR configurations use **OpenXR** with SteamVR configured as the runtime. Make sure SteamVR itself is already working in Quest through ALVR before attempting injection.

## 33. Satisfactory + Dortamur UEVR enhancements: complete setup

The original guide used **Satisfactory Steam App ID 526870**, the Satisfactory Mod Manager, Dortamur's UEVR Enhancements, a UEVR nightly/profile ZIP, Windows Desktop Runtime 6.x and GE-Proton10-17. This section preserves **all major original steps** with consistent paths.

### Step 0 — Install and launch Satisfactory flatscreen

1. Install Satisfactory through Steam and launch it once normally.
2. Get to the main menu/playable game, then exit completely.
3. Create a working folder:

```bash
mkdir -p "$HOME/VRonMint/SatisfactoryVR"
```

### Step 1 — Download and launch Satisfactory Mod Manager

1. Open https://ficsit.app/ and download the Linux **Satisfactory Mod Manager** AppImage.
2. Save it into `~/VRonMint/SatisfactoryVR/` and check the exact filename.
3. Make it executable and run it, adjusting to your download's name:

```bash
chmod +x "$HOME/VRonMint/SatisfactoryVR/SatisfactoryModManager_linux_amd64.AppImage"
"$HOME/VRonMint/SatisfactoryVR/SatisfactoryModManager_linux_amd64.AppImage"
```

4. Verify it starts, then close it without changing anything.
5. Copy/move the tested AppImage to `~/Applications` if you want a permanent desktop shortcut:

```bash
mkdir -p "$HOME/Applications"
mv "$HOME/VRonMint/SatisfactoryVR/SatisfactoryModManager_linux_amd64.AppImage" \
  "$HOME/Applications/"
```

### Step 2 — Create the Satisfactory Mod Manager desktop entry and icon

1. Create/edit:

```bash
mkdir -p "$HOME/.local/share/applications" "$HOME/.local/share/icons"
xed "$HOME/.local/share/applications/SatisfactoryModManager.desktop"
```

2. Paste (replace `YOUR_USERNAME`):

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Satisfactory Mod Manager
Comment=Official ficsit AppImage
Exec=/home/YOUR_USERNAME/Applications/SatisfactoryModManager_linux_amd64.AppImage
Terminal=false
Categories=Game;
StartupNotify=true
```

3. Save, then:

```bash
chmod +x "$HOME/.local/share/applications/SatisfactoryModManager.desktop"
```

4. If you want the icon, extract the AppImage temporarily. Adapt filenames to the AppImage you downloaded:

```bash
mkdir -p "$HOME/Desktop/SatisfactoryModManagerIconExtraction"
cp "$HOME/Applications/SatisfactoryModManager_linux_amd64.AppImage" \
  "$HOME/Desktop/SatisfactoryModManagerIconExtraction/"
cd "$HOME/Desktop/SatisfactoryModManagerIconExtraction"
./SatisfactoryModManager_linux_amd64.AppImage --appimage-extract
find squashfs-root -type f \( -iname '*satisfactory*.png' -o -iname '*.svg' \) | head -n 20
```

5. If `squashfs-root/SatisfactoryModManager.png` exists, copy it:

```bash
cp squashfs-root/SatisfactoryModManager.png \
  "$HOME/.local/share/icons/SatisfactoryModManager.png"
```

6. Edit the desktop file again and add:

```ini
Icon=/home/YOUR_USERNAME/.local/share/icons/SatisfactoryModManager.png
```

7. Refresh:

```bash
update-desktop-database "$HOME/.local/share/applications"
```

8. Open the Satisfactory Mod Manager from Cinnamon Menu. The original guide suggested pinning it to the panel once it was working.

### Step 3 — Install Dortamur's UEVR Enhancements mod

1. Open https://ficsit.app/mod/UEVREnhancements or find **UEVR Enhancements by Dortamur** inside Satisfactory Mod Manager.
2. Select/install the mod for the compatible Satisfactory build.
3. The old UI used **Choose "Wait for me to press Apply"**, then **Get Started**, install and click **Apply one change**. UI names may vary by Mod Manager version.
4. Confirm mod installation completes and the manager shows a green **Play Satisfactory** button or equivalent.

### Step 4 — Download UEVR nightly

1. Visit https://github.com/praydog/UEVR-nightly/releases .
2. Download `uevr.zip` from the compatible nightly. The original tutorial used build **01127**.
3. Rename if desired to `uevrNightly01127.zip`, save under `~/VRonMint`, and extract:

```bash
unzip "$HOME/VRonMint/uevrNightly01127.zip" \
  -d "$HOME/VRonMint/uevrNightly01127/"
```

4. Verify `UEVRInjector.exe` exists within the extracted tree:

```bash
find "$HOME/VRonMint/uevrNightly01127" -iname 'UEVRInjector.exe'
```

### Step 5 — Download the Satisfactory UEVR profile

1. Obtain Dortamur's **FactoryGameSteam-Win64-Shipping.zip** profile, historically available at:

https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameSteam-Win64-Shipping.zip

2. Read the mod's maintained guide: https://github.com/dortamur/satisfactory-uevr-enhancements/wiki/Getting-Started .
3. Save the profile ZIP under `~/VRonMint/SatisfactoryVR/`; keep it compressed for UEVR's Import Config function.

### Step 6 — Download Microsoft Windows Desktop Runtime 6.x

1. The original example used the Windows 64-bit .NET desktop runtime **6.0.25** installer:

https://builds.dotnet.microsoft.com/dotnet/WindowsDesktop/6.0.25/windowsdesktop-runtime-6.0.25-win-x64.exe

2. Save under `~/VRonMint/SatisfactoryVR/`. Some older mods specifically expect .NET 6; confirm requirements for newer UEVR builds. Do not install this EXE directly on Linux: it must go into the **game's Proton prefix**.

### Step 7 — Install the known-compatible GE-Proton10-17

1. Download GE-Proton10-17 from:

https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-17

2. Save the tarball into `~/VRonMint/SatisfactoryVR/`.
3. Ensure the native Steam compatibility-tools directory exists, then extract:

```bash
mkdir -p "$HOME/.steam/steam/compatibilitytools.d"
tar -xf "$HOME/VRonMint/SatisfactoryVR/GE-Proton10-17.tar.gz" \
  -C "$HOME/.steam/steam/compatibilitytools.d/"
```

4. Exit Steam completely and restart it.
5. Right-click **Satisfactory → Properties → Compatibility → Force a specific Steam Play compatibility tool** and select **GE-Proton10-17**.
6. Confirm the Proton executable actually exists; adjust if your archive creates a differently named directory:

```bash
ls -l "$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton"
```

### Step 8 — Install .NET into the Satisfactory prefix

With Satisfactory closed, run the original game's environment command:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

The Windows Desktop Runtime installer should open. Click **Install**, finish, and close. If the game uses a different Steam library/prefix, adjust `STEAM_COMPAT_DATA_PATH` to that *actual* prefix.

### Step 9 — Start Satisfactory and inject UEVR

1. Connect Quest 3 over ALVR and get smooth SteamVR in the headset using section 17.
2. Launch **Satisfactory** from Steam. Let shaders compile or skip shader precompilation if appropriate.
3. In Satisfactory, open **Options → Video**, set **DirectX 11** initially, and use **High** graphics rather than Ultra as a stability baseline.
4. Fully exit the game to apply that change.
5. Relaunch Satisfactory, start a new world or load a saved game, and wait until you are **in the world**. Dortamur's mod should show **Ready for UEVR injection** at the upper right.
6. Alt+Tab to Linux Terminal and launch the injector **in the SAME prefix and matching Proton version**:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

7. In UEVR Injector, choose **Import Config**, browse to `~/VRonMint/SatisfactoryVR/`, and load `FactoryGameSteam-Win64-Shipping.zip`.
8. Choose **OpenXR** runtime.
9. Ensure **Nullify VR plugins = OFF**.
10. Tick **VR_GhostingFix** as the original Dortamur profile required.
11. Click **Inject**.
12. Wait a few seconds. The game should appear in VR in the background. Use SteamVR's headset interface to select the Satisfactory application if the Steam dashboard remains in front.
13. Confirm controller interaction, tracking and performance. **Do not begin at the original guide's 150–250% SteamVR resolution unless your stable baseline can cope**; raise render scale gradually from 100%.
14. When fully stable, you can experiment with DX12 or higher game graphics, as the original guide suggested, but return to DX11 when debugging injection.

## 34. Satisfactory: everyday startup reference

This keeps the original quick-start reference but uses only the ALVR route.

1. Ensure Quest and PC have the expected network connection and the wired USB data cable.
2. Open native Steam on Mint.
3. Open the **matching ALVR nightly Dashboard**.
4. Set **Wired Connection ON**, client type **GitHub** for the GitHub APK.
5. Connect USB-C, acknowledge the Quest USB notification, and verify `adb devices` if necessary.
6. Launch the ALVR nightly Quest client and connect; launch SteamVR from Dashboard if needed.
7. **Check for smooth head motion before launching the game**. If it is shaky, verify `cap_sys_nice` first.
8. Launch Satisfactory from Steam/SteamVR.
9. Use the mouse to select or load the save and wait for the game world.
10. Pause with **Escape**, Alt+Tab to a terminal, and run:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

11. Review UEVR config if needed. Choose OpenXR, preserve Dortamur profile and required ghosting fix.
12. Click **Inject**; allow SteamVR to switch into the Satisfactory scene or choose it from the headset dashboard.
13. If injection fails, check matching Proton/prefix and the game's process before modifying ALVR.

## 35. GTA San Andreas Definitive Edition with UEVR

The original guide used **Grand Theft Auto: San Andreas — The Definitive Edition** (Steam App ID **1547000**) as an example of a typical Unreal Engine UEVR game that needs **UEVR itself rather than a separate Dortamur-style mod**.

### Step 0 — Install and run normally

1. Install the game in Steam and run it once in flatscreen. Verify it starts and creates its Proton files, then quit.
2. In Steam, check the title's **Properties → Updates** or SteamDB for App ID. The original tutorial used `1547000`.
3. The original setup assumed default **Proton Experimental** in Steam compatibility settings and no special GTA-specific launch options.

### Step 1 — Put reusable installers in `~/VRonMint`

1. Copy the already downloaded Windows Desktop Runtime 6.0.25 installer from your Satisfactory folder into `~/VRonMint`:

```bash
cp "$HOME/VRonMint/SatisfactoryVR/windowsdesktop-runtime-6.0.25-win-x64.exe" \
   "$HOME/VRonMint/"
```

2. Copy or extract your UEVR nightly into the same common folder:

```bash
unzip "$HOME/VRonMint/uevrNightly01127.zip" \
  -d "$HOME/VRonMint/uevrNightly01127/"
```

3. Confirm the Steam-provided Proton Experimental executable exists:

```bash
ls -l "$HOME/.steam/debian-installation/steamapps/common/Proton - Experimental/proton"
```

If your Proton Experimental is on a different library, browse it from **Steam Library → Tools → Proton Experimental → Manage → Browse Local Files**, then use the actual path.

### Step 2 — Install .NET 6 into GTA's prefix

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton - Experimental/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

Click **Install** in the Microsoft Desktop Runtime window and finish. As with every prefix command, change the path if Steam stores the game's compatdata somewhere else.

### Step 3 — Launch the game and run UEVR

1. Connect ALVR nightly + Quest USB-C and get stable SteamVR.
2. Launch GTA San Andreas Definitive Edition from Steam. On first launch you may have to use the normal desktop to select language/settings; the original game sometimes crashed and succeeded after relaunching.
3. Enter the actual game world, then Alt+Tab to Terminal.
4. Run:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton - Experimental/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

5. In UEVR choose **OpenXR**, make sure **Nullify VR plugins = OFF**, tick **VR_GhostingFix** if required by the profile/build and click **Inject**.
6. Once in VR, if the game's view is behind the SteamVR dashboard, select the GTA window/application in-headset.
7. The earlier guide used **SteamVR 300% resolution** and High GTA graphics; **do not begin there on an unproven configuration**. First use 100% and increase while monitoring frame delivery.
8. The author observed odd reflective/shiny graphics at default settings; reducing some lower graphics options and setting clouds to **Volumetric** instead of maximum improved the appearance.

## 36. How to change Proton and GE-Proton versions correctly

The old guide stressed a useful principle: **the Proton executable used to run UEVRInjector.exe should match the Proton executable selected for the target game.** The game and injector also need the same compatdata prefix.

### A. Change a game's Proton version

1. In Steam, right-click the game → **Properties → Compatibility**.
2. Tick **Force the use of a specific Steam Play compatibility tool** and choose a version (for example Proton 9.0 or Proton Experimental).
3. Browse ProtonDB at https://www.protondb.com/ for version-specific reports, but remember that a flatscreen success report doesn't guarantee VR injection success.
4. In Steam Library select **Tools**, find the matching Proton installation, right-click → **Manage → Browse Local Files**. Note the exact full path of its `proton` executable.
5. Re-run the .NET installer **using that same version and the game's same prefix** when switching versions if injection starts behaving strangely. This avoids mixing runtimes; it isn't universally mandatory if the prefix already works.
6. Launch the game using the newly selected Proton, then run UEVRInjector.exe with **exactly the same Proton path**.

### B. Example: GTA + Proton 9.0

If Steam's Proton 9.0 binary is at `~/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton`, the install command becomes:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

And the matching injection command:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

The original author's Proton 9.0 was actually on **another NVMe** at:

```text
/mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/proton
```

So the commands needed the matching `/mnt/1TBnvme/...` executable. **Check your own filesystem instead of copying either example blindly.**

### C. Install a GE-Proton release

1. Visit https://github.com/GloriousEggroll/proton-ge-custom/releases .
2. Choose a version compatible with your chosen game and download the `GE-Proton...tar.gz` archive.
3. Extract into Steam's compatibility tools folder:

```bash
mkdir -p "$HOME/.steam/steam/compatibilitytools.d"
tar -xf "$HOME/Downloads/EXACT-GE-PROTON-FILENAME.tar.gz" \
  -C "$HOME/.steam/steam/compatibilitytools.d/"
```

4. Replace the placeholder filename with the actual downloaded archive. Do not run the literal `EXACT-...` command.
5. Exit and restart Steam; select GE-Proton under that game's **Compatibility** menu.
6. Use the precise `proton` executable from the extracted GE version for .NET setup and UEVR injection, with the target game's `STEAM_COMPAT_DATA_PATH`.
7. Example for Satisfactory remains the **GE-Proton10-17** path in sections 33 and 34, which was the original documented known-compatible choice.

## 37. Resident Evil 2 Remake with REFramework VR

**Important distinction:** Resident Evil 2 Remake was not successfully injected using the same generic UEVR approach as GTA. The original author switched to **Praydog's REFramework**. It uses `dinput8.dll` and a Windows DLL override in Proton.

### Step 1 — Install Resident Evil 2 on Steam

1. Install **Resident Evil 2 Remake** through Steam.
2. Right-click it → **Properties → Game Versions & Betas**.
3. Choose the original guide's working **`dx11_non-rt`** branch (assuming Capcom still exposes it). Steam will update the game's files, possibly downloading a large amount.
4. The original author tried the newer ray-tracing version; although VR rendered, the REFramework menu would not open correctly and Leon appeared translucent. The **non-ray-tracing DX11 branch** fixed the reported combination.

### Step 2 — Run the normal game once

1. Launch Resident Evil 2 in flatscreen, reach a playable portion of the game and exit. This creates the game prefix and preferences.

### Step 3 — Obtain the correct REFramework VR nightly

1. Visit https://github.com/praydog/REFramework-nightly/releases .
2. The historical guide used **REFramework Nightly 01320** and specifically **`RE2_TDB66.zip`** for non-ray-tracing RE2. Use a package matching your actual game branch and REFramework release notes.
3. Download the ZIP to `~/Downloads`.
4. In Steam Library right-click Resident Evil 2 → **Manage → Browse Local Files** to identify its *actual* installation directory.
5. Extract all the required VR archive contents into that game directory. Example for a game installed under a secondary SSD:

```bash
unzip -o "$HOME/Downloads/RE2_TDB66.zip" \
  -d "/mnt/1TBnvme/SteamLibrary/steamapps/common/RESIDENT EVIL 2  BIOHAZARD RE2/"
```

**Warning:** That path is the original author's example and may contain a double space; use the actual directory found in Steam rather than typing this from memory.

### Step 4 — Set the REFramework Proton DLL override

In **Steam → Library → Resident Evil 2 → Properties → General → Launch Options**, enter:

```text
WINEDLLOVERRIDES="dinput8.dll=n,b" %command%
```

The official REFramework README identifies this as the required Proton/Linux override. Do **not** add unrelated older runtime launch options from another VR stack to this ALVR/SteamVR setup.

### Step 5 — Launch with ALVR and test controls

1. Get into stable SteamVR via ALVR nightly + Quest USB-C as described earlier.
2. Launch Resident Evil 2 from Steam/SteamVR.
3. The game should render in VR with REFramework loaded if the correct DLL and game branch are present. Select RE2 from SteamVR's headset dashboard if it stays behind the overlay.
4. To bring up the REFramework menu, point your **right controller at the palm of your left hand** while looking at it, as supported by the relevant build. If that doesn't work, press **Insert** on a physical keyboard.
5. The **RE2 in-game pause menu** may share a button with SteamVR's left controller menu. The original guide advised opening SteamVR, selecting **Return to Game**, then using the in-game pause interface.
6. Controller bindings may not match on-screen prompts exactly. The author preferred a standard gamepad for RE2 because it provided access to all conventional actions.

### Step 6 — If the REFramework menu fails to open in ALVR

The original author's reported fix:

1. Keep RE2 open and bring up SteamVR's dashboard using the left Quest controller.
2. Go to **Controller Bindings**.
3. Select **Custom**.
4. Choose **Another Binding**.
5. Choose **Oculus Touch**, even if it already appears selected.
6. Choose **Show Binding on Controllers** if available.
7. Close the binding overlay, return to Resident Evil 2 and try pointing at the left palm again with your right controller.
8. If it remains inaccessible, test **Insert** on the desktop keyboard.

### Step 7 — Performance and rendering

1. Begin at 72 Hz, H.264, TCP, 100 Mbps, stable SteamVR settings.
2. Start at 100% SteamVR render resolution, confirm frame pacing, then increase gradually. The historical author preferred **250%** for RE2 once it was already working; that's not a safe initial target for everyone.
3. In-game use DX11 when running the `dx11_non-rt` branch, and tune individual graphics options.
4. If Leon is transparent or the VR menu disappears, verify the game version and that the correct REFramework ZIP was extracted rather than continuing to change ALVR settings.

## 38. Final checklist, update protection and conclusion

### Complete one-page working-system checklist

- [ ] Linux Mint 22.3 Cinnamon X11 installed and updated.
- [ ] Proprietary NVIDIA driver working; `nvidia-smi` detects RTX 5080.
- [ ] Native Steam installation, not containerised Steam.
- [ ] SteamVR **public/current** freshly installed (2.18.4 on the tested date), not mixed with historical depot files.
- [ ] Old SteamVR launch options cleared after reinstall, then only ALVR's needed `vrmonitor.sh` line added.
- [ ] `getcap .../vrcompositor-launcher` shows **`cap_sys_nice=eip`**.
- [ ] ALVR nightly Linux streamer and Quest APK originate from the **same** nightly release.
- [ ] ALVR driver is correctly registered in OpenVR; no stale old ALVR path accidentally active.
- [ ] `adb devices` shows Quest as `device` when USB attached; Quest USB notification accepted.
- [ ] ALVR Wired Connection ON; GitHub wired client type selected for GitHub APK.
- [ ] Quest **actually displays** the SteamVR scene rather than only ALVR "Server connected" on PC.
- [ ] Start performance tests at **TCP / H.264 / 100 Mbps / 72 Hz**.
- [ ] Head movements are smooth before raising bitrate/supersampling or starting overlays.
- [ ] Motion controllers are tested in the headset and a VR game.
- [ ] Only after success, test extra overlays (WayVR), game-specific Proton and UEVR mods.

### If SteamVR becomes shaky again after an update

1. Don't immediately reinstall ALVR or change codecs.
2. Close SteamVR.
3. Run:

```bash
getcap "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

4. If empty, restore:

```bash
sudo setcap cap_sys_nice=eip \
  "$HOME/.steam/debian-installation/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher"
```

5. Verify and restart SteamVR.
6. If errors persist, check `vrcompositor.txt` for `MakeThreadHighPriority`, `Direct mode`, `Failed to start compositor`, and real crash messages.
7. Check that ALVR nightly Quest APK/streamer still match.
8. Check that the USB notification and debugging authorisation haven't expired.
9. Reinstall SteamVR using section 23 only if the simpler targeted checks fail, or if files were mixed/replaced manually again.

### Conclusion

The original Mint guide demonstrated ALVR wireless and wired Quest 3 PCVR, WayVR for a floating Firefox/Twitch chat window, and three styles of VR-modified games: Satisfactory with Dortamur + UEVR, GTA San Andreas Definitive Edition with UEVR, and Resident Evil 2 with REFramework.

The November 2026 update adds the missing piece that made the current Linux Mint 22.3 / RTX 5080 / Quest 3 combination reliably **smooth in SteamVR** for the tester: **stop mixing SteamVR builds, use matching ALVR nightly releases, pay attention to Quest USB authorisation, and check SteamVR's compositor scheduling capability after a clean install**.

The important lesson is not that one codec, one nightly, or one Linux distribution is guaranteed perfect. The successful configuration was a **complete set of compatible components**, with the compositor able to ask for the scheduling priority needed for VR frame pacing. Get that stable first; then increase visual quality, add overlays and launch your games.

**All on Linux Mint. Without needing Windows for the session.**

## 39. Sources, version notes and licence

### Original FutureOnVR wiki chapters consolidated here

- [VR on Linux Mint v1.2 — contents](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/VR-on-Linux-Mint-v1.2)
- [Acknowledgements](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Acknowledgements)
- [Linux Mint Installation Setup and Configuration](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-Installation-Setup-and-Configuration)
- [ALVR Setup and SteamVR Native Games](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/ALVR-Setup-and-SteamVR-Native-Games)
- [Wireless ALVR startup](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Reference-1.0-Wireless-ALVR-Startup-Steps-Each-Time)
- [ALVR Cabled Setup and Configuration](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/ALVR-Cabled-Setup-and-Configuration)
- [Cabled ALVR startup](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Reference-1.1-Cabled-ALVR-Startup-Steps-Each-Time)
- [Best-quality ALVR and SteamVR Settings — historical](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Reference-1.2-Best-quality-ALVR-and-SteamVR-Settings)
- [Clean up desktop entries](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Clean-up-Unwanted-Desktop-Files-from-Cinnamon-Menu)
- [WayVR overlays and chat](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/How-to-Add-and-Pin-a-Window-in-game-using-WayVR)
- [UEVR Guide for Linux VR](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/UEVR-Guide-for-Linux-VR)
- [UEVR Satisfactory + Dortamur](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/UEVR-Game-Tutorial-1-Satisfactory-with-Dortamurs-Mod)
- [Satisfactory startup reference](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Reference-2.1-Satisfactory-Startup-Steps-Each-Time)
- [GTA San Andreas Definitive Edition UEVR](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/UEVR-Game-Tutorial-2-GTA-San-Andreas-Definitive-Edition)
- [Resident Evil 2 REFramework VR](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/UEVR-Game-Tutorial-3-Resident-Evil-2-Remake)
- [Original conclusion](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Conclusion)

### Official upstream references

- Linux Mint: https://www.linuxmint.com/download.php
- SteamVR Linux support: https://help.steampowered.com/en/faqs/view/18A4-1E10-8A94-3DDA
- ALVR installation: https://github.com/alvr-org/ALVR/wiki/Installation-guide
- ALVR Linux troubleshooting: https://github.com/alvr-org/ALVR/wiki/Linux-troubleshooting
- ALVR nightlies: https://github.com/alvr-org/ALVR-nightly/releases/latest
- WayVR: https://github.com/wayvr-org/wayvr
- UEVR nightlies: https://github.com/praydog/UEVR-nightly/releases
- REFramework and Linux DLL override: https://github.com/praydog/REFramework
- REFramework nightly: https://github.com/praydog/REFramework-nightly/releases
- Dortamur enhancement mod: https://ficsit.app/mod/UEVREnhancements
- GE-Proton: https://github.com/GloriousEggroll/proton-ge-custom/releases
- ProtonDB: https://www.protondb.com/

### Change log

- **v1.2 — 30 April 2026:** Original multi-page Mint/ALVR/UEVR documentation by FutureOnVR; later edits to some game/WayVR pages in May/June.
- **v1.3 draft — 5 November 2026:** Consolidated the separate pages into one GitHub-flavoured Markdown/wiki page, retained Linux Mint, ALVR, WayVR, Chatty, Satisfactory, GTA, RE2 and Proton advice, updated for the tested ALVR nightly and current/public SteamVR, inserted detailed ADB/headset USB recovery and the critical compositor scheduling capability fix, documented the failed July depot/ALVR 20.14.1 experiments, and removed all instructions for the excluded alternative VR runtime.
- **Verification boundary:** The **streamed SteamVR interface was confirmed smooth** by the tester after the final fresh install and permission fix. The separate game tutorials/WayVR steps are retained from the older guide and were **not individually reconfirmed** during the November session. The old archived settings are labelled accordingly. Some old wiki sections were accessible only through cached/indexed versions when assembling this page, so those sections are edited/reconstructed rather than guaranteed verbatim reproductions.

### Attribution and reuse

**© 2026 FutureOnVR.** The source guide was published under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. Retain credit and the same licence for adapted redistribution. Original repository: https://github.com/FutureWiseTechHQ/VR-on-Linux . The original author requests that the educational guide remain freely available.