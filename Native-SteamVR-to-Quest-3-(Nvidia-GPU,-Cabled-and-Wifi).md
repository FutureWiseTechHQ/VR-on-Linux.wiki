# Native SteamVR to Quest 3 (Nvidia GPU, Cabled and Wifi)

## Contents

- [1. Critical rules before you start](#1-critical-rules-before-you-start)
- [2. Install SteamVR Beta and Steam Link Beta](#2-install-steamvr-beta-and-steam-link-beta)
- [3. Configure Steam and Remote Play](#3-configure-steam-and-remote-play)
- [4. Open the required firewalld ports](#4-open-the-required-firewalld-ports)
- [5. Configure the Quest USB network interface](#5-configure-the-quest-usb-network-interface)
- [6. First pairing and first USB SteamVR connection](#6-first-pairing-and-first-usb-steamvr-connection)
- [7. Optional Wi-Fi SteamVR connection (lower quality than cable)](#7-optional-wi-fi-steamvr-connection-lower-quality-than-cable)
- [8. Only after the first successful connection: change VR settings inside the headset](#8-only-after-the-first-successful-connection-change-vr-settings-inside-the-headset)
- [9. Normal startup order after setup is complete](#9-normal-startup-order-after-setup-is-complete)
- [10. If `usb0` disappears or the cable icon stays grey](#10-if-usb0-disappears-or-the-cable-icon-stays-grey)
- [11. Quick recovery if a game's in-game render multiplier is set too high but SteamVR survives](#11-quick-recovery-if-a-games-in-game-render-multiplier-is-set-too-high-but-steamvr-survives)
- [12. Full recovery if SteamVR enters a permanent crash / Unblock All loop](#12-full-recovery-if-steamvr-enters-a-permanent-crash--unblock-all-loop)
- [13. Reinstall the same SteamVR Beta after a full purge](#13-reinstall-the-same-steamvr-beta-after-a-full-purge)
- [14. What must NOT be deleted during the purge](#14-what-must-not-be-deleted-during-the-purge)
- [15. Verification commands](#15-verification-commands)
- [16. Known-good final state](#16-known-good-final-state)
- [17. Valve reference links](#17-valve-reference-links)

---

### Note

Cabled SteamVR on Nobara looks the same as on Windows. Wifi is worse.

My previous guide which uses WiVRn instead of SteamVR to play SteamVR and other VR games looks far, far better than on Windows, cabled, and it has a WiFi option as well that I believe looks better than the current native SteamVR version (I prefer cables lol). [That's available here](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/VR-on-Nobara-44-%28Quest-3%2C-NVidia-GPU%29-using-WiVRn-%28Not-SteamVR%29)


I recommend fully updating your system using the GUI app DNF App Center before starting and taking a timeshift backup.

I did not back anything up and my system is fine, but it's good practice.

Cheers

_Future_

_3am, Monday 28th September 2026_

_Total time taken from first install of Nobara 44 to a fully working native SteamVR solution, by way of complex WiVrn testing first: c. 54 hours_

_Total time it will take you to follow and implement this guide: c. 1 hour if you follow the guide exactly_

---

> **Tested configuration**
>
> - **Nobara 44 KDE**
> - **Wayland**
> - **Meta Quest 3**
> - **SteamVR Beta (Sept 24th, 2026 version, which is 2.18.1)**
> - **Steam Link for Meta Quest Beta 2.0.24**
> - **Native/system Steam installation**
> - **NVIDIA RTX 5080**
> - **firewalld**
> - USB network interface created by Steam Link as **`usb0`**
>
> This guide documents a successfully tested **native SteamVR connection from Nobara 44 KDE to Meta Quest 3**, with **USB cable as the recommended high-quality method** and a shorter **Wi-Fi alternative** for users who prefer wireless play.
>
> Valve added tethered Quest support over USB in SteamVR Beta 2.18.1. At the time this guide was tested, the Quest also needed the **Steam Link Beta** for the cabled method.
>
> **The cabled method is strongly recommended for image quality. Wi-Fi works, but the visual quality is noticeably lower than the USB connection on this tested setup.**

---

# 1. Critical rules before you start

> [!CAUTION]
> ## DO NOT CHANGE STEAMVR SETTINGS BEFORE THE QUEST HAS SUCCESSFULLY CONNECTED
>
> For the initial setup:
>
> - install the required Beta versions;
> - configure Steam Remote Play;
> - configure the firewall;
> - configure `usb0`;
> - start SteamVR;
> - connect the Quest;
> - get all the way into SteamVR first.
>
> **Do not start changing SteamVR render resolution, per-application resolution, encoded video size, sharpening, refresh behaviour, or other Steam Link/SteamVR video settings before the first successful headset connection.**
>
> Once the Quest is successfully inside SteamVR, make VR-related SteamVR changes **from the SteamVR interface inside the headset**.

> [!CAUTION]
> ## DO NOT CLICK "SET STEAMVR AS OPENXR RUNTIME" IN THE DESKTOP STEAMVR POPUP
>
> During this tested setup SteamVR may display a desktop prompt offering to make SteamVR the OpenXR runtime.
>
> **Do not click it as part of this setup.**
>
> Dismiss or ignore the desktop popup.
>
> This guide does not require that desktop runtime button for Steam Link USB tethering.
>
> If a particular game later requires an OpenXR-runtime change, treat that as a separate game-specific task rather than changing it during Steam Link USB setup.

> [!WARNING]
> ## DO NOT TAP THE QUEST'S GENERIC USB NOTIFICATION
>
> Steam Link Beta exposes the Quest to Linux as its own USB network interface.
>
> On this tested system that interface is:
>
> ```text
> usb0
> ```
>
> Interacting with the Quest's normal Android/USB notification can change the USB mode and make `usb0` disappear.
>
> When setting up Steam Link USB tethering, leave the generic Quest USB notification alone.

Also keep these points in mind:

- Quest Wi-Fi should remain **ON during initial pairing**.
- USB streaming itself uses the wired Steam Link path once connected.
- ADB can coexist with the USB network connection, but ADB is not required for Steam Link USB streaming.
- **WiVRn is not required** for this Steam Link USB path.
- Do not enable Steam's experimental **SteamRT3** client for this guide.
- Do not move the normal Wi-Fi interface into firewalld's `trusted` zone.
- Only the Quest USB interface should be trusted.

---

# 2. Install SteamVR Beta and Steam Link Beta

## 2.1 SteamVR Beta on Nobara

Install **SteamVR** from Steam.

Then:

1. Open the Steam Library.
2. Find **SteamVR**.
3. Open **Properties**.
4. Open **Betas**.
5. Select:

```text
beta - SteamVR Beta Update
```

At the time this guide was tested, the working version was:

```text
SteamVR Beta 2.18.1
```

SteamVR Beta 2.18.1 added tethered Quest support over USB.

Do not assume the exact version number will remain 2.18.1 forever. Future SteamVR Beta builds should supersede it.

## 2.2 Steam Link Beta on Quest 3

Install **Steam Link** on the Quest 3.

Opt into the Steam Link Beta.

Valve has documented an in-headset route for changing Steam Link's release channel:

1. Open the Quest Library.
2. Find **Steam Link**.
3. Select the **`...`** menu.
4. Open **Settings**.
5. Open the control beside **Installed Version Information**.
6. Select the Beta release channel.

At the time this guide was tested, the working Quest version was:

```text
Steam Link Beta 2.0.24
```

The Beta build should expose USB tethering support and display a **cable icon** in Steam Link.

---

# 3. Configure Steam and Remote Play

## 3.1 Enable Remote Play

On the Nobara PC:

1. Open Steam.
2. Open **Steam > Settings > Remote Play**.
3. Enable **Remote Play**.

Recommended tested host settings:

```text
Enable hardware encoding: ON
Use NVFBC capture on NVIDIA GPU: OFF
Number of software encoding threads: Automatic
Prioritise network traffic: OFF initially
Play audio on host: Optional
```

The Quest's Steam Link audio device is created dynamically once the connection is active.

## 3.2 Start Steam with VRLink forced on

For this tested Nobara setup, start Steam from Konsole with:

```bash
steam -pipewire -vrlinkforceenable
```

Leave that terminal open if desired.

Do **not** enable the experimental SteamRT3 client for this guide.

## 3.3 Start SteamVR manually

After Steam has opened, start **SteamVR manually**.

Do this **before** attempting to connect from the Quest.

If SteamVR presents a desktop popup asking to make SteamVR the OpenXR runtime:

**ignore/dismiss it.**

Do not click the runtime button.

---

# 4. Open the required firewalld ports

This was the critical fix on the tested Nobara system.

Steam Link pairing and control traffic still needs access through the PC's normal network connection even when the actual VR stream is using USB.

Valve lists the following Remote Play / VR streaming ports:

```text
UDP 27031
UDP 27036
TCP 27036
TCP 27037
UDP 10400
UDP 10401
```

Add them to the normal `public` firewalld zone:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=27031/udp
sudo firewall-cmd --permanent --zone=public --add-port=27036/udp
sudo firewall-cmd --permanent --zone=public --add-port=27036/tcp
sudo firewall-cmd --permanent --zone=public --add-port=27037/tcp
sudo firewall-cmd --permanent --zone=public --add-port=10400/udp
sudo firewall-cmd --permanent --zone=public --add-port=10401/udp
```

Reload firewalld:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-ports
```

Expected entries:

```text
27031/udp 27036/udp 27036/tcp 27037/tcp 10400/udp 10401/udp
```

> [!IMPORTANT]
> Do **not** solve this by trusting the entire Wi-Fi interface.
>
> Keep the normal Wi-Fi interface in:
>
> ```text
> public
> ```
>
> Only the Quest USB interface should use:
>
> ```text
> trusted
> ```

---

# 5. Configure the Quest USB network interface

## 5.1 Make `usb0` appear

Connect the Quest 3 to the PC with the USB cable.

Open **Steam Link Beta** on the Quest.

Do not touch the Quest's generic USB notification.

Now check Linux:

```bash
nmcli device status
```

You should eventually see something similar to:

```text
usb0    ethernet    connected    Wired connection 2
```

The connection name may not literally be `Wired connection 2`.

Use whatever NetworkManager profile is attached to `usb0`.

You can get the active profile name automatically with:

```bash
USB_PROFILE="$(nmcli -g GENERAL.CONNECTION device show usb0)"
echo "$USB_PROFILE"
```

## 5.2 Disable IPv4 and use IPv6 link-local

Configure that USB profile:

```bash
nmcli connection modify "$USB_PROFILE" ipv4.method disabled
nmcli connection modify "$USB_PROFILE" ipv6.method link-local
```

Put the USB connection in firewalld's trusted zone:

```bash
nmcli connection modify "$USB_PROFILE" connection.zone trusted
```

Reconnect the profile:

```bash
nmcli connection down "$USB_PROFILE"
nmcli connection up "$USB_PROFILE"
```

For the current session, also make sure firewalld sees `usb0` in `trusted`:

```bash
sudo firewall-cmd --zone=trusted --change-interface=usb0
```

Check the address:

```bash
ip -6 addr show dev usb0
```

A correct connection should have an IPv6 link-local address beginning with:

```text
fe80::
```

Check active firewall zones:

```bash
sudo firewall-cmd --get-active-zones
```

The desired arrangement is:

```text
public
  interfaces: <normal Wi-Fi interface>

trusted
  interfaces: usb0
```

On the tested system the normal Wi-Fi interface was:

```text
wlp13s0
```

and the Quest interface was:

```text
usb0
```

---

# 6. First pairing and first USB SteamVR connection

For the first connection, use this exact order.

## 6.1 PC side

Start Steam:

```bash
steam -pipewire -vrlinkforceenable
```

Then:

1. Make sure **Remote Play** is enabled.
2. Start **SteamVR manually**.
3. Leave all SteamVR video/settings pages alone.
4. Ignore the desktop **Set SteamVR as OpenXR Runtime** popup if it appears.
5. Leave SteamVR running.

SteamVR may initially report that it is waiting for a wireless headset. That is fine while the Quest has not yet connected.

## 6.2 Quest side

On the Quest:

1. Keep Quest Wi-Fi **ON**.
2. Keep the USB cable connected.
3. Open **Steam Link Beta**.
4. Do not interact with the generic Quest USB notification.
5. Select the PC.
6. Complete the PIN pairing if requested.
7. Wait for the cable icon to become active/white.
8. Select **Connect**.

If everything is correct, SteamVR should activate the Quest 3 and controllers and the headset should enter the SteamVR environment.

## 6.3 If pairing works but Connect hangs forever

Check these first:

```bash
sudo firewall-cmd --zone=public --list-ports
```

and:

```bash
sudo firewall-cmd --get-active-zones
```

Make sure all six required ports exist and that:

```text
normal Wi-Fi -> public
usb0         -> trusted
```

The tested system would pair but remain stuck on **Connecting** until the required Remote Play/VR ports were opened.

---

# 7. Optional Wi-Fi SteamVR connection (lower quality than cable)

The same Steam Link / SteamVR setup can also be used **wirelessly over the local network**.

> [!WARNING]
> **Wi-Fi quality is much lower than the cabled USB connection on this tested setup.**
>
> Use Wi-Fi for convenience, not for the best image quality. If clarity, compression quality and consistent visual fidelity matter, use the **cabled method above**.

For Wi-Fi:

1. Leave the Quest USB cable disconnected.
2. Keep the PC and Quest on the **same local network**.
3. For the best wireless result, connect the PC to the router by Ethernet if possible and put the Quest on a strong **5 GHz or 6 GHz** Wi-Fi connection.
4. Keep the normal PC network interface in firewalld's `public` zone with the Remote Play / VR ports from [Section 4](#4-open-the-required-firewalld-ports) open.
5. Start Steam with:

```bash
steam -pipewire -vrlinkforceenable
```

6. Start SteamVR manually.
7. Open Steam Link on the Quest.
8. Pair with the PC if required.
9. Select **Connect**.

For the Wi-Fi method you do **not** need:

```text
usb0
IPv6 link-local configuration for usb0
the usb0 trusted-zone rule
the Steam Link cable icon
```

The rest of the SteamVR advice in this guide still applies, especially:

- do not change SteamVR video settings before the first successful connection;
- do not use the desktop **Set SteamVR as OpenXR Runtime** popup as part of this setup;
- once connected, make SteamVR VR/video changes from inside the headset.

---

# 8. Only after the first successful connection: change VR settings inside the headset

> [!IMPORTANT]
> The first successful connection is the baseline.
>
> **Only after the Quest is already inside SteamVR should you start changing VR/video settings.**

Open the **SteamVR dashboard inside the Quest** and make changes there.

Do not start experimenting through the desktop SteamVR popup before you have a known-good headset session.

## 8.1 Global render resolution

Start at:

```text
100%
```

Do not immediately jump to extreme supersampling values.

Increase it gradually only after confirming the connection remains stable.

## 8.2 Per-application render resolution

Leave individual games at their normal/default value initially.

If you want more resolution for one game, change that game's **Per-Application Video Settings** from inside the headset and increase gradually.

Avoid stacking a huge SteamVR per-app multiplier on top of a game's own internal VR/render multiplier.

## 8.3 Steam Link encoded video size / peripheral clarity

Steam Link can use fixed foveated encoding.

A higher encoded video size can make the clear high-quality area wider and reduce the obvious quality drop toward the edges.

For initial testing, leave **Encoded Video Size** on its automatic/default value.

Once the system is proven stable, adjust Steam Link video settings from **inside the headset**.

Increase encoded video size gradually rather than simultaneously increasing every resolution setting.

## 8.4 Sharpening

SteamVR also exposes Steam Link sharpening options.

This is optional.

Do not treat sharpening as a replacement for sensible render resolution or encoded video size.

## 8.5 OpenXR popup reminder

Even after the headset is connected:

> **Do not click the desktop SteamVR popup that says to set SteamVR as the OpenXR runtime as part of this USB Steam Link configuration.**

If a later game specifically needs an OpenXR-runtime change, deal with that game separately.

---

# 9. Normal startup order after setup is complete

Once everything is configured, normal use is much simpler.

The sequence below is for the **recommended cabled method**. For wireless use, follow [Section 7](#7-optional-wi-fi-steamvr-connection-lower-quality-than-cable).

Recommended order:

1. Boot Nobara.
2. Connect the Quest USB cable.
3. Start Steam:

```bash
steam -pipewire -vrlinkforceenable
```

4. Start SteamVR manually.
5. Open Steam Link Beta on the Quest.
6. Wait for the cable icon to become active.
7. Select **Connect**.
8. Launch the VR game.

The saved NetworkManager USB profile should reapply automatically when `usb0` appears.

---

# 10. If `usb0` disappears or the cable icon stays grey

If this happens:

1. Fully close **Steam Link** on the Quest.
2. Keep the USB cable connected.
3. Reopen **Steam Link Beta**.
4. Do **not** touch the generic Quest USB notification.
5. Check:

```bash
nmcli device status
```

`usb0` should return.

Then verify:

```bash
ip -6 addr show dev usb0
```

and:

```bash
sudo firewall-cmd --get-active-zones
```

If necessary, bring the saved USB connection back up:

```bash
USB_PROFILE="$(nmcli -g GENERAL.CONNECTION device show usb0)"
nmcli connection up "$USB_PROFILE"
```

Do not confuse this Steam Link `usb0` interface with older saved USB profiles created for other VR streaming tools.

---

# 11. Quick recovery if a game's in-game render multiplier is set too high but SteamVR survives

This is important.

Some VR games contain their **own internal render-resolution multiplier**.

That is separate from SteamVR's own render resolution.

If a game's internal multiplier is accidentally set far too high, the game can request an enormous render target and overwhelm SteamVR/VRLink.

If SteamVR itself is **still running**, do **not** immediately reinstall anything.

Use this recovery procedure.

## 11.1 Temporarily reduce only that game's SteamVR per-app resolution

From **inside the headset's SteamVR interface**:

1. Open SteamVR **Settings**.
2. Open **Video** / **Per-Application Video Settings**.
3. Select the affected game.
4. Temporarily lower that game's SteamVR resolution to:

```text
50%
```

or, if necessary:

```text
below 50%
```

This is only a temporary safety setting.

## 11.2 Launch the game

Launch the affected game again.

Because SteamVR is temporarily rendering it at a much lower per-application resolution, the game should have enough headroom to reach its own settings menu.

## 11.3 Reset the game's own internal resolution multiplier

Inside the game's VR/video/graphics settings, return its internal resolution/render multiplier to:

```text
1.0
```

Apply the setting.

Exit the game cleanly.

## 11.4 Reset the SteamVR per-application override

Back in **SteamVR inside the headset**:

1. Return to the affected game's **Per-Application Video Settings**.
2. Reset that page to its default.
3. Return the per-app resolution to the normal/default value, normally:

```text
100%
```

The temporary 50% setting is not intended to remain permanent unless you actually want to run the game at that lower resolution.

> [!WARNING]
> Do not try to compensate for a huge in-game render multiplier by raising global SteamVR resolution or encoded video size.
>
> Reset the game's internal multiplier first.

---

# 12. Full recovery if SteamVR enters a permanent crash / Unblock All loop

A sufficiently extreme in-game render multiplier can do more than crash the game.

On the tested system, an excessively high in-game VR render multiplier caused `vrserver` to crash repeatedly inside:

```text
driver_vrlink.so
```

SteamVR then entered a persistent failure state where it repeatedly offered options such as:

```text
Unblock All
Restart
Quit
```

and restarting SteamVR did not recover it.

If SteamVR has reached that state and keeps crashing **even with the offending game closed**, use a complete SteamVR purge and reinstall.

> [!CAUTION]
> This section intentionally removes **SteamVR itself**, not your VR game library.
>
> Read the commands carefully.

## 12.1 Uninstall SteamVR in Steam

In Steam:

1. Find **SteamVR**.
2. Uninstall it.
3. Fully exit Steam.

## 12.2 Kill leftover SteamVR processes

Run:

```bash
pkill -f vrserver 2>/dev/null
pkill -f vrmonitor 2>/dev/null
pkill -f vrcompositor 2>/dev/null
pkill -f vrwebhelper 2>/dev/null
pkill -f vrdashboard 2>/dev/null
```

Check that nothing important remains:

```bash
pgrep -a -f 'vrserver|vrmonitor|vrcompositor|vrwebhelper|vrdashboard'
```

## 12.3 Back up the old SteamVR settings file

This is optional but useful for later inspection:

```bash
cp ~/.local/share/Steam/config/steamvr.vrsettings \
~/steamvr.vrsettings.pre-purge.bak 2>/dev/null
```

## 12.4 Delete the SteamVR runtime and SteamVR-specific state

Run:

```bash
rm -rf ~/.local/share/Steam/steamapps/common/SteamVR
```

Remove the SteamVR app manifest:

```bash
rm -f ~/.local/share/Steam/steamapps/appmanifest_250820.acf
```

Remove SteamVR's settings file:

```bash
rm -f ~/.local/share/Steam/config/steamvr.vrsettings
```

Remove SteamVR cache:

```bash
rm -rf ~/.cache/SteamVR
```

Remove SteamVR shader cache:

```bash
rm -rf ~/.local/share/Steam/steamapps/shadercache/250820
```

Remove SteamVR's own compatdata directory if present:

```bash
rm -rf ~/.local/share/Steam/steamapps/compatdata/250820
```

Remove old SteamVR logs:

```bash
rm -f ~/.local/share/Steam/logs/vr*.txt
rm -f ~/.local/share/Steam/logs/vr*.txt.old
```

Remove stale SteamVR IPC control files:

```bash
rm -f /tmp/SteamVR-IPCControlFile-*
```

## 12.5 Remove ONLY the host OpenVR path registry

Find every `openvrpaths.vrpath` first:

```bash
find ~/.config ~/.local/share \
-type f -name 'openvrpaths.vrpath' -print 2>/dev/null
```

You may see many entries.

The host-level one is:

```text
~/.config/openvr/openvrpaths.vrpath
```

Delete **only that host file**:

```bash
rm -f ~/.config/openvr/openvrpaths.vrpath
```

Do **not** delete the `openvrpaths.vrpath` files inside individual Proton prefixes.

Verify the host file is gone:

```bash
test ! -e ~/.config/openvr/openvrpaths.vrpath && echo "Host OpenVR path PURGED"
```

## 12.6 Verify the purge

Run:

```bash
test ! -e ~/.local/share/Steam/steamapps/common/SteamVR && echo "SteamVR runtime PURGED"
test ! -e ~/.local/share/Steam/config/steamvr.vrsettings && echo "SteamVR settings PURGED"
test ! -e ~/.local/share/Steam/steamapps/appmanifest_250820.acf && echo "SteamVR manifest PURGED"
test ! -e ~/.config/openvr/openvrpaths.vrpath && echo "Host OpenVR path PURGED"
```

You want all four messages.

Now reboot Nobara:

```bash
systemctl reboot
```

---

# 13. Reinstall the same SteamVR Beta after a full purge

After reboot:

## 13.1 Start Steam

Use:

```bash
steam -pipewire -vrlinkforceenable
```

## 13.2 Reinstall SteamVR

Install SteamVR again from Steam.

Open:

**SteamVR > Properties > Betas**

and select:

```text
beta - SteamVR Beta Update
```

Allow Steam to install/update the Beta completely.

For the setup documented here, the known-good version was:

```text
SteamVR Beta 2.18.1
```

## 13.3 First start after reinstall

For the first start after the purge:

1. Leave Steam Link closed on the Quest initially.
2. Start SteamVR manually.
3. Do **not** change any SteamVR settings.
4. Do **not** click the desktop **Set SteamVR as OpenXR Runtime** popup.
5. Confirm SteamVR can sit waiting for the headset without immediately failing.

Then:

1. Connect the Quest USB cable if it is not already connected.
2. Open Steam Link Beta on Quest.
3. Wait for `usb0`.
4. Wait for the Steam Link cable icon to become active.
5. Connect.
6. Confirm you are back inside SteamVR.

Only after the headset is successfully connected again should you resume making VR settings changes from the in-headset SteamVR dashboard.

---

# 14. What must NOT be deleted during the purge

When searching for:

```text
openvrpaths.vrpath
```

you may find files such as:

```text
~/.local/share/Steam/steamapps/compatdata/0/pfx/drive_c/users/steamuser/AppData/Local/openvr/openvrpaths.vrpath
~/.local/share/Steam/steamapps/compatdata/<GAME-ID>/pfx/drive_c/users/steamuser/AppData/Local/openvr/openvrpaths.vrpath
~/.local/share/BSManager/SharedContent/compatdata/pfx/drive_c/users/steamuser/AppData/Local/openvr/openvrpaths.vrpath
```

Leave those alone.

They are inside individual Proton/Wine environments.

The file intentionally removed by the SteamVR purge is only:

```text
~/.config/openvr/openvrpaths.vrpath
```

Also do **not** remove:

- your VR games;
- unrelated Steam `compatdata` folders;
- the Quest USB NetworkManager profile;
- your permanent firewalld port rules;
- the whole Steam configuration directory;
- your WiVRn installation merely because you are using Steam Link;
- unrelated OpenXR configurations unless you are deliberately troubleshooting them separately.

---

# 15. Verification commands

## Check SteamVR version / runtime files

```bash
ls -ld ~/.local/share/Steam/steamapps/common/SteamVR
```

## Check Quest USB interface

```bash
nmcli device status
```

## Check USB IPv6 link-local address

```bash
ip -6 addr show dev usb0
```

## Check active firewall zones

```bash
sudo firewall-cmd --get-active-zones
```

Expected layout:

```text
public
  interfaces: <normal network interface>

trusted
  interfaces: usb0
```

## Check required public-zone ports

```bash
sudo firewall-cmd --zone=public --list-ports
```

Required:

```text
27031/udp
27036/udp
27036/tcp
27037/tcp
10400/udp
10401/udp
```

## Check SteamVR processes

```bash
pgrep -a -f 'vrserver|vrmonitor|vrcompositor|vrwebhelper|vrdashboard'
```

## Check VRLink in the SteamVR log

```bash
grep -Ei 'vrlink|usb0|VRLINKHMDQUEST3|Socket bound to port 10400' \
~/.local/share/Steam/logs/vrserver.txt | tail -n 100
```

A healthy USB setup should show VRLink binding to `usb0` and using UDP port `10400`.

---

# 16. Known-good final state

The successfully tested configuration looks like this:

```text
Nobara 44 KDE
    |
    +-- Steam started with:
    |      steam -pipewire -vrlinkforceenable
    |
    +-- SteamVR Beta
    |      2.18.1 when tested
    |
    +-- Steam Remote Play enabled
    |
    +-- normal network interface
    |      firewalld zone: public
    |      required Steam Remote Play / VR ports opened
    |
    +-- Quest 3 USB network interface
    |      device: usb0
    |      IPv4: disabled
    |      IPv6: link-local
    |      firewalld zone: trusted
    |
    +-- Meta Quest 3
           Steam Link Beta 2.0.24 when tested
           cable icon active
           connected to SteamVR over USB

Optional lower-quality alternative:
    Quest 3 -> local 5/6 GHz Wi-Fi -> Steam Link -> SteamVR
    no usb0 configuration required
```

The most important lessons from the tested setup are:

1. **Use both SteamVR Beta and Steam Link Beta for the tested cabled setup.**
2. **Prefer USB cable for the best image quality; Wi-Fi works but looks substantially worse on this tested setup.**
4. **Open the required Steam Remote Play/VR ports in firewalld.**
3. **Use `usb0` with IPv4 disabled and IPv6 link-local.**
5. **Trust only `usb0`; keep the normal network interface in `public`.**
6. **Start SteamVR manually before connecting the headset.**
7. **Do not change SteamVR settings before the first successful connection.**
8. **Do not click the desktop Set SteamVR as OpenXR Runtime popup during this setup.**
9. **Do not touch the Quest generic USB notification.**
10. **After connecting, make VR/video changes from the SteamVR interface inside the headset.**
11. **Be extremely careful with games that have their own VR/render-resolution multiplier.**
12. **If a game multiplier is too high but SteamVR survives, temporarily reduce that game's SteamVR per-app resolution to 50% or less, fix the game's own multiplier back to 1.0, then reset the SteamVR per-app page.**
13. **If SteamVR becomes permanently stuck in a crash / Unblock All / restart loop, completely purge SteamVR's own files and reinstall the same Beta rather than deleting unrelated game prefixes.**

---

# 17. Valve reference links

Valve SteamVR announcements:

https://steamcommunity.com/app/250820/announcements/

Valve Steam Link network settings / required ports:

https://help.steampowered.com/en/faqs/view/3E3D-BE6B-787D-A5D2

Valve Steam Link for Meta / HTC / PICO FAQ:

https://help.steampowered.com/en/faqs/view/0E2C-406B-9135-38A4

---

## Tested status

This procedure was tested successfully on:

```text
Nobara 44 KDE
Meta Quest 3
SteamVR Beta 2.18.1
Steam Link Beta 2.0.24
NVIDIA RTX 5080
USB tethering via usb0
Wi-Fi connection also supported as a lower-quality alternative
```

Newer SteamVR and Steam Link Beta builds may change version numbers, UI labels, or remove the need for some workarounds.

When updating this wiki, preserve the core safety rules unless they have been explicitly retested on the newer builds.

---

### What to do if this benefits you

Come say hi to me, Future/FutureWise.

I'm around on Twitch and you can find all links and my music production and other videos and clips on YouTube here:

[FutureWise](https://www.youtube.com/@futurewisemusic)

Cheers.